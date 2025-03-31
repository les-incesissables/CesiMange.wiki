```
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=VotreMDP" -p 1433:1433 --name CesiMangeSQLSERVER --hostname CesiMangeSQLSERVER -d mcr.microsoft.com/mssql/server:2019-latest
```