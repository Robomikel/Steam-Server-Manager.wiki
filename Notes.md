**Note: Query not working(PS7)**   

I noticed an intermittent issue with the query command on PowerShell 7. You may need to close the PS7 terminal and re-run the command to show output. 
This happens with the Portable Version NodeJS and PowerShell 7. Recommend NodeJS 12 LTS system/program installer for PowerShell 7

> PowerShell 5 seems to operate better and more consistently.

-----

**Note: Query not working (PS5)**
    Run `ssm query command` as a test. if everything seems correct and does not work.   
   you may try setting $useprivate to 'on' and test again.   
    `#                               Use private IP for Query and mcrcon`  
    `$global:Useprivate              = "on" `   

----

**Note: Moving Server Folder**   

 If you need to move the server folder to another location. Check `Variables-*.ps1` in server folder. This will contain Vars for Executable location, Log location, and other Variables specifying serverfiles content. Update the Variables Paths with the new location. 