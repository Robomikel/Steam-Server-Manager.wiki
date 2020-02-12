# Installing ssm
1. Download files
2. right-click the zipped folder and select properties. checkbox for unblocking the file and Apply
3. Unzip folder
4. using PowerShell change directory to the ssm.ps1 ```cd path\to\ssm.ps1``` or ```set-location path\to\ssm.ps1```
5. start ssm by running command ```./ssm.ps1 command ServerFolderName``` using a folder name you wish to identify the server.

# configure default Vars
1. Before installation - change the default variables in config-default\\*-default.ps1 (*finding the game you wish to change the default vars)
2. Settings - change some of the default settings in functions\\core_settings.ps1

# Installing Server
1. find the app id of the server you wish to install https://steamdb.info/ or @google "insurgency sandstorm dedicated server app id"
  a. If the optional server folder name is used will grab APP ID
2. change directory to ssm.ps1
3. start the install with command ```./ssm.ps1 install sandstorm``` 
4. ssm will prompt for the app id
5. ssm will prompt for using anonymous login for steamcmd
6. ssm will install the server

# configure ssm launch for server
1. After installation -  change some of the variables in ```<serverFolder>```\\variables-*.ps1
