( Pre-Release branch Testing)
### SSM To Path

Create PS Profile
```New-Item -path $profile -type file –force```

> Default profile path location is in C:\Users\User\Documents\WindowsPowerShell for PS5

> Default profile path location is in C:\Users\User\Documents\PowerShell for PS7

Edit Profile 
> change "C:\Users\ssm\Steam-Server-Manager" to current Exracted SSM location   
ADD: 
```
$env:Path += ";C:\Path\To\Steam-Server-Manager"

```

> change "C:\Users\ssm\Steam-Server-Manager" to current Exracted SSM location
