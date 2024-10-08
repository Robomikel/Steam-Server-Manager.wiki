Now Server files can be restored from backups in SSM. use ```./ssm restore <serverFolder> ``` to restore from backup. Will display Menu options to choose which zip backup to use. Will overwrite on current server files with backup.

> Minimum requirements to restore is an exsisting SSM backup. Will prompt for original server folder name and create once exsisting ssm backup is found. Requires backup location in local_settings.ps1   
❗ will delete the Server Files before restoring the files to the folder.

> Backups located in `Steam-Server-Manager\Backups`

> See Custom Backup and Server files Directories in [Wiki](https://github.com/Robomikel/Steam-Server-Manager/wiki/Custom-Backup-and-ServerFiles-Directories)

![Restore Command](https://github.com/Robomikel/Steam-Server-Manager/blob/master/RestoreMenu.jpg)
