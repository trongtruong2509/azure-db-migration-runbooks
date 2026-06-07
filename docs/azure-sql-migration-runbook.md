# Azure SQL Database Migration Runbook

## Scope

This runbook migrates one Azure SQL Database by using either an Azure SQL failover group over Private Link or an offline BACPAC export/import with SqlPackage.

Use the failover-group path for these scenarios:

- Same Microsoft Entra tenant and Azure subscription
- Same Microsoft Entra tenant and different Azure subscriptions
- Different source and target resource groups
- Different source and target Azure regions
- Private endpoints on both logical servers
- Public network access disabled
- Planned failover with minimal downtime

Use the BACPAC/SqlPackage fallback path when downtime is acceptable and the failover-group path is not suitable, including:

- Cross-tenant Azure SQL Database migrations
- SQL Server on-premises to Azure SQL Database migrations
- Environments where active geo-replication or failover-group permissions, authentication, or networking cannot be made to pass preflight

The failover group uses active geo-replication to create and maintain the target database. Do not create an empty target database before creating the failover group.

The BACPAC path exports schema and table data to a `.bacpac` file, then imports that file into a new or empty target database. Stop application writes before the export and keep them stopped until target validation passes.

## Method Selection

| Scenario | Method | Downtime expectation |
| --- | --- | --- |
| Same tenant, same subscription, Azure SQL Database source | Failover group | Minimal planned downtime |
| Same tenant, cross subscription, Azure SQL Database source | Failover group with separate source and target subscription/RBAC variables | Minimal planned downtime |
| Cross tenant, Azure SQL Database source | BACPAC/SqlPackage fallback | Offline during export, transfer, import, and validation |
| On-premises SQL Server source | BACPAC/SqlPackage fallback | Offline during export, transfer, import, and validation |

The commands below assume the source and target are in the same Azure subscription. For cross-subscription failover groups, keep the flow the same but replace each source and target resource ID with the correct subscription ID for that resource.

## Migration Flow

1. Confirm the source database and private network path are healthy.
2. Confirm target server-level authentication and networking are ready.
3. Create the failover group.
4. Wait for the target database to finish seeding and catch up.
5. Test the failover-group listener.
6. Stop application writes.
7. Run a planned failover.
8. Validate the listener and application.
9. Resume writes or fail back.

## Prerequisites

Required access:

- Azure RBAC write access to both SQL logical servers and the source database
- SQL or Microsoft Entra access to the source database
- Permission to stop application writes and update its connection settings

Required networking:

- A private endpoint for each SQL logical server
- Private DNS zone `privatelink.database.windows.net`
- Private DNS links and routing from the application or validation host to both private endpoints
- Public network access disabled on both logical servers

Required tools:

- Azure CLI
- `sqlcmd` on a host with private network access
- `SqlPackage` on the migration host when using the BACPAC fallback

Database-contained objects, data, contained users, database roles, and database permissions replicate with the database. Prepare server-level dependencies separately on the target, including:

- Microsoft Entra administrator
- Server-level logins and matching SIDs, when used
- Private endpoints and private DNS
- Auditing, alerts, diagnostic settings, and other server-level configuration

## Environment

Set the following variables:

```bash
export AZURE_SQL_SOURCE_RG="<source-resource-group>"
export AZURE_SQL_TARGET_RG="<target-resource-group>"
export AZURE_SQL_SOURCE_SERVER="<source-server>"
export AZURE_SQL_TARGET_SERVER="<target-server>"
export AZURE_SQL_SOURCE_FQDN="${AZURE_SQL_SOURCE_SERVER}.database.windows.net"
export AZURE_SQL_TARGET_FQDN="${AZURE_SQL_TARGET_SERVER}.database.windows.net"
export AZURE_SQL_SOURCE_PRIVATE_IP="<source-private-endpoint-ip>"
export AZURE_SQL_TARGET_PRIVATE_IP="<target-private-endpoint-ip>"
export AZURE_SQL_DATABASE="<database-name>"
export AZURE_SQL_FAILOVER_GROUP="<failover-group-name>"
export AZURE_SQL_FOG_RW_FQDN="${AZURE_SQL_FAILOVER_GROUP}.database.windows.net"
export AZURE_SQL_ADMIN_USER="<sql-admin-login>"
export AZURE_SQL_ADMIN_PASSWORD="<sql-admin-password>"
export AZURE_SQL_SUBSCRIPTION_ID="$(az account show --query id --output tsv)"
export AZURE_SQL_REST_API_VERSION="2023-08-01"
```

