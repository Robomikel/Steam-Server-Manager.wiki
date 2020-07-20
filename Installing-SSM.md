How to Install SSM: 

 1. Open Powershell, which is built into Windows. Version 5 with Windows 10. You can also download PowerShell 7 from github.com/PowerShell/PowerShell and install it as a side by side installer.  
>This method does not require to un-block or extract. "Ready to start" ./ssm commands. 


2. Copy and Paste below commands into PowerShell console. Make sure you are in the directory you wish to install SSM and Game Servers. `cd G:\server\`  
PS Commands: 
 
  ```
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.SecurityProtocolType]::Tls12;
Invoke-WebRequest "https://github.com/Robomikel/Steam-Server-Manager/archive/master.zip" -O Steam-Server-Manager.zip
Expand-Archive "Steam-Server-Manager.zip" "Steam-Server-Manager"
Copy-Item Steam-Server-Manager\Steam-Server-Manager-master\* Steam-Server-Manager\ -Recurse -Force
Remove-Item Steam-Server-Manager\Steam-Server-Manager-master -Recurse -Force
Set-Location Steam-Server-Manager
```   

 OR

 Download .zip file from Home page [zip](https://github.com/Robomikel/Steam-Server-Manager/archive/master.zip) 
 You may need to right-click .zip and check the box for an "un-block" file before extracting on some version of Windows 10. 
 open PowerShell and change directory to were you would like SSM and servers to be installed ```cd G:\Some\Path``` 
 Then you are ready to start SSM commands once you are in "Steam-Server-Manager" folder. 
 All Games, Backups, and Files will be installed in this folder. 

> Running this command will check for steamcmd. If it's the first time or steamcmd is missing. It will download steamcmd from steam and extract.