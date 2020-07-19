Now that you have SSM files downloaded and Extracted. You can now run the SSM install command. Using the shortname from Homepage or data\serverslist.csv. Using the "shortname" will populate the APPID automatically. 

 Examples here:   
 `./ssm install insserver`   To Install Insurgency standalone 2014  
`./ssm install sdtdserver`   To Install 7 Days to Die  
`./ssm install inssserver`   To Install Insurgency: Sandstorm  


If you don't see the Dedicated server you wish to install. You can find the APP ID on Steamdb.info and chose a unique name when running the install. SSM will figure out its not a game on the list and ask for the APP ID to finish install process. 

You can also let me know in [issues](https://github.com/Robomikel/Steam-Server-Manager/issues) if you would like me to add the game. 

There will be an opportunity to add an argument for beta branches during the install. Enter in the entire argument.  
Example. 
Add Argument?, -beta... or leave Blank for none: `-beta Experimental` 