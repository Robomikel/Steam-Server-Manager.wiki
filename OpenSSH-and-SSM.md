## NOTES: 

### Install OpenSSH Powershell   
https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=powershell&pivots=windows-server-2022   
`# Install the OpenSSH Client`   
`Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0`   

`# Install the OpenSSH Server`   
`Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`   


### Local User "ssm"   
https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/new-localuser?view=powershell-5.1   
`$Password = Read-Host -AsSecureString`   
`$params = @{`   
    `Name        = 'ssm'`   
    `Password    = $Password`   
    `FullName    = 'ssm'`   
    `Description = 'ssm non admin.'`   
`}`   
`New-LocalUser @params`     

### SSH Keys   
https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement   

### Changing Default shell to Powershell in OpenSSH   
https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-server-configuration     
`New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`    

* `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`   
* `C:\Program Files\PowerShell\7\pwsh.exe`   


### Add User "ssm" to "log on as batch job"   
`$username = "ssm"`   
`$user = [wmiclass]"Win32_UserAccount.Name='$username'"`   
`$sid = $user.SID`   
`$securityPolicy = [wmiclass]"Win32_SecuritySetting.Name='SeBatchLogonRight'"`   
`$securityPolicy.AddAccountRight($sid)`   

### Add User "ssm" to NameSpace for Remote WMI   
https://github.com/microsoft/vscode-remote-release/issues/2648#issuecomment-1293832539   
 Create a new Local group   
 Computer Managerment >  Services and Applications > Right click WMI Control and select Properties    
 Security tab and select the namespace you want to modify   
*    CIMV2   
*    WMI   
*    StandardCIMv2   
*    Microsoft/Windows/TaskScheduler   
 
 Add the newly created group to the list and check the option Remote Enable    
 logout and login   
  