This runbook uses `az rest` with explicit SQL resource-provider URLs and API version `2023-08-01` for predictable control-plane behavior.

## Install SqlPackage For BACPAC Fallback

Install SqlPackage on the host that can reach both the source database and the target Azure SQL logical server. For private-only Azure SQL Database targets, run SqlPackage from a private VM, jump host, or build runner that resolves the SQL private endpoint. For on-premises sources, the migration host can be the Windows source server or another host with network access to both endpoints.

### Ubuntu or Linux

Use the standalone package when a minimal migration host does not already have the .NET SDK:

```bash
sudo apt-get update
sudo apt-get install -y curl unzip libunwind8

mkdir -p "$HOME/sqlpackage"
curl -fsSL https://aka.ms/sqlpackage-linux -o /tmp/sqlpackage-linux.zip
unzip -o /tmp/sqlpackage-linux.zip -d "$HOME/sqlpackage"
chmod +x "$HOME/sqlpackage/sqlpackage"
export PATH="$PATH:$HOME/sqlpackage"

sqlpackage /Version
```

If the .NET SDK is already installed, the cross-platform tool install is also valid:

```bash
dotnet tool install -g microsoft.sqlpackage
export PATH="$PATH:$HOME/.dotnet/tools"
sqlpackage /Version
```

For automation where `$HOME` is not available, install to an explicit tool path:

```bash
sudo apt-get update
sudo apt-get install -y dotnet-sdk-8.0
sudo mkdir -p /opt/sqlpackage-tool
sudo chmod 755 /opt/sqlpackage-tool
dotnet tool install microsoft.sqlpackage --tool-path /opt/sqlpackage-tool
/opt/sqlpackage-tool/sqlpackage /Version
```

### Windows PowerShell

Use these commands when the export runs from a Windows source server or Windows migration host:

```powershell
New-Item -ItemType Directory -Force C:\Tools\SqlPackage, C:\db-migration | Out-Null
Invoke-WebRequest https://aka.ms/sqlpackage-windows -OutFile C:\Tools\SqlPackage\sqlpackage.zip
Expand-Archive -Force C:\Tools\SqlPackage\sqlpackage.zip C:\Tools\SqlPackage
$env:Path = "C:\Tools\SqlPackage;$env:Path"

sqlpackage /Version
```

For persistent Windows PATH configuration, add `C:\Tools\SqlPackage` to the machine or user `Path` environment variable after the one-time install.

## Preflight

### Check Azure Resources

Confirm both logical servers are ready and private-only:

```bash
for server_spec in \
  "$AZURE_SQL_SOURCE_RG $AZURE_SQL_SOURCE_SERVER" \
  "$AZURE_SQL_TARGET_RG $AZURE_SQL_TARGET_SERVER"
do
  set -- $server_spec
  az rest --method get \
    --url "https://management.azure.com/subscriptions/${AZURE_SQL_SUBSCRIPTION_ID}/resourceGroups/${1}/providers/Microsoft.Sql/servers/${2}?api-version=${AZURE_SQL_REST_API_VERSION}" \
    --query "{name:name,location:location,state:properties.state,publicNetworkAccess:properties.publicNetworkAccess}" \
    --output table
done
```

Required result:

- Both servers report `Ready`.
- Both servers report `Disabled` for public network access.

