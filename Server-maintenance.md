## Ansluta till databasen remote

Man kan peka om den lokala Postgres-porten till staging:

Stäng av postgres lokalt, så porten är tillgänglig, sedan kan man skapa en ssh-tunnel:
`ssh -i <path till private key> -L 5432:localhost:5432 <user>@staging.daigaku.se`

Sedan ansluter man precis som om det var den lokala databasen.

## Hämta en produktionsdump

Backuperna för produktionsservern speglas till staging. Det är en speciell user, backup, som sköter detta, och dumparna hamnar i /home/backup/dbbackups.

Ett sätt att hämta en dump är att ssh:a in på staging, kopiera en dump till sitt hembibliotek, ändra user på filen till sig själv, logga ut, och sedan använda scp:

    ssh -i [path till private key] -L 5432:localhost:5432 staging.daigaku.se
    sudo cp /home/backup/dbbackups/<backupfil> .
    sudo chown <user> <backupfil>
    exit
    scp -i <path till private key> <user>@staging.daigaku.se:backup20180820.zip .

En beskrivning av hur databasbackup går till finns [här](https://github.com/kits-ab/gakusei/wiki/How-backups-are-handled)
