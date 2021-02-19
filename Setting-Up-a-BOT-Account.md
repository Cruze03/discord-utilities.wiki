# How to create a Discord app
Link: https://discordapp.com/developers/applications/me

## Step 1: Create App
![CREATEAPP](https://camo.githubusercontent.com/1c7df29c5b216efcc17b342dd3a066eacb4acbd7/68747470733a2f2f692e6779617a6f2e636f6d2f62353931616264386132383161653066323539623933373462383738356632302e676966)

## Step 2: Create Bot User + Save IDs & tokens
![CREATEBOTUSER](https://camo.githubusercontent.com/374a83b16065fb501a153887bd1c13ca319f218e/68747470733a2f2f692e6779617a6f2e636f6d2f36356432353462306530306666363838663865386132383963376439376234322e676966)

## Step 3: Authorize Bot
Use the ClientID you got in the last step, edit this url and authorize the bot on your server: https://discordapp.com/oauth2/authorize?client_id=**281160912305812367**&scope=bot
![AUTHORIZEBOT](https://camo.githubusercontent.com/f359e36f35a71e2c95ba131b9e004784ec540263/68747470733a2f2f692e6779617a6f2e636f6d2f31363034343566393133343464666638373763373934323434366137656566312e676966)

## Step 4: Init Bot
* Use the bot token you got step 2 and replace it from "YOURBOTTOKEN" then copy it.
* Open a web browser and it's dev console and execute it once.
* As soon the code is executed the bot should show as online on our discord server.
* By now it will timeout after some time, but it will be able to send and receive messages from now on.
* Check if the bot has all permissions it needs like read and write permissions etc.

```
var ws = new WebSocket('wss://gateway.discord.gg/?v=6&encoding=json');
ws.onopen = () => {
    var mystring = JSON.stringify({
     "op": 2,
     "d": {
     "token": "YOURBOTTOKEN",
     "properties": {
     "$os": "linux",
     "$browser": "sometestingbrowser",
     "$device": "sometestingdevice",
     "$referrer": "",
     "$referring_domain": "",
     },
     "compress": true,
     "large_threshold": 250,
     } 
    });

    ws.send(mystring);
}
```

![INITBOT](https://camo.githubusercontent.com/1f103862d60eb758f3f8c6f5bfb25884bc371529/68747470733a2f2f692e6779617a6f2e636f6d2f37313630333735383836313634396561623339653439323437383432363033632e676966)

## Bonus Step:
After a discord update, you need to un-check these options incase they're checked as shown in screenshot below!
![TROUBLESHOOT](https://cdn.discordapp.com/attachments/756189500828549271/812420179128352819/ss.jpg)

Thanks to Zipcore for creating the page [here](https://gitlab.com/Zipcore/Kraken/wikis/how-to-create-discord-app), Deathknife for creating the page [here](https://github.com/Deathknife/sourcemod-discord/wiki/Setting-up-a-Bot-Account) and KillStr3aK for creating the page [here](https://github.com/KillStr3aK/discord-server-manager/wiki/Create-and-setup-bot)