(ssm-path branch testing)

### Custom Backup Directories and Serverfiles Directory
  > If you host several servers. May be a good idea to have backups on seperate Drive from serverfiles   
  
  > having seperate serverfiles folder will increase menu command functionality   


By Default the Backup and Serverfiles will install in SSM root. ssm-path branch is currently testing the option to have SSM in PATH See [Wiki](https://github.com/Robomikel/Steam-Server-Manager/wiki/Installing-SSM-to-PATH). Also, have Backup and serverfiles in separate directories/locations  

Change $PSScriptRoot to Custom Path wrap in quotes   

EDIT:  config-local\local_settings.ps1

> run `ssm` command at least once to populate local_settings.ps1

> If you don't see these options, Previous installs may need to rename local_settings.ps1 to download current config

 
`#############   Custom Directories        ###############`   
`#                                       Backup Directory`   
`$global:bwd                              = "ssm\current\path"`   
`#                                  Serverfiles Directory`   
`$global:sfwd                             = "ssm\current\path"`   
`######################################################### `   

To:    
`#############   Custom Directories        ###############`   
`#                                       Backup Directory`   
`$global:bwd                         = "C:\Path\To\Backups"`   
`#                                   Serverfiles Directory`   
`$global:sfwd                   = "C:\Path\To\servers"`   
`######################################################### ` 

