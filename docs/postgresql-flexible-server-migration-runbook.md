# Azure Database for PostgreSQL Flexible Server Migration Runbook

## Purpose

Use this runbook to migrate a PostgreSQL database to Azure Database for PostgreSQL Flexible Server with the Azure PostgreSQL migration service.

Supported network paths:

- Public source to public target.
- Public source to private target.
- Private source to public target.
- Private source to private target.

Use a migration runtime server when either the source or target is private-access only. Before migration, verify that the runtime path can resolve and connect to every private database endpoint.

The primary migration path is the Azure PostgreSQL migration service in online mode. A verified `pg_dump` backup is still required before migration and is the recovery artifact if the managed migration cannot complete.

This runbook does not provision networking, PostgreSQL servers, or the migration runtime server.

## Architecture Requirements

Required components:

- Source PostgreSQL server.
- Target Azure Database for PostgreSQL Flexible Server.
- Migration login credentials for source and target.
- Network connectivity from the migration service path to both source and target.
- Private DNS and routing only when private endpoints, private access, VPN, ExpressRoute, or VNet peering are used.

Public-access path:

- Source and target endpoints must be reachable by the Azure migration service.
- Public firewall rules must be approved, time-bound, and removed after migration.
- Do not use public access when policy requires private connectivity.

Private-access path:

- Use a migration runtime server when either endpoint is private-access only.
- Place the runtime server in a network that can reach source and target on TCP 5432.
- Confirm private DNS resolution from the runtime path.
- Confirm NSGs, route tables, firewalls, VPN, ExpressRoute, or peering allow TCP 5432.
- For private endpoints, confirm the private endpoint connection is approved.

For peered VNets:

- Peering must be `Connected` in both directions.
- Virtual network access must be allowed.
- Required PostgreSQL private DNS zones must be linked to every VNet that needs resolution.
- NSGs and route tables must allow TCP 5432.

The runtime server should be placed in the network with the simplest direct private path to the source and target. See Microsoft guidance for the migration runtime server: <https://learn.microsoft.com/en-us/azure/postgresql/migrate/migration-service/concepts-migration-service-runtime-server?tabs=azure-portal>.

If the required migration-service path cannot be established between the source-side and target-side environments, use the fallback `pg_dump` and `pg_restore` path instead. That path is an offline migration: stop application writes, take or select the final dump file, restore it to the target, validate the target, and then switch applications. It avoids the managed migration connectivity requirement, but the downtime lasts for the final dump, transfer, restore, validation, and application cutover window.

## Responsibilities and Safety Gates

Before execution, assign owners for:

- Migration operator.
- Source write-freeze approval.
- Target security owner.
- Application connection-string change.
- Target readiness sign-off.
- Rollback decision.

Do not start online migration unless:

- The source backup is complete and verified.
- Premigration validation is `Succeeded`.
- The target database is empty, absent, or explicitly approved for replacement.
- The source remains the application system of record until cutover.
- Public firewall exposure, if used, is approved and time-bound.
- For private-access paths, runtime server, private DNS, and TCP 5432 checks have passed.

Do not switch application traffic unless migration cutover is complete and the target readiness gate has been approved.

## Required Tools

Install or verify:

- Azure CLI.
- `psql`, `pg_dump`, `pg_restore`, and `pg_dumpall`.
- `jq`.
- For public endpoints, an operator workstation or automation runner that can reach the approved public database endpoints.
- For private endpoints or private-access servers, a private jumpbox, VPN-connected workstation, or host in the same private network path used by the runtime server.

Check versions:

```bash
az version --query '"azure-cli"' --output tsv
psql --version
pg_dump --version
pg_restore --version
jq --version
```

Validated versions for the original run:

| Component                           | Version  |
| ----------------------------------- | -------- |
| Azure CLI                           | `2.87.0` |
| PostgreSQL source and target server | `16.13`  |
| PostgreSQL client tools             | `16.14`  |
| `jq`                                | `1.6`    |

Use PostgreSQL client tools with the same major version as the source server. Do not use a PostgreSQL 14 `pg_dump` against PostgreSQL 16.

## Environment Variables

Set these values in the operator shell. Keep passwords out of shell history and source control.

