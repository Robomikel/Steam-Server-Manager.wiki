
You can use discord to start, stop, and get details for a server with SSM. 
   > this is not totally finished. very experimental at this point    


 Install:   
   - Install the system-wide installer for [NodeJS](https://github.com/Robomikel/Steam-Server-Manager/wiki/Dependencies)   
   - ~~Install DiscordJS~~    
       > ~~in Powershell `npm install discord.js`~~   
   - ~~Install Pode~~      
       > ~~in Powershell `Install-Module Pode -Scope CurrentUser`~~   
   - Use SSM Branch [Discord-Bot-API](https://github.com/Robomikel/Steam-Server-Manager/tree/Discord-Bot-API)   
       > simply just adds a "disable clear vars" switch. Due to SSM breaks in Pode when clearing vars. as well as details and query vars to bot  
       * Add branch to [path](https://github.com/Robomikel/Steam-Server-Manager/wiki/Installing-SSM-to-PATH)   
   - Create a Discord Bot   
       1. https://discord.com/developers/applications   
       2. Create Application   
       3. GoTo Bot section and create bot. Make note of Bot Token   
       4. GoTo OAuth2 and make note of Client ID   
   - Add Bot Token to config.json in root of SSM branch   
   - in config.json change serverfolder name to the server folder you want to use with bot. ie. "csgoserver"   
     > port is used for the API, not the steam ports. no change needed.   
   - Invite Bot to discord server using `https://discordapp.com/oauth2/authorize?client_id=<bot client id here>&scope=bot`   

Starting:     
   - In root of SSM
   - ~~Open new session of PowerShell. Start Pode in Powershell~~   
     >  ~~`./server.ps1`~~   
   - ~~start second session of PowerShell. Start Discord bot in Powershell~~
     > ~~node `index.js`~~   
   - SSM command start-pode
     `ssm start-pode` will download Pode. start pode and Discord bot. Use ctl-C to stop
  
Discord Bot Commands:
   - `!ssm start csgoserver`    
   - `!ssm stop csgoserver`   
   - `!ssm query csgoserver`  
   - `!ssm details csgoserver`     


> Just as a note. You need a server installed and running already. Use local_settings.ps1 to point to were ServerFiles is located. Test without bot to make sure ssm commands work. Like start, stop, and query etc...