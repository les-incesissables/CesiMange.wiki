## Lancer SQL SERVER
### Pull l'image docker
```docker pull mcr.microsoft.com/mssql/server:2019-latest```
### Lancer l'image docker
```
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=VotreMDP" -p 1433:1433 --name CesiMangeSQLSERVER --hostname CesiMangeSQLSERVER -d mcr.microsoft.com/mssql/server:2019-latest
```

Ce connecter avec l'utilisateur sa et remplacer le mot de passe par le bon