Confirm the source database is online:

```bash
az rest --method get \
  --url "https://management.azure.com/subscriptions/${AZURE_SQL_SUBSCRIPTION_ID}/resourceGroups/${AZURE_SQL_SOURCE_RG}/providers/Microsoft.Sql/servers/${AZURE_SQL_SOURCE_SERVER}/databases/${AZURE_SQL_DATABASE}?api-version=${AZURE_SQL_REST_API_VERSION}" \
  --query "{name:name,status:properties.status,serviceObjective:properties.currentServiceObjectiveName}" \
  --output table
```

Confirm the target does not already contain a database with the same name:

```bash
az rest --method get \
  --url "https://management.azure.com/subscriptions/${AZURE_SQL_SUBSCRIPTION_ID}/resourceGroups/${AZURE_SQL_TARGET_RG}/providers/Microsoft.Sql/servers/${AZURE_SQL_TARGET_SERVER}/databases?api-version=${AZURE_SQL_REST_API_VERSION}" \
  --query "value[?name=='${AZURE_SQL_DATABASE}'].{name:name,status:properties.status}" \
  --output table
```

The target query should return no rows before failover-group creation.

### Check Private Connectivity

From the private application or validation host:

```bash
nslookup "$AZURE_SQL_SOURCE_FQDN"
nslookup "$AZURE_SQL_TARGET_FQDN"
```

The names must resolve to `$AZURE_SQL_SOURCE_PRIVATE_IP` and `$AZURE_SQL_TARGET_PRIVATE_IP`.

Confirm SQL connectivity to the source:

```bash
sqlcmd \
  -S "$AZURE_SQL_SOURCE_FQDN" \
  -d "$AZURE_SQL_DATABASE" \
  -U "$AZURE_SQL_ADMIN_USER" \
  -P "$AZURE_SQL_ADMIN_PASSWORD" \
  -N -C \
  -Q "SELECT DB_NAME() AS database_name, SYSUTCDATETIME() AS checked_at_utc;"
```

Run one application-owned, read-only smoke query and record its expected result. Extensive schema and table discovery is not required for this failover-group migration.

## Create Failover Group

Create a request body:

```bash
source_db_id="/subscriptions/${AZURE_SQL_SUBSCRIPTION_ID}/resourceGroups/${AZURE_SQL_SOURCE_RG}/providers/Microsoft.Sql/servers/${AZURE_SQL_SOURCE_SERVER}/databases/${AZURE_SQL_DATABASE}"
partner_server_id="/subscriptions/${AZURE_SQL_SUBSCRIPTION_ID}/resourceGroups/${AZURE_SQL_TARGET_RG}/providers/Microsoft.Sql/servers/${AZURE_SQL_TARGET_SERVER}"
fog_body="$(mktemp)"

cat > "$fog_body" <<JSON
{
  "properties": {
    "databases": [
      "$source_db_id"
    ],
    "partnerServers": [
      {
        "id": "$partner_server_id"
      }
    ],
    "readWriteEndpoint": {
      "failoverPolicy": "Automatic",
      "failoverWithDataLossGracePeriodMinutes": 60
    }
  }
}
JSON
```

Create the failover group:

```bash
az rest --method put \
  --url "https://management.azure.com/subscriptions/${AZURE_SQL_SUBSCRIPTION_ID}/resourceGroups/${AZURE_SQL_SOURCE_RG}/providers/Microsoft.Sql/servers/${AZURE_SQL_SOURCE_SERVER}/failoverGroups/${AZURE_SQL_FAILOVER_GROUP}?api-version=${AZURE_SQL_REST_API_VERSION}" \
  --body @"$fog_body" \
  --output none

rm -f "$fog_body"
```

The create request can complete asynchronously. Use the synchronization checks below to confirm that the source reports `Primary` and replication reaches `CATCH_UP`.

## Wait For Synchronization