| Variable                                 | Required      | Notes                                                                                                                                                                                                               |
| ---------------------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AZURE_SUBSCRIPTION_ID`                  | Always        | Azure subscription that contains the target migration resource.                                                                                                                                                     |
| `AZURE_PG_SOURCE_RG`                     | Always        | Source resource group.                                                                                                                                                                                              |
| `AZURE_PG_SOURCE_SERVER`                 | Always        | Source Flexible Server name.                                                                                                                                                                                        |
| `AZURE_PG_SOURCE_FQDN`                   | Always        | Source server FQDN used for server identity and DNS checks.                                                                                                                                                         |
| `AZURE_PG_SOURCE_CONNECT_HOST`           | Always        | Host used by `psql`, `pg_dump`, and migration properties. For public migrations this is usually the source FQDN. For private migrations it can be a private DNS name or private IP reachable from the runtime path. |
| `AZURE_PG_TARGET_RG`                     | Always        | Target resource group.                                                                                                                                                                                              |
| `AZURE_PG_TARGET_SERVER`                 | Always        | Target Flexible Server name.                                                                                                                                                                                        |
| `AZURE_PG_TARGET_FQDN`                   | Always        | Target server FQDN. The migration service requires the target FQDN even for private targets.                                                                                                                        |
| `AZURE_PG_DATABASE`                      | Always        | Database to migrate.                                                                                                                                                                                                |
| `AZURE_PG_ADMIN_USER`                    | Always        | Migration login on source and target.                                                                                                                                                                               |
| `AZURE_PG_SOURCE_PASSWORD`               | Always        | Source migration login password.                                                                                                                                                                                    |
| `AZURE_PG_TARGET_PASSWORD`               | Always        | Target migration login password.                                                                                                                                                                                    |
| `AZURE_PG_MIGRATION_RUNTIME_RESOURCE_ID` | Private paths | Runtime Flexible Server resource ID.                                                                                                                                                                                |
| `AZURE_PG_MIGRATION_NAME`                | Always        | Unique migration workflow name.                                                                                                                                                                                     |

```bash
export AZURE_SUBSCRIPTION_ID="<subscription-id>"

export AZURE_PG_SOURCE_RG="<source-resource-group>"
export AZURE_PG_SOURCE_SERVER="<source-server-name>"
export AZURE_PG_SOURCE_FQDN="<source-fqdn>"
export AZURE_PG_SOURCE_CONNECT_HOST="<source-fqdn-or-private-ip>"

export AZURE_PG_TARGET_RG="<target-resource-group>"
export AZURE_PG_TARGET_SERVER="<target-server-name>"
export AZURE_PG_TARGET_FQDN="<target-fqdn>"

export AZURE_PG_DATABASE="<database-name>"
export AZURE_PG_ADMIN_USER="<source-and-target-migration-user>"
export AZURE_PG_SOURCE_PASSWORD="<source-password>"
export AZURE_PG_TARGET_PASSWORD="<target-password>"

export AZURE_PG_MIGRATION_RUNTIME_RESOURCE_ID="<runtime-flexible-server-resource-id>"
export AZURE_PG_MIGRATION_NAME="<unique-migration-name>"
```

## Discovery and Validation

### Infrastructure Validation

Confirm source and target server state:

```bash
az postgres flexible-server show \
  --resource-group "$AZURE_PG_SOURCE_RG" \
  --name "$AZURE_PG_SOURCE_SERVER" \
  --query "{name:name,state:state,version:version,publicNetworkAccess:network.publicNetworkAccess,fqdn:fullyQualifiedDomainName}" \
  --output table

az postgres flexible-server show \
  --resource-group "$AZURE_PG_TARGET_RG" \
  --name "$AZURE_PG_TARGET_SERVER" \
  --query "{name:name,state:state,version:version,publicNetworkAccess:network.publicNetworkAccess,fqdn:fullyQualifiedDomainName}" \
  --output table
```

Proceed only when both servers are `Ready` and the expected `publicNetworkAccess` value matches the approved architecture.

Example success keywords:

```text
State: Ready
Version: 16
PublicNetworkAccess: Disabled
```

If using a migration runtime server, confirm it is ready:

```bash
az resource show \
  --ids "$AZURE_PG_MIGRATION_RUNTIME_RESOURCE_ID" \
  --query "{name:name,state:properties.state,publicNetworkAccess:properties.network.publicNetworkAccess,subnet:properties.network.delegatedSubnetResourceId}" \
  --output json
```

Proceed only when `state` is `Ready`.

If the target uses a private endpoint, confirm the connection is approved:

```bash
az network private-endpoint-connection list \
  --id "$(az postgres flexible-server show \
    --resource-group "$AZURE_PG_TARGET_RG" \
    --name "$AZURE_PG_TARGET_SERVER" \
    --query id \
    --output tsv)" \
  --output table
```

For public endpoints, confirm DNS and authenticated `psql` connections work from the approved operator host.

For private endpoints or private-access servers, verify DNS and TCP from a host in the same private network path as the runtime server:

```bash
getent hosts "$AZURE_PG_SOURCE_FQDN"
getent hosts "$AZURE_PG_TARGET_FQDN"

nc -vz "$AZURE_PG_SOURCE_CONNECT_HOST" 5432
nc -vz "$AZURE_PG_TARGET_FQDN" 5432
```

If `nc` is not installed on the private validation host, use Bash TCP checks:

```bash
timeout 5 bash -c "</dev/tcp/$AZURE_PG_SOURCE_CONNECT_HOST/5432" && echo "TCP $AZURE_PG_SOURCE_CONNECT_HOST:5432 succeeded"
timeout 5 bash -c "</dev/tcp/$AZURE_PG_TARGET_FQDN/5432" && echo "TCP $AZURE_PG_TARGET_FQDN:5432 succeeded"
```

Example private-path success keywords:

```text
10.41.1.4       <source-private-dns> <source-fqdn>
10.42.4.4       <target-private-dns> <target-fqdn>
TCP <source-connect-host>:5432 succeeded
TCP <target-fqdn>:5432 succeeded
```

Verify authenticated PostgreSQL connectivity:

```bash
PGPASSWORD="$AZURE_PG_SOURCE_PASSWORD" psql \
  "host=$AZURE_PG_SOURCE_CONNECT_HOST port=5432 dbname=$AZURE_PG_DATABASE user=$AZURE_PG_ADMIN_USER sslmode=require" \
  -c "SELECT current_database(), current_user, version();"

