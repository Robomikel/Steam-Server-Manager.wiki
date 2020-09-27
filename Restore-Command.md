Now Server files can be restored from backups in SSM. use ```./ssm restore <serverFolder> ``` to restore from backup. Will display Menu options to choose which zip backup to use. Will overwrite on current server files with backup.

> Minimum requirements to restore. Command will fail unless there is a Empty ```<serverFolder>``` with a copy of ```variables-<serverFolder>.ps1``` inside. ```<serverFolder>``` name must match the Backup ```<serverFolder>``` name. 

![Restore Command](https://github.com/Robomikel/Steam-Server-Manager/blob/master/ssm%20Restore%20Command.jpg)
