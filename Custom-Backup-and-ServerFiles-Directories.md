(ssm-path branch testing)

### Custom Backup Directories and Serverfiles Directory
  
Change $PSScriptRoot to Custom Path wrap in quotes   

EDIT:  ssm.ps1 Lines 26 and 28   
`#############   Custom Directories        ###############`   
`#       Backup Directory`   
`$bwd = $PSScriptRoot`   
`#       Serverfiles Directory`   
`$sfwd = $PSScriptRoot`   
`######################################################### `   

> $bwd = "C:\Users\ssm\Pictures"   
> $sfwd = 'C:\Users\Public\Documents'   