PGPASSWORD="$AZURE_PG_TARGET_PASSWORD" psql \
  "host=$AZURE_PG_TARGET_FQDN port=5432 dbname=postgres user=$AZURE_PG_ADMIN_USER sslmode=require" \
  -c "SELECT current_database(), current_user, version();"
```

Proceed only when both commands authenticate successfully and show the expected PostgreSQL major version.

## Preparation

### Backup and Recovery Artifact

Create a logical backup before changing source replication settings or starting migration:

```bash
export AZURE_PG_BACKUP_DIR="<secure-backup-directory>"
export AZURE_PG_DUMP_FILE="$AZURE_PG_BACKUP_DIR/${AZURE_PG_DATABASE}-$(date -u +%Y%m%dT%H%M%SZ).dump"

mkdir -p "$AZURE_PG_BACKUP_DIR"
chmod 700 "$AZURE_PG_BACKUP_DIR"
umask 077

PGPASSWORD="$AZURE_PG_SOURCE_PASSWORD" pg_dump \
  "host=$AZURE_PG_SOURCE_CONNECT_HOST port=5432 dbname=$AZURE_PG_DATABASE user=$AZURE_PG_ADMIN_USER sslmode=require" \
  --format=custom \
  --no-owner \
  --no-privileges \
  --file "$AZURE_PG_DUMP_FILE"
```

If `pg_dump` reports a major-version mismatch, install matching PostgreSQL client tools before retrying. For Ubuntu 22.04 and PostgreSQL 16:

```bash
sudo apt update
sudo apt install -y postgresql-common curl ca-certificates
sudo install -d /usr/share/postgresql-common/pgdg
sudo curl -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc --fail https://www.postgresql.org/media/keys/ACCC4CF8.asc
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
sudo apt update
sudo apt install -y postgresql-client-16
pg_dump --version
```

Verify the dump and create evidence files:

```bash
pg_restore --list "$AZURE_PG_DUMP_FILE" > "${AZURE_PG_DUMP_FILE}.toc"
test -s "${AZURE_PG_DUMP_FILE}.toc"
sha256sum "$AZURE_PG_DUMP_FILE" > "${AZURE_PG_DUMP_FILE}.sha256"
chmod 600 "$AZURE_PG_DUMP_FILE" "${AZURE_PG_DUMP_FILE}.toc" "${AZURE_PG_DUMP_FILE}.sha256"

ls -lh "$AZURE_PG_DUMP_FILE" "${AZURE_PG_DUMP_FILE}.toc" "${AZURE_PG_DUMP_FILE}.sha256"
wc -l "${AZURE_PG_DUMP_FILE}.toc"
cat "${AZURE_PG_DUMP_FILE}.sha256"
```

Treat the backup as verified only when:

- The dump file exists and has non-zero size.
- The table-of-contents file exists and has a non-zero line count.
- The checksum file prints a SHA-256 digest for the dump file.

Example success keywords:

```text
*.dump       non-zero size
*.dump.toc   non-zero line count
*.sha256     SHA-256 digest
```

Store the dump, table-of-contents file, checksum, source version, and backup timestamp in controlled storage.

### Backup Server-Level Roles and Schema Grants

Inventory server-level roles separately because the migration service might not migrate them:

```bash
PGPASSWORD="$AZURE_PG_SOURCE_PASSWORD" pg_dumpall \
  --dbname="host=$AZURE_PG_SOURCE_CONNECT_HOST port=5432 user=$AZURE_PG_ADMIN_USER sslmode=require" \
  --roles-only \
  --no-role-passwords \
  --file "$AZURE_PG_BACKUP_DIR/source-roles.sql"

PGPASSWORD="$AZURE_PG_SOURCE_PASSWORD" psql \
  "host=$AZURE_PG_SOURCE_CONNECT_HOST port=5432 dbname=postgres user=$AZURE_PG_ADMIN_USER sslmode=require" \
  --csv \
  -c "SELECT rolname, rolcanlogin, rolinherit, rolcreaterole, rolcreatedb, rolreplication, rolconnlimit, rolvaliduntil FROM pg_roles ORDER BY rolname;" \
  > "$AZURE_PG_BACKUP_DIR/source-role-inventory.csv"

PGPASSWORD="$AZURE_PG_SOURCE_PASSWORD" psql \
  "host=$AZURE_PG_SOURCE_CONNECT_HOST port=5432 dbname=postgres user=$AZURE_PG_ADMIN_USER sslmode=require" \
  --csv \
  -c "SELECT granted_role.rolname AS granted_role, member_role.rolname AS member_role, membership.admin_option FROM pg_auth_members AS membership JOIN pg_roles AS granted_role ON granted_role.oid = membership.roleid JOIN pg_roles AS member_role ON member_role.oid = membership.member ORDER BY granted_role.rolname, member_role.rolname;" \
  > "$AZURE_PG_BACKUP_DIR/source-role-memberships.csv"