Poll until the source reports `Primary` and replication reports `CATCH_UP`:

```bash
for i in {1..60}; do
  status="$(az rest --method get \
    --url "https://management.azure.com/subscriptions/${AZURE_SQL_SUBSCRIPTION_ID}/resourceGroups/${AZURE_SQL_SOURCE_RG}/providers/Microsoft.Sql/servers/${AZURE_SQL_SOURCE_SERVER}/failoverGroups/${AZURE_SQL_FAILOVER_GROUP}?api-version=${AZURE_SQL_REST_API_VERSION}" \
    --query "[properties.replicationRole,properties.replicationState] | join(' ', @)" \
    --output tsv)"

  echo "attempt=$i status=$status"
  [ "$status" = "Primary CATCH_UP" ] && break
  sleep 10
done

[ "$status" = "Primary CATCH_UP" ] || {
  echo "Replication did not reach CATCH_UP." >&2
  exit 1
}
```

Confirm the correct database and partner server are present:

```bash
az rest --method get \
  --url "https://management.azure.com/subscriptions/${AZURE_SQL_SUBSCRIPTION_ID}/resourceGroups/${AZURE_SQL_SOURCE_RG}/providers/Microsoft.Sql/servers/${AZURE_SQL_SOURCE_SERVER}/failoverGroups/${AZURE_SQL_FAILOVER_GROUP}?api-version=${AZURE_SQL_REST_API_VERSION}" \
  --query "{name:name,role:properties.replicationRole,state:properties.replicationState,partnerServers:properties.partnerServers,databases:properties.databases}" \
  --output json
```

Do not continue unless:

- Source role is `Primary`.
- Target role is `Secondary`.
- Replication state is `CATCH_UP`.
- The expected source database is listed.

## Prepare Application

Use the read/write listener for the application connection:

```text
Server=tcp:${AZURE_SQL_FOG_RW_FQDN},1433;Initial Catalog=${AZURE_SQL_DATABASE};Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;
```

Before cutover, confirm the listener resolves to the source private endpoint and accepts a connection from the private network:

```bash
nslookup "$AZURE_SQL_FOG_RW_FQDN"

sqlcmd \
  -S "$AZURE_SQL_FOG_RW_FQDN" \
  -d "$AZURE_SQL_DATABASE" \
  -U "$AZURE_SQL_ADMIN_USER" \
  -P "$AZURE_SQL_ADMIN_PASSWORD" \
  -N -C \
  -Q "SELECT DB_NAME() AS database_name, SYSUTCDATETIME() AS checked_at_utc;"
```

## Planned Cutover

1. Announce the maintenance window.
2. Stop application writes.
3. Wait for active write transactions to finish.
4. Run the application-owned read-only smoke query one final time.
5. Confirm replication still reports `CATCH_UP`.
6. Run the planned failover.

Run the failover from the target server side:

```bash
az rest --method post \
  --url "https://management.azure.com/subscriptions/${AZURE_SQL_SUBSCRIPTION_ID}/resourceGroups/${AZURE_SQL_TARGET_RG}/providers/Microsoft.Sql/servers/${AZURE_SQL_TARGET_SERVER}/failoverGroups/${AZURE_SQL_FAILOVER_GROUP}/failover?api-version=${AZURE_SQL_REST_API_VERSION}" \
  --output json
```

Poll until the target becomes primary:

```bash
for i in {1..60}; do
  role="$(az rest --method get \
    --url "https://management.azure.com/subscriptions/${AZURE_SQL_SUBSCRIPTION_ID}/resourceGroups/${AZURE_SQL_TARGET_RG}/providers/Microsoft.Sql/servers/${AZURE_SQL_TARGET_SERVER}/failoverGroups/${AZURE_SQL_FAILOVER_GROUP}?api-version=${AZURE_SQL_REST_API_VERSION}" \
    --query properties.replicationRole \
    --output tsv)"

  echo "attempt=$i targetRole=$role"
  [ "$role" = "Primary" ] && break
  sleep 10
done

[ "$role" = "Primary" ] || {
  echo "Target did not become Primary." >&2
  exit 1
}
```

