# Basic Config (For all bots)

### `pythonCommand`
The command that is used to run python in the command line

### `userToken`
Enter tokens or email:pass here, max supported is unknown (50 was the most I've heard).

### `DiscordChannel`
Enter the discord channel ID here, its the 2nd ID in the URL.
![](https://i.imgur.com/KZd3M2Z.png)

### `SpamSpeed`
Sets how fast messages will be sent, anything under 0.7 will break the bot.

### `textRandom`
If the root has 'text.txt' it will read all written lines of text and choose them randomly.

### `textFull`
If the root has 'text.txt' it will read all of the text and send it.


# Server Joiner

### `useTokenJoin`
Uses tokens to join the server rather than email:pass method. (True/False)

### `inviteLink`
Only the last 6 digits of the invite link https://discord.gg/XXXXXX | Unless you are using email join then just the full URL

### `autojoinServer` 
Will auto join the inviteLink server if True (Token Join isnt supported yet)

### `useBrowser`
Chrome | Firefox | Edge (windows only) | Set the browser used for joining the servers.

### `joinSpeed`
Changes how fast the bot will start the server joiner (default is 15(seconds))

# DM Spam

### `DiscordServer` 
The server you want to scan for scan for users to DM spam.
![](https://i.imgur.com/B3PhrhR.png)

### `ScanAllServers`
(True or False) Instead of using a server ID this will scan all of the users joined servers. 

### `HeavyScrape`
(True or False) Use this for servers with a lot of users