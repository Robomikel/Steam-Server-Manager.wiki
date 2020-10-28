After installing SSM. for the config-local\local_settings.ps1 to generate. You will have to run `./ssm ` at least once with no params. default config will be downloaded during install. Since the last update, you will now be prompted for each variable during the install. you can change this by changing the version var in `config-local\local_settings.ps1` 

> `config-local\*_default.ps1` will be downloaded after the server is downloaded with Steamcmd. Version `0` in local_settings.ps1 will force SSM to prompt for each variable. 

  After installing the server, go to `Steam-Server-Manager\config-local\` and look for the default install variables script.  
  Example:
   `7days2die_default.ps1`

This will have the default variables. Like Server Name and Ports used during the install.  SSM will add these variables to your Launch script and default starting launch Params. 
> Now SSM will prompt during install for each default-config variable. 

> Some variables need to be added or changed during install, depending on the game. So, its a good idea to add server passwords etc...

