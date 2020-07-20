The Update command will check you local build ID or build number and compare it with the steamdb.info build ID. If there is a difference in the number. assuming this is because an update is available. It will use SteamCMD to update the server. If there is no difference then it will do nothing. 

./ssm update <serverFolder> or  
./ssm ForceUpdate insserver

The forceUpdate command will attempt to update the server without checking using SteamCMD.
