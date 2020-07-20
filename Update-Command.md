The Update command will check your local build ID or build number and compare it with the steamdb.info build ID. You will see the build ID output in the console. If there is a difference in the number. assuming this is because an update is available. It will use SteamCMD to update the server. If there is no difference then it will do nothing.  

`./ssm update <serverFolder> or ` 
`./ssm update insserver  `

The forceUpdate command will attempt to update the server without checking using SteamCMD.  
`./ssm Forceupdate <serverFolder> or`  
`./ssm ForceUpdate insserver ` 


>starting or restarting the server will auto check for updates and auto-update unless disabled in core_settings.ps1