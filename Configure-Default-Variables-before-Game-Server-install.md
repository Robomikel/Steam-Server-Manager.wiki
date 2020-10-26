After installing SSM. You can go to `Steam-Server-Manager\config-local\` and look for the default install variables script. default config will be downloaded during install.  If you are not sure of the name. You can check the [serverlist.csv](https://github.com/Robomikel/Steam-Server-Manager/blob/master/data/serverlist.csv) and find the game and check the Default-Config column.  
  Example:
   `7days2die_default.ps1`

This will have the default variables. Like Server Name and Ports before the install. Once you change them here and start the install. SSM will add these variables to your Launch script and default starting launch Params. 

> Some variables need to be added or changed here depending on the game. So, its a good idea to take a look and add server passwords etc...

> a lot of source games require you to change the server.cfg after the install and you may not be able to add some variables in the Launch params. Although, Server Name, Server Password, Rcon Password will be added to the server.cfg if you changed them before the first run. 