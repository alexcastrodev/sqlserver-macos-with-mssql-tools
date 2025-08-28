# SQL Server Docker Compose Setup

```bash
docker compose up v1db v3db -d
```

# Seed with SQLCMD

```bash
docker compose run -it console bash
/opt/mssql-tools/bin/sqlcmd -S v1db,1433 -U sa -P $MSSQL_SA_PASSWORD -i /init/v1.sql
/opt/mssql-tools/bin/sqlcmd -S v3db,1433 -U sa -P $MSSQL_SA_PASSWORD -i /init/v3.sql
```

# Teste de conexão

docker run -it --rm \
  --network host \
  mcr.microsoft.com/mssql-tools:latest \
  /opt/mssql-tools18/bin/sqlcmd -S localhost,1433 -U sa -P "MinhaSenha123"


# Documentation

https://devblogs.microsoft.com/azure-sql/development-with-sql-in-containers-on-macos/