Do not use forced failover or allow data loss for a planned migration.

## Post-Cutover Validation

From the private application or validation host:

```bash
nslookup "$AZURE_SQL_FOG_RW_FQDN"

sqlcmd \
  -S "$AZURE_SQL_FOG_RW_FQDN" \
  -d "$AZURE_SQL_DATABASE" \
  -U "$AZURE_SQL_ADMIN_USER" \
  -P "$AZURE_SQL_ADMIN_PASSWORD" \
  -N -C \
  -Q "SELECT DB_NAME() AS database_name, SYSUTCDATETIME() AS checked_at_utc;"
```

Required result:

- Target reports `Primary`.
- Listener resolves to the target private endpoint.
- SQL connectivity through the listener succeeds.
- The application-owned smoke query returns the expected result.
- Application authentication succeeds.

Resume application writes only after these checks pass.

Detailed row counts, object enumeration, permission reports, and controlled write tests are optional. Run them only when required by the application's acceptance criteria.

## BACPAC/SqlPackage Fallback Migration

Use this path when the failover-group path is not suitable and the business accepts downtime. This path is portable across Azure SQL Database and SQL Server sources, but it is offline: writes must stay stopped from the final export until the target database has passed validation and applications are pointed to the target.

Do not use this path to import over a failover-group secondary database. The target database must be new or empty. If a database with the target name already exists and contains user-defined objects, choose a different target database name or delete the old target database after approval.

### BACPAC Environment

On Linux or macOS migration hosts:

```bash
export AZURE_SQL_BACPAC_DIR="$PWD/bacpac"
export AZURE_SQL_BACPAC_FILE="${AZURE_SQL_BACPAC_DIR}/${AZURE_SQL_DATABASE}-$(date -u +%Y%m%dT%H%M%SZ).bacpac"
export AZURE_SQL_TARGET_DATABASE="$AZURE_SQL_DATABASE"
mkdir -p "$AZURE_SQL_BACPAC_DIR"
```

On Windows PowerShell migration hosts:

```powershell
$env:AZURE_SQL_BACPAC_DIR = "C:\db-migration"
$env:AZURE_SQL_BACPAC_FILE = "${env:AZURE_SQL_BACPAC_DIR}\${env:AZURE_SQL_DATABASE}-$(Get-Date -Format yyyyMMddTHHmmssZ).bacpac"
$env:AZURE_SQL_TARGET_DATABASE = $env:AZURE_SQL_DATABASE
New-Item -ItemType Directory -Force $env:AZURE_SQL_BACPAC_DIR | Out-Null
```

If the target server already has a database with the source name and you are running a separate BACPAC validation, use a different target database name:

```bash
export AZURE_SQL_TARGET_DATABASE="${AZURE_SQL_DATABASE}-bacpac"
```

### BACPAC Preflight

Confirm the migration host can reach the source and target SQL endpoints:

```bash
nslookup "$AZURE_SQL_SOURCE_FQDN"
nslookup "$AZURE_SQL_TARGET_FQDN"
```

Confirm the source accepts SQL connections:

```bash
sqlcmd \
  -S "$AZURE_SQL_SOURCE_FQDN" \
  -d "$AZURE_SQL_DATABASE" \
  -U "$AZURE_SQL_ADMIN_USER" \
  -P "$AZURE_SQL_ADMIN_PASSWORD" \
  -N -C \
  -Q "SELECT DB_NAME() AS database_name, SYSUTCDATETIME() AS checked_at_utc;"
```

Confirm the target database name is not already occupied:

