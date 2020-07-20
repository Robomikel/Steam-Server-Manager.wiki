   The backup command `./ssm backup <serverFolder>` or `./ssm backup sdtdserver` will zip the entire game server folder and place it in `Steam-server-Manager\backups`. You have the option to view the backup console during the backup. This can be turned `on` in `core_settings.ps1`. It's disabled by default an you will see a blinking cursor till the backup job is done. It will open the backup log when finished.

   > servers with appdata game saves like 7 Days to Die, will have the appdata folder saved as well. 

   > a few features for backups and be changed in core_settings.ps1