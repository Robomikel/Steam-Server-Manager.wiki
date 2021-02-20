Technically SSM will install everything it needs. Although, if you would like to skip Downloading 7Zip, Nodejs, and Steam. 
 You can install these programs to avoid downloading portable version.  
  - 7zip x64 ( https://www.7-zip.org/download.html )  ( https://www.7-zip.org/a/7z1900-x64.exe )
     * SSM will look in Program Files to verify install

> :exclamation: If using PowerShell 7 Recommend NodeJS 12 LTS program install and not using portable :exclamation:
  - NodeJS 12 LTS ( https://nodejs.org/en/blog/release/v12.13.0/ ) ( https://nodejs.org/dist/v12.13.0/win-x64/node.exe )
     * SSM will look in Program Files to verify install
     * SSM will install gamedig if not installed
  - SteamCMD ( https://steamcdn-a.akamaihd.net/client/installer/steamcmd.zip )
     *  steamcmd will have to unzipped and in a folder 'SteamCMD' in root of SSM
        ``` C:\path\to\Steam-Server-Manager\SteamCMD ```
        ``` C:\path\to\Steam-Server-Manager\SteamCMD\steamcmd.exe ```

SSM will use installed version instead of downloading portable versions.