```bash
az rest --method get \
  --url "https://management.azure.com/subscriptions/${AZURE_SQL_SUBSCRIPTION_ID}/resourceGroups/${AZURE_SQL_TARGET_RG}/providers/Microsoft.Sql/servers/${AZURE_SQL_TARGET_SERVER}/databases?api-version=${AZURE_SQL_REST_API_VERSION}" \
  --query "value[?name=='${AZURE_SQL_TARGET_DATABASE}'].{name:name,status:properties.status}" \
  --output table
```

The query should return no rows. If it returns an existing database, stop and confirm whether to delete it or use a different target database name.

Check local disk capacity before export:

```bash
df -h "$AZURE_SQL_BACPAC_DIR"
```

The migration host must have enough space for the `.bacpac` file and temporary SqlPackage working files. For large databases, increase the migration host disk, CPU, and memory before the maintenance window.

### Freeze Writes

1. Announce the maintenance window.
2. Stop application writes.
3. Wait for active write transactions to finish.
4. Run the final read-only application smoke query against the source.
5. Keep writes stopped until target validation passes.

For a consistent export, do not allow write activity during SqlPackage export. If the source is too busy to freeze for the export duration, create a transactionally consistent source copy first and export from that copy instead.

### Export From Azure SQL Database Or SQL Server

Run this from Linux, macOS, or shell-compatible migration hosts:

```bash
sqlpackage /Action:Export \
  /SourceConnectionString:"Server=tcp:${AZURE_SQL_SOURCE_FQDN},1433;Initial Catalog=${AZURE_SQL_DATABASE};User ID=${AZURE_SQL_ADMIN_USER};Password=${AZURE_SQL_ADMIN_PASSWORD};Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;" \
  /TargetFile:"$AZURE_SQL_BACPAC_FILE" \
  /p:VerifyExtraction=True \
  /p:CommandTimeout=1200
```

For on-premises SQL Server, replace the source host and encryption settings with values that match the SQL Server instance and certificate posture:

```bash
sqlpackage /Action:Export \
  /SourceConnectionString:"Server=tcp:<source-sql-host>,1433;Initial Catalog=${AZURE_SQL_DATABASE};User ID=<source-login>;Password=<source-password>;Encrypt=True;TrustServerCertificate=True;Connection Timeout=30;" \
  /TargetFile:"$AZURE_SQL_BACPAC_FILE" \
  /p:VerifyExtraction=True \
  /p:CommandTimeout=1200
```

Run this from Windows Command Prompt when the source OS is Windows:

```cmd
SqlPackage /Action:Export /SourceConnectionString:"Server=tcp:%AZURE_SQL_SOURCE_FQDN%,1433;Initial Catalog=%AZURE_SQL_DATABASE%;User ID=%AZURE_SQL_ADMIN_USER%;Password=%AZURE_SQL_ADMIN_PASSWORD%;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;" /TargetFile:"C:\db-migration\%AZURE_SQL_DATABASE%.bacpac" /p:VerifyExtraction=True /p:CommandTimeout=1200
```

Expected output shape:

```text
Connecting to database '<database-name>' on server '<source-server>'.
Extracting schema
Extracting data
Successfully exported database and saved it to file '<path>.bacpac'.
```

Example output:

```text
Connecting to database '<database-name>' on server 'tcp:<source-server>.database.windows.net,1433'.
Processing Table '[sales].[customers]'.
Processing Table '[ops].[audit_log]'.
Processing Table '[sales].[orders]'.
Successfully exported database and saved it to file '<path>/<database-name>.bacpac'.
Time elapsed 0:02:18.44
```

Record the exported file size:

```bash
ls -lh "$AZURE_SQL_BACPAC_FILE"
```

Example output:

```text
-rw-r--r-- 1 user group 5.9K Jun  6 10:48 <path>/<database-name>.bacpac
```

### Import To Target Azure SQL Database

Run the import from a host that can reach the target server private endpoint or approved public endpoint:

