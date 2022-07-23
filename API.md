# Endpoints
Harold has multiple endpoints for public or private use.
## Public Endpoints
/api/botinfo - used for getting bot info and statistics, such as presence data, uptime, latency, and guild count.  
Sample response:  
```json
{
  "isReady": true,
  "uptime": 295395,
  "wslatency": 40,
  "username": "Harold!!#8266",
  "verified": true,
  "createdAt": "2021-02-09T17:24:39.262Z",
  "guildCount": 71,
  "invite": "https://discord.com/api/oauth2/authorize?client_id=808750224033185794&permissions=449428450544&scope=bot%20applications.commands",
  "github": "https://theharoldbot.com/shorts?id=github",
  "discord": "https://theharoldbot.com/shorts?id=discord",
  "home": "https://theharoldbot.com",
  "presence": {
    "status": "online",
    "activity": {
      "name": "Latest update: botinfo api",
      "type": 0
    }
  }
}
```
## Private Endpoints
/api/tggwh - used for top.gg to send voting data, such as user ids when someone votes for Harold.