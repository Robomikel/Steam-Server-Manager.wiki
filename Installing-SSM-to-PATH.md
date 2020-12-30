> change "C:\Users\ssm\Steam-Server-Manager" to current Exracted SSM location   


EDIT:  ssm.ps1
         Line 20  to 
```$currentdir = "C:\Users\ssm\Steam-Server-Manager"```

Create PS Profile
```New-Item -path $profile -type file –force```

> Default profile path location is in C:\Users\\\<User>\Documents\WindowsPowerShell for PS5

> Default profile path location is in C:\Users\\\<User>\Documents\PowerShell for PS7

Edit Profile 
ADD: 
```
$env:Path += ";C:\Users\ssm\Steam-Server-Manager"
$env:Path += ";C:\Users\ssm\Steam-Server-Manager\functions"
$env:Path += ";C:\Users\ssm\Steam-Server-Manager\data"
```

> change "C:\Users\ssm\Steam-Server-Manager" to current Exracted SSM location

You can now use ```ssm.ps1``` in any location. Server files will install in this location the command is ran