```bash
sqlpackage /Action:Import \
  /SourceFile:"$AZURE_SQL_BACPAC_FILE" \
  /TargetConnectionString:"Server=tcp:${AZURE_SQL_TARGET_FQDN},1433;Initial Catalog=${AZURE_SQL_TARGET_DATABASE};User ID=${AZURE_SQL_ADMIN_USER};Password=${AZURE_SQL_ADMIN_PASSWORD};Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;" \
  /p:DatabaseEdition=Standard \
  /p:DatabaseServiceObjective=S0 \
  /p:CommandTimeout=1200 \
  /p:LongRunningCommandTimeout=0
```

Windows Command Prompt equivalent:

```cmd
SqlPackage /Action:Import /SourceFile:"C:\db-migration\%AZURE_SQL_DATABASE%.bacpac" /TargetConnectionString:"Server=tcp:%AZURE_SQL_TARGET_FQDN%,1433;Initial Catalog=%AZURE_SQL_TARGET_DATABASE%;User ID=%AZURE_SQL_ADMIN_USER%;Password=%AZURE_SQL_ADMIN_PASSWORD%;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;" /p:DatabaseEdition=Standard /p:DatabaseServiceObjective=S0 /p:CommandTimeout=1200 /p:LongRunningCommandTimeout=0
```

Adjust `DatabaseEdition` and `DatabaseServiceObjective` to match the required target service tier. The import creates the database when the authenticated user has permission, or imports into an existing empty database.

Expected output shape:

```text
Connecting to database '<target-database>' on server '<target-server>'.
Creating deployment plan
Initializing deployment
Importing package schema and data into database
Successfully imported database.
```

Example output:

```text
Importing to database '<target-database>' on server 'tcp:<target-server>.database.windows.net,1433'.
Creating deployment plan
Initializing deployment
Importing package schema and data into database
Processing Table '[ops].[audit_log]'.
Processing Table '[sales].[customers]'.
Processing Table '[sales].[orders]'.
Successfully imported database.
Time elapsed 0:01:45.18
```

### Validate BACPAC Target

Confirm the target database is online:

```bash
az rest --method get \
  --url "https://management.azure.com/subscriptions/${AZURE_SQL_SUBSCRIPTION_ID}/resourceGroups/${AZURE_SQL_TARGET_RG}/providers/Microsoft.Sql/servers/${AZURE_SQL_TARGET_SERVER}/databases/${AZURE_SQL_TARGET_DATABASE}?api-version=${AZURE_SQL_REST_API_VERSION}" \
  --query "{name:name,status:properties.status,serviceObjective:properties.currentServiceObjectiveName}" \
  --output table
```

Run the administrative smoke query:

```bash
sqlcmd \
  -S "$AZURE_SQL_TARGET_FQDN" \
  -d "$AZURE_SQL_TARGET_DATABASE" \
  -U "$AZURE_SQL_ADMIN_USER" \
  -P "$AZURE_SQL_ADMIN_PASSWORD" \
  -N -C \
  -Q "SELECT DB_NAME() AS database_name, SYSUTCDATETIME() AS checked_at_utc;"
```

Run the application-owned read-only smoke query and compare it with the source result captured before export. Validate any required contained users, database roles, and database permissions. Server-level logins, Microsoft Entra administrator settings, private endpoints, firewall rules, auditing, alerts, and diagnostic settings are not migrated by the BACPAC file and must be prepared separately.

Example data output:

```text
database_name                  user_tables
-----------------------------  -----------
<target-database>                        3

table_name       row_count
---------------  ---------
sales.customers          3
sales.orders             4
ops.audit_log            0
```

Example security output:

```text
name          type_desc      authentication_type_desc
------------  -------------  ------------------------
app_executor  DATABASE_ROLE  NONE
app_user      SQL_USER       DATABASE
report_user   SQL_USER       DATABASE

role_name     member_name
------------  -----------
app_executor  app_user
db_datareader report_user
```

After validation passes:

