# Prerequisites
- NodeJS v16 LTS or later
- MongoDB


The following guide assumes you are on a _linux_ server such as Ubuntu.


1. Follow [here](https://discordjs.guide/preparations/setting-up-a-bot-application.html#what-is-a-token-anyway) and [here](https://discordjs.guide/preparations/adding-your-bot-to-servers.html#bot-invite-links) to get your `Bot API token`, `clientID` and invite the bot to your server.
    - (Optional) I recommend setting your bot to "Private" inside the Discord Developer Portal so that people can't invite and use your bot
2. Clone the Storeman-Bot repo
```
git clone https://github.com/Tkaixiang/Storeman-Bot.git
```
3. Move into the directory, install dependencies, and also install `pm2` and `ts-node`
```
cd Storeman-Bot
npm i
npm i -g ts-node
npm i -g pm2
```
4. Create a `.env` file with the necesarry information
```
nano .env
```
and add the following into the file:
```
STOCKPILER_TOKEN=<YOUR_BOT_API_TOKEN_HERE>
NODE_ENV=production
STOCKPILER_CLIENT_ID=<YOUR_BOT_CLIENT_ID_HERE>
```
*You may add a `STOCKPILER_GUILD_ID=<GUILD_ID>` during development*

5. Start Storeman Bot by using:
```
sudo -u www-data pm2 start index.ts
``` 
6. Inside your Discord server, the bot should now be online, if it isn't, check 
```
sudo -u www-data pm2 logs <process_ID_of_bot>
```
for any errors

7. Inside your Discord server, type `/spsetpassword <password>` to setup a new password for usage in the Stockpiler app
    - This is your **Bot Password** for later on
8. Type `/splogichannel set <a_channel>` to set a channel as the `"logi-channel"` where Storeman Bot will send the scanned information
    - Ensure that Storeman Bot has **permissions to send & edit messages** inside that channel
9. You can set **targets** by typing `/sptarget set`

## Important Remarks
- A HTTP server will be started on `0.0.0.0:8090` so please allow that port through any firewalls you have
    - The **Bot Host** for later on is hence `http://<YOUR_SERVER_IP>:8090`