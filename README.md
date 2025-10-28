# pcmc-mongo-to-backblaze-backup

restore command, with the fooking mongo URI.
```shell
mongorestore --gzip --archive=mongodb-backup-2025-10-24.gz --uri="here" --drop
```

Note : `add correct uri with write permissions` avalible in mngodb `atlassdashboad > clusters > connect > drivers`