1. Update application connection settings to `$AZURE_SQL_TARGET_FQDN` and `$AZURE_SQL_TARGET_DATABASE`.
2. Start application reads.
3. Start application writes.
4. Monitor application errors, SQL connectivity, and target database metrics.

### BACPAC Rollback

Before application traffic moves, rollback is simple:

1. Keep application writes stopped or restart them against the source.
2. Leave the source database unchanged.
3. Delete the failed target database only after approval.
4. Fix the failure and repeat export/import during a new window.

After application traffic moves to the target, rollback requires a business decision because new writes might exist on the target. Stop writes and decide whether to keep the target, manually reconcile changes, or move traffic back to the source.

## Rollback

### Before Cutover

If replication or validation fails before cutover:

1. Keep the application on the source.
2. Do not run failover.
3. Resolve the issue or delete and recreate the failover group.

```bash
az rest --method delete \
  --url "https://management.azure.com/subscriptions/${AZURE_SQL_SUBSCRIPTION_ID}/resourceGroups/${AZURE_SQL_SOURCE_RG}/providers/Microsoft.Sql/servers/${AZURE_SQL_SOURCE_SERVER}/failoverGroups/${AZURE_SQL_FAILOVER_GROUP}?api-version=${AZURE_SQL_REST_API_VERSION}" \
  --output json
```

### After Cutover

If validation fails after the target becomes primary:

1. Stop or keep application writes stopped.
2. Wait until replication returns to `CATCH_UP`.
3. Obtain approval to fail back.
4. Run planned failback from the original source server side.

```bash
az rest --method post \
  --url "https://management.azure.com/subscriptions/${AZURE_SQL_SUBSCRIPTION_ID}/resourceGroups/${AZURE_SQL_SOURCE_RG}/providers/Microsoft.Sql/servers/${AZURE_SQL_SOURCE_SERVER}/failoverGroups/${AZURE_SQL_FAILOVER_GROUP}/failover?api-version=${AZURE_SQL_REST_API_VERSION}" \
  --output json
```

Confirm the original source returns to `Primary`, then validate the listener and application before resuming writes.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Failover-group creation fails | RBAC permissions, different Azure regions, empty target database slot, and partner server ID |
| Replication does not reach `CATCH_UP` | Source database health, Azure service health, and replication-link status |
| Listener resolves publicly | Private DNS zone, private endpoint DNS-zone groups, VNet links, and DNS forwarding |
| Listener still resolves to old primary | DNS cache and TTL; retry from the application host |
| Login fails after cutover | Target Entra administrator, server-level login/SID configuration, or contained-user credentials |
| Application query fails | Confirm listener role, connectivity, authentication, and the application-specific query independently |
| SqlPackage export is slow | Frozen source workload duration, database size, migration host CPU/memory/disk, and source service objective |
| SqlPackage import fails because target is not empty | Use a new target database name or delete the existing target database after approval |
| SqlPackage cannot connect from private host | Private DNS, private endpoint routing, target firewall/public network settings, and TLS options |

## References

- [Failover groups overview and best practices for Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/auto-failover-group-sql-db?view=azuresql-db)
- [Configure a failover group for Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/auto-failover-group-configure-sql-db?view=azuresql-db)
- [Azure SQL REST API failover groups](https://learn.microsoft.com/en-us/rest/api/sql/failover-groups?view=rest-sql-2023-08-01)
- [Private Link for Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/private-endpoint-overview?view=azuresql-db)
- [Authorize database access in Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/logins-create-manage?view=azuresql)
- [Download and install SqlPackage](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-download?view=sql-server-ver17)
- [SqlPackage Export parameters and properties](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-export?view=sql-server-ver17)
- [SqlPackage Import parameters and properties](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-import?view=sql-server-ver17)
- [Import or export an Azure SQL Database without allowing Azure services to access the server](https://learn.microsoft.com/en-us/azure/azure-sql/database/database-import-export-azure-services-off?view=azuresql)
