 The Monitor Command will check to see if the server process is running. `./ssm monitor <serverFolder>` or `./ssm monitor insserver`. This is good for testing the command or just to see how it works. Checks to see if server is running, if not will start the server.  


Query server after process check   
 - Will restart and send an alert if it cannot query the server. Will install Gamedig(NodeJS) portable if not installed on the machine. Enable `$monquery = 'on'` in local_settings.ps1   

> Test Monitor Query with ./ssm query <serverfolder>. [Wiki](https://github.com/Robomikel/Steam-Server-Manager/wiki/Query-Command---(Gamedig))

>  ❗ Query server: PS 7 Recommend using NodeJS 12 LTS Program installer and not portable

 The `install-monitor` command will actually install a scheduled task that uses the monitor command. `./ssm install-monitor <ServerFolder>` or `./ssm install-monitor sdtdserver`. You will have the option to run a task when the user is logged in or not. The task is set to run every 5 minutes.

 > Selecting the Default N. Will run task in the foreground. This means you will see a PowerShell window pop open every 5 minutes and will not run if you log out or not logged in.

 > Selecting Y. Will prompt for a Username and Password for the user that is currently logged in. It will run the task in the background and you will not see the window pop open. It will also run the server in the background as well. Recommend creating a normal user account to run SSM 

> user accounts will need to be in "logon as batch" job group