PGPASSWORD="$AZURE_PG_SOURCE_PASSWORD" pg_dump \
  "host=$AZURE_PG_SOURCE_CONNECT_HOST port=5432 dbname=$AZURE_PG_DATABASE user=$AZURE_PG_ADMIN_USER sslmode=require" \
  --schema-only \
  --file "$AZURE_PG_BACKUP_DIR/source-schema-and-grants.sql"

chmod 600 \
  "$AZURE_PG_BACKUP_DIR/source-roles.sql" \
  "$AZURE_PG_BACKUP_DIR/source-role-inventory.csv" \
  "$AZURE_PG_BACKUP_DIR/source-role-memberships.csv" \
  "$AZURE_PG_BACKUP_DIR/source-schema-and-grants.sql"
```

These files are backup evidence only. This runbook does not migrate PostgreSQL users, roles, passwords, Entra principals, object ownership, or grants.

### Online Migration Prerequisites

Online migration requires logical WAL:

```bash
az postgres flexible-server parameter set \
  --resource-group "$AZURE_PG_SOURCE_RG" \
  --server-name "$AZURE_PG_SOURCE_SERVER" \
  --name wal_level \
  --value logical
```

Grant replication permission to the source migration login:

```bash
PGPASSWORD="$AZURE_PG_SOURCE_PASSWORD" psql \
  "host=$AZURE_PG_SOURCE_CONNECT_HOST port=5432 dbname=postgres user=$AZURE_PG_ADMIN_USER sslmode=require" \
  -v ON_ERROR_STOP=1 \
  -c "ALTER ROLE \"$AZURE_PG_ADMIN_USER\" WITH REPLICATION;" \
  -c "SELECT rolname, rolreplication FROM pg_roles WHERE rolname = '$AZURE_PG_ADMIN_USER';"
```

Restart the source only when `isConfigPendingRestart` is `true`:

```bash
az postgres flexible-server parameter show \
  --resource-group "$AZURE_PG_SOURCE_RG" \
  --server-name "$AZURE_PG_SOURCE_SERVER" \
  --name wal_level \
  --query "{value:value,isConfigPendingRestart:isConfigPendingRestart}" \
  --output json
```

```bash
az postgres flexible-server restart \
  --resource-group "$AZURE_PG_SOURCE_RG" \
  --name "$AZURE_PG_SOURCE_SERVER"
```

Confirm source prerequisites:

```bash
PGPASSWORD="$AZURE_PG_SOURCE_PASSWORD" psql \
  "host=$AZURE_PG_SOURCE_CONNECT_HOST port=5432 dbname=postgres user=$AZURE_PG_ADMIN_USER sslmode=require" \
  -c "SHOW wal_level;" \
  -c "SELECT rolname, rolreplication FROM pg_roles WHERE rolname = '$AZURE_PG_ADMIN_USER';"
```

Proceed only when:

```text
wal_level: logical
rolreplication: t
```

### Target Database Replacement Gate

List target databases:

```bash
az postgres flexible-server db list \
  --resource-group "$AZURE_PG_TARGET_RG" \
  --server-name "$AZURE_PG_TARGET_SERVER" \
  --output table
```

The migration service can create the database when it does not exist.

If a same-named target database exists:

1. Inspect it for schemas and user tables.
2. Confirm it is empty or explicitly approved for destruction.
3. Set `overwriteDbsInTarget` to `True` only after approval.

Check an existing target database:

```bash
PGPASSWORD="$AZURE_PG_TARGET_PASSWORD" psql \
  "host=$AZURE_PG_TARGET_FQDN port=5432 dbname=$AZURE_PG_DATABASE user=$AZURE_PG_ADMIN_USER sslmode=require" \
  -v ON_ERROR_STOP=1 <<'SQL'
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name NOT IN ('pg_catalog', 'information_schema', 'public', 'azure_sys', 'pg_toast')
ORDER BY schema_name;

SELECT table_schema, table_name
FROM information_schema.tables
WHERE table_schema NOT IN ('pg_catalog', 'information_schema', 'public', 'azure_sys', 'pg_toast')
ORDER BY table_schema, table_name;
SQL
```

Example empty target result:

```text
(0 rows)
```

Do not enable overwrite against an unknown or active database.

### Migration Properties

Create the properties file outside source control:

```bash
export AZURE_PG_MIGRATION_CONFIG="$(mktemp)"
chmod 600 "$AZURE_PG_MIGRATION_CONFIG"

jq -n \
  --arg source "$AZURE_PG_SOURCE_CONNECT_HOST:5432@$AZURE_PG_ADMIN_USER" \
  --arg sourceHost "$AZURE_PG_SOURCE_CONNECT_HOST" \
  --arg targetHost "$AZURE_PG_TARGET_FQDN" \
  --arg runtime "$AZURE_PG_MIGRATION_RUNTIME_RESOURCE_ID" \
  --arg sourcePassword "$AZURE_PG_SOURCE_PASSWORD" \
  --arg targetPassword "$AZURE_PG_TARGET_PASSWORD" \
  --arg user "$AZURE_PG_ADMIN_USER" \
  --arg database "$AZURE_PG_DATABASE" \
  '{
    properties: {
      sourceDBServerResourceId: $source,
      sourceDbServerFullyQualifiedDomainName: $sourceHost,
      targetDbServerFullyQualifiedDomainName: $targetHost,
      migrationRuntimeResourceId: $runtime,
      secretParameters: {
        adminCredentials: {
          sourceServerPassword: $sourcePassword,
          targetServerPassword: $targetPassword
        },
        sourceServerUsername: $user,
        targetServerUsername: $user
      },
      dBsToMigrate: [$database],
      overwriteDbsInTarget: "True",
      sourceType: "OnPremises",
      sslMode: "Prefer",
      setupLogicalReplicationOnSourceDbIfNeeded: "True"
    }
  }' > "$AZURE_PG_MIGRATION_CONFIG"
