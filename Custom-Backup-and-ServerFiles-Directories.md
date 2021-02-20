(ssm-path branch testing)

### Custom Backup Directories and Serverfiles Directory
  
By Default the Backup and Serverfiles will install in SSM root. ssm-path branch is currently testing the option to have SSM in PATH See [Wiki](https://github.com/Robomikel/Steam-Server-Manager/wiki/Installing-SSM-to-PATH). Also, have Backup and serverfiles in separate directories/locations  

Change $PSScriptRoot to Custom Path wrap in quotes   

EDIT:  ssm.ps1 Lines 26 and 28   
`#############   Custom Directories        ###############`   
`#       Backup Directory`   
`$bwd = $PSScriptRoot`   
`#       Serverfiles Directory`   
`$sfwd = $PSScriptRoot`   
`######################################################### `   

To:    
`#############   Custom Directories        ###############`   
`#       Backup Directory`   
`$bwd = "C:\Path\To\Backups"`   
`#       Serverfiles Directory`   
`$sfwd = "C:\Path\To\Serverfiles"`   
`######################################################### ` 

> Edit ssm.ps1   
> $bwd = "C:\Users\ssm\Pictures"   
> $sfwd = "C:\Users\Public\Documents"   
