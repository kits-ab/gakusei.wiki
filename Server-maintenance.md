## Ansluta till databasen remote

Man kan peka om den lokala Postgres-porten till staging:

Stäng av postgres lokalt, så porten är tillgänglig, sedan kan man skapa en ssh-tunnel:
ssh -i [path till private key] -L 5432:localhost:5432 staging.daigaku.se

Sedan ansluter man precis som om det var den lokala databasen.
