( ssm-path branch Testing)

> change Backup Dir and ServerFiles Dir   

EDIT:  ssm.ps1 Lines 24 and 25  
   `# backup Directory   `    
   `$bwd = C:\Users\ssm\Pictures   `   
  ` # Serverfiles Directory   `   
   `$sfwd = C:\Users\Public\Documents`   

Create PS Profile
```New-Item -path $profile -type file –force```

> Default profile path location is in C:\Users\User\Documents\WindowsPowerShell for PS5

> Default profile path location is in C:\Users\User\Documents\PowerShell for PS7

Edit Profile 
> change "C:\Users\ssm\Steam-Server-Manager" to current Exracted SSM location   
ADD: 
```
$env:Path += ";C:\Users\ssm\Steam-Server-Manager"
$env:Path += ";C:\Users\ssm\Steam-Server-Manager\functions"
$env:Path += ";C:\Users\ssm\Steam-Server-Manager\data"
```

> change "C:\Users\ssm\Steam-Server-Manager" to current Exracted SSM location