```

Private-runtime compatibility note from the verified run:

- Source private IP with `sslMode: Prefer` passed runtime connectivity validation.
- `Prefer` still negotiates TLS with Azure PostgreSQL because the server requires secure transport.
- Private FQDN with `sslMode: Require` failed with `Error 603000` in the verified environment even though `psql` connectivity worked.
- The runtime documentation does not list Flexible Server as a private runtime source. The verified workflow therefore uses generic PostgreSQL protocol source type, `OnPremises`.

## Migration Execution

### Premigration Validation

Use a unique validation workflow name:

```bash
export AZURE_PG_VALIDATION_NAME="${AZURE_PG_MIGRATION_NAME}-validate-$(date -u +%Y%m%dT%H%M%SZ)"

az postgres flexible-server migration create \
  --resource-group "$AZURE_PG_TARGET_RG" \
  --server-name "$AZURE_PG_TARGET_SERVER" \
  --name "$AZURE_PG_VALIDATION_NAME" \
  --properties "$AZURE_PG_MIGRATION_CONFIG" \
  --migration-mode online \
  --migration-option Validate \
  --output json
```

Example create output:

```json
{
  "error": null,
  "name": "dbmigpg-migration-e08tla-20260606070343-validate",
  "state": "InProgress",
  "subState": null
}
```

Poll the validation status until it is complete:

```bash
az postgres flexible-server migration show \
  --resource-group "$AZURE_PG_TARGET_RG" \
  --server-name "$AZURE_PG_TARGET_SERVER" \
  --name "$AZURE_PG_VALIDATION_NAME" \
  --query "{state:currentStatus.state,subState:currentStatus.currentSubStateDetails.currentSubState,error:currentStatus.error,validation:currentStatus.currentSubStateDetails.validationDetails}" \
  --output json
```

The output of the command above might return state: InProgress for a long time. This is expected because the validation runs through multiple stages. Wait until the state is Succeeded before proceeding.

```json
{
  "error": null,
  "state": "InProgress",
  "subState": "PerformingPreRequisiteSteps",
  "validation": null
}
```

Proceed only when:

```text
state: Succeeded
validation.status: Succeeded
```

Important validation checks include:

```json
{
  "state": "Succeeded",
  "subState": "Completed",
  "validation": {
    "status": "Succeeded",
    "serverLevelValidationDetails": [
      {
        "type": "AuthenticationAndConnectivityValidation",
        "state": "Succeeded"
      },
      { "type": "SourceVersionValidation", "state": "Succeeded" },
      { "type": "ServerParametersValidation", "state": "Succeeded" },
      { "type": "OnlineServerSettingValidation", "state": "Succeeded" },
      { "type": "ReplicationRolePermissionValidation", "state": "Succeeded" }
    ],
    "dbLevelValidationDetails": [
      {
        "databaseName": "pg_migration_demo",
        "summary": [
          { "type": "SchemaValidation", "state": "Succeeded" },
          { "type": "ExtensionsValidation", "state": "Succeeded" },
          { "type": "MissingPrimaryKeysValidation", "state": "Succeeded" },
          { "type": "SequencePrivilegesValidation", "state": "Succeeded" }
        ]
      }
    ]
  }
}
```

The verified checks included:

- Authentication and connectivity.
- Source version.
- Server parameters.
- Online migration settings.
- Replication role permission.
- Schemas.
- primary keys.
- extensions.
- sequence privileges.
- create/drop permissions.

### Start Online Migration

```bash
az postgres flexible-server migration create \
  --resource-group "$AZURE_PG_TARGET_RG" \
  --server-name "$AZURE_PG_TARGET_SERVER" \
  --name "$AZURE_PG_MIGRATION_NAME" \
  --properties "$AZURE_PG_MIGRATION_CONFIG" \
  --migration-mode online \
  --migration-option ValidateAndMigrate \
  --output json
```

Example create output:

```json
{
  "error": null,
  "name": "dbmigpg-migration-e08tla-20260606070343",
  "state": "InProgress",
  "subState": null
}
```

Monitor:

```bash
az postgres flexible-server migration show \
  --resource-group "$AZURE_PG_TARGET_RG" \
  --server-name "$AZURE_PG_TARGET_SERVER" \
  --name "$AZURE_PG_MIGRATION_NAME" \
  --query "{state:currentStatus.state,subState:currentStatus.currentSubStateDetails.currentSubState,error:currentStatus.error,databases:currentStatus.currentSubStateDetails.dbDetails}" \
  --output json
