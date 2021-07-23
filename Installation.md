# **Installation**

```sh
npm install discord-youtube@latest
```

```js
const YoutubePoster = require("discord-youtube");
//Suggesting to require it once the bot is online, to reduce bugs...
client.on("ready", () => client.YTP = new YoutubePoster(client));
//use the methods
client.YTP.<Method>(<Options>); //returns -> Promise -> <OBJECT/ARRAY -- CHANNEL DATA>
//The logging is the package doing for you, you just need to use the setChannel() function in order to set the first channel which should get listened to!
```

## 📫 **Join our [Discord Server](https://discord.gg/h7Y8YRMXu9) for Support**

---

## ❓ **See the possible [Options](https://github.com/tovade/discord-youtube/wiki/Options) when creating a YoutubePoster Class**