```

Wait for:

```text
state: WaitingForUserAction
subState: WaitingForCutoverTrigger
fullLoadErroredTables: 0
```

Do not rely only on the displayed CDC counters. In the verified run, counters remained zero even though a post-load transaction was visible on the target.

Example output while full load is running:

```json
{
  "state": "InProgress",
  "subState": "MigratingData",
  "databases": {
    "pg_migration_demo": {
      "fullLoadQueuedTables": 10,
      "fullLoadCompletedTables": 0,
      "fullLoadErroredTables": 0,
      "migrationOperation": "Initializing database"
    }
  }
}
```

Example output when ready for cutover:

```json
{
  "state": "WaitingForUserAction",
  "subState": "WaitingForCutoverTrigger",
  "databases": {
    "pg_migration_demo": {
      "fullLoadCompletedTables": 10,
      "fullLoadErroredTables": 0,
      "migrationOperation": "Waiting for cutover trigger",
      "migrationState": "WaitingForCutoverTrigger"
    }
  }
}
```

### Pre-Cutover Validation

While writes still go to the source:

1. Compare important row counts.
2. Compare deterministic checksums.
3. Confirm a controlled source transaction appears on the target.
4. Confirm there are no table load errors.
5. Confirm the target security workstream is complete for production cutover.

Example count and checksum queries:

```sql
SELECT count(*) FROM sales.orders;

SELECT md5(
  string_agg(
    format('%s:%s:%s', order_id, customer_id, order_amount),
    ','
    ORDER BY order_id
  )
)
FROM (
  SELECT order_id, customer_id, order_amount
  FROM sales.orders
  ORDER BY order_id
  LIMIT 100
) AS sample;
```

Run the same queries against source and target.

Example matching source and target output before the final write:

```text
 count
-------
 15000
(1 row)

               md5
----------------------------------
 621d1dee1db354af5a138c1389af5f83
(1 row)
```

For a controlled source transaction, capture only the returned value. Use `-qAt` so the shell variable does not also capture the `INSERT 0 1` command tag:

```bash
CONTROLLED_ORDER_ID="$(
  PGPASSWORD="$AZURE_PG_SOURCE_PASSWORD" psql \
    "host=$AZURE_PG_SOURCE_CONNECT_HOST port=5432 dbname=$AZURE_PG_DATABASE user=$AZURE_PG_ADMIN_USER sslmode=require" \
    -v ON_ERROR_STOP=1 \
    -qAtc "INSERT INTO sales.orders (customer_id, order_date, order_amount, order_status) VALUES (2, CURRENT_DATE, 25.00, 'open') RETURNING order_id;"
)"

PGPASSWORD="$AZURE_PG_TARGET_PASSWORD" psql \
  "host=$AZURE_PG_TARGET_FQDN port=5432 dbname=$AZURE_PG_DATABASE user=$AZURE_PG_ADMIN_USER sslmode=require" \
  -c "SELECT order_id, customer_id, order_amount, order_status FROM sales.orders WHERE order_id = $CONTROLLED_ORDER_ID;" \
  -c "SELECT action_name, count(*) AS audit_rows FROM audit.order_audit GROUP BY action_name ORDER BY action_name;"
```

Example CDC success keywords:

```text
 order_id | customer_id | order_amount | order_status
----------+-------------+--------------+--------------
    15001 |           2 |        25.00 | open
(1 row)

 action_name | audit_rows
-------------+------------
 INSERT      |          1
(1 row)
```

### Write Freeze and Cutover

1. Stop application writes to the source.
2. Confirm background jobs, queues, and integrations are stopped.
3. Wait until the controlled final source transaction appears on target.
4. Record final source counts and checksums.
5. Confirm production target security has been prepared separately, if applicable.
6. Trigger cutover.

#### Azure CLI 2.87.0 Cutover Workaround

Azure CLI `2.87.0` fails on `migration update --cutover` with:

```text
MigrationResourceForPatch.__init__() got an unexpected keyword argument
'dbs_to_trigger_cutover_migration_on'
```

For this version, use the ARM REST operation:

```bash
export AZURE_PG_MIGRATION_RESOURCE_URI="https://management.azure.com/subscriptions/${AZURE_SUBSCRIPTION_ID}/resourceGroups/${AZURE_PG_TARGET_RG}/providers/Microsoft.DBforPostgreSQL/flexibleServers/${AZURE_PG_TARGET_SERVER}/migrations/${AZURE_PG_MIGRATION_NAME}?api-version=2026-01-01-preview"

az rest \
  --method patch \
  --uri "$AZURE_PG_MIGRATION_RESOURCE_URI" \
  --headers Content-Type=application/json \
  --body "{
    \"properties\": {
      \"triggerCutover\": \"True\",
      \"dbsToTriggerCutoverOn\": [\"$AZURE_PG_DATABASE\"]
    }
  }" \
  --output json
```

Example immediate output. The request can be accepted before the state changes:

```json
{
  "error": null,
  "name": "dbmigpg-migration-e08tla-20260606070343",
  "state": "WaitingForUserAction",
  "subState": "WaitingForCutoverTrigger"
}
```

For later Azure CLI versions, first test the documented command in a nonproduction migration:

```bash
az postgres flexible-server migration update \
  --resource-group "$AZURE_PG_TARGET_RG" \
  --server-name "$AZURE_PG_TARGET_SERVER" \
  --name "$AZURE_PG_MIGRATION_NAME" \
  --cutover
```

Poll until:

```text
state: Succeeded
subState: Completed
migrationOperation: Migration successful
```

Example successful cutover status:

```json
{
  "state": "Succeeded",
  "subState": "Completed",
  "databases": {
    "pg_migration_demo": {
      "fullLoadCompletedTables": 10,
      "fullLoadErroredTables": 0,
      "migrationOperation": "Migration successful",
      "migrationState": "Succeeded"
    }
  }
}
```

## Fallback Migration

Use this path only when the Azure PostgreSQL migration service cannot be used or cannot reach the required source and target endpoints. This is a downtime migration. The source must be write-frozen before the final dump that will be restored to the target.

If `AZURE_PG_DUMP_FILE` was created before writes were stopped, take a fresh dump during the downtime window:

```bash
export AZURE_PG_DUMP_FILE="$AZURE_PG_BACKUP_DIR/${AZURE_PG_DATABASE}-final-$(date -u +%Y%m%dT%H%M%SZ).dump"

PGPASSWORD="$AZURE_PG_SOURCE_PASSWORD" pg_dump \
  "host=$AZURE_PG_SOURCE_CONNECT_HOST port=5432 dbname=$AZURE_PG_DATABASE user=$AZURE_PG_ADMIN_USER sslmode=require" \
  --format=custom \
  --no-owner \
  --no-privileges \
  --file "$AZURE_PG_DUMP_FILE"

pg_restore --list "$AZURE_PG_DUMP_FILE" > "${AZURE_PG_DUMP_FILE}.toc"
test -s "${AZURE_PG_DUMP_FILE}.toc"
sha256sum "$AZURE_PG_DUMP_FILE" > "${AZURE_PG_DUMP_FILE}.sha256"
chmod 600 "$AZURE_PG_DUMP_FILE" "${AZURE_PG_DUMP_FILE}.toc" "${AZURE_PG_DUMP_FILE}.sha256"
```

If the existing backup file from `Backup and Recovery Artifact` is the approved final dump, verify it before restore:

```bash
test -s "$AZURE_PG_DUMP_FILE"
test -s "${AZURE_PG_DUMP_FILE}.toc"
sha256sum -c "${AZURE_PG_DUMP_FILE}.sha256"
```

Confirm the target database exists and is approved for replacement. If it does not exist, create it:

```bash
az postgres flexible-server db create \
  --resource-group "$AZURE_PG_TARGET_RG" \
  --server-name "$AZURE_PG_TARGET_SERVER" \
  --database-name "$AZURE_PG_DATABASE"
```

Restore the dump to the target database:

```bash
PGPASSWORD="$AZURE_PG_TARGET_PASSWORD" pg_restore \
  --dbname "host=$AZURE_PG_TARGET_FQDN port=5432 dbname=$AZURE_PG_DATABASE user=$AZURE_PG_ADMIN_USER sslmode=require" \
  --clean \
  --if-exists \
  --no-owner \
  --no-privileges \
  "$AZURE_PG_DUMP_FILE"
```

Proceed only when `pg_restore` completes successfully. Then run the `Post-Cutover Validation` checks before application cutover.

Fallback limitations:

- This path does not provide online replication or CDC catch-up.
- Writes made after the final dump are not present on the target.
- Roles, passwords, Entra principals, object ownership, and grants still require the separate target security workstream.
- Large databases need enough downtime for dump, transfer, restore, validation, and application cutover.

## Post-Cutover Validation

Validate:

- Row counts for every critical table.
- Financial or domain aggregates.
- Deterministic sample checksums.
- Schemas, views, functions, procedures, triggers, indexes, and sequences.
- Application smoke tests.

Example object checks:

```bash
PGPASSWORD="$AZURE_PG_TARGET_PASSWORD" psql \
  "host=$AZURE_PG_TARGET_FQDN port=5432 dbname=$AZURE_PG_DATABASE user=$AZURE_PG_ADMIN_USER sslmode=require" \
  -v ON_ERROR_STOP=1 <<'SQL'
SELECT table_schema, table_name, table_type
FROM information_schema.tables
WHERE table_schema NOT IN ('pg_catalog', 'information_schema', 'pg_toast')
ORDER BY table_schema, table_name;

SELECT n.nspname AS schema_name, p.proname AS routine_name, p.prokind
FROM pg_proc AS p
JOIN pg_namespace AS n ON n.oid = p.pronamespace
WHERE n.nspname NOT IN ('pg_catalog', 'information_schema', 'pg_toast')
ORDER BY n.nspname, p.proname;

SELECT trigger_schema, event_object_table, trigger_name
FROM information_schema.triggers
WHERE trigger_schema NOT IN ('pg_catalog', 'information_schema', 'pg_toast')
ORDER BY trigger_schema, event_object_table, trigger_name;
SQL
```

Example output:

```text
 table_schema |       table_name       | table_type
--------------+------------------------+------------
 audit        | order_audit            | BASE TABLE
 sales        | customer_addresses     | BASE TABLE
 sales        | customer_order_summary | VIEW
 sales        | customers              | BASE TABLE
 sales        | order_items            | BASE TABLE
 sales        | orders                 | BASE TABLE
 sales        | payments               | BASE TABLE
 sales        | products               | BASE TABLE
 sales        | shipments              | BASE TABLE
 support      | customer_notes         | BASE TABLE

 schema_name |     routine_name      | prokind
-------------+-----------------------+---------
 audit       | record_order_change   | f
 sales       | customer_total_amount | f
 sales       | mark_order_paid       | p
```

### Target Readiness Gate

The readiness gate is an operator-controlled approval point, not an Azure migration-service state. It passes only when:

1. The migration workflow reports `Succeeded`.
2. Final source and target row counts, checksums, and business totals match.
3. Schemas, views, functions, procedures, triggers, indexes, and sequences are present.
4. Application smoke tests pass through the normal target connection path.
5. Production target security has been prepared and validated separately, if the target will receive application traffic.

Do not switch application traffic until the readiness gate is formally approved.

### Application Cutover

After database validation:

1. Update secrets and connection strings to the target FQDN.
2. Clear connection pools and restart application instances as required.
3. Run read and write smoke tests.
4. Resume background jobs.
5. Monitor application errors, PostgreSQL connections, CPU, storage, locks, and query latency.
6. Keep the source read-only or write-frozen until rollback risk is accepted.

## Rollback

Before cutover:

- Keep applications on source.
- Cancel the workflow if required.
- Remove partial target objects before retrying.

After cutover but before target writes resume:

- Keep applications stopped.
- Point connection strings back to source if target validation fails.
- Do not allow writes on both systems.

After target writes resume:

- A simple connection-string rollback can lose target-only writes.
- Stop writes and perform a reconciliation or reverse-migration plan before returning to source.

Backup restore path:

```bash
PGPASSWORD="$AZURE_PG_TARGET_PASSWORD" pg_restore \
  --dbname "host=$AZURE_PG_TARGET_FQDN port=5432 dbname=$AZURE_PG_DATABASE user=$AZURE_PG_ADMIN_USER sslmode=require" \
  --clean \
  --if-exists \
  --no-owner \
  --no-privileges \
  "$AZURE_PG_DUMP_FILE"
```

## Cleanup

Remove the local migration properties file and password variables:

```bash
rm -f "$AZURE_PG_MIGRATION_CONFIG"
unset AZURE_PG_SOURCE_PASSWORD AZURE_PG_TARGET_PASSWORD
```

After the migration and rollback window:

- Archive validation evidence.
- Retain the logical backup according to policy.
- Remove migration-created replication artifacts after confirming they are no longer required.
- Decommission the migration runtime server to stop unnecessary cost.
- Remove temporary network rules and diagnostic resources.

## Troubleshooting

### Error 603000: Connection failed

Check:

- Runtime resource ID is present in the created migration.
- Source and target private DNS resolution from the runtime network.
- TCP 5432 routing and NSGs.
- Target private endpoint approval.
- Source connection host passed in the properties file.

Verified compatibility behavior:

- Private FQDN plus `sslMode: Require` failed.
- Private IP plus `sslMode: Prefer` passed.

### Error 603107: WAL level is replica

Set `wal_level` to `logical` and restart the source.

### Error 603104: Missing replication role

Grant `REPLICATION` to the source migration login and rerun validation.

### Active Migration Already Running

Only one active migration can run against a target server. Wait for the existing workflow to finish or cancel it before creating another.

### CDC Counters Remain Zero

Use direct source/target row and checksum comparisons. The verified run replicated controlled writes while the displayed counters remained zero.

## References

- [Migration service in Azure Database for PostgreSQL](https://learn.microsoft.com/azure/postgresql/migrate/migration-service/tutorial-migration-service-single-to-flexible)
- [Network scenarios for the migration service](https://learn.microsoft.com/azure/postgresql/migrate/migration-service/how-to-network-setup-migration-service)
- [Migration runtime server](https://learn.microsoft.com/azure/postgresql/migrate/migration-service/concepts-migration-service-runtime-server)
- [Premigration validation](https://learn.microsoft.com/azure/postgresql/migrate/migration-service/concepts-premigration-migration-service)
- [Known issues and limitations](https://learn.microsoft.com/azure/postgresql/migrate/migration-service/concepts-known-issues-migration-service)
- [Premigration error codes](https://learn.microsoft.com/azure/postgresql/migrate/migration-service/troubleshoot-error-codes)
- [Azure CLI PostgreSQL migration commands](https://learn.microsoft.com/cli/azure/postgres/flexible-server/migration)
- [Dump and restore in Azure Database for PostgreSQL flexible server](https://learn.microsoft.com/azure/postgresql/migrate/how-to-migrate-using-dump-and-restore)
- [Access management in Azure Database for PostgreSQL flexible server](https://learn.microsoft.com/azure/postgresql/flexible-server/security-access-control)
- [Manage Microsoft Entra PostgreSQL roles](https://learn.microsoft.com/azure/postgresql/security/security-manage-entra-users)
- [Connect with a managed identity](https://learn.microsoft.com/azure/postgresql/security/security-connect-with-managed-identity)
- [Configure Microsoft Entra authentication](https://learn.microsoft.com/azure/postgresql/security/security-entra-configure)
- [PostgreSQL role attributes and passwords](https://www.postgresql.org/docs/16/sql-alterrole.html)
