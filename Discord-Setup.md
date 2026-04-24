## Token
Navigate to the [Discord Developer Portal](https://discord.com/developers/applications), and create a new application
- The name is unimportant, but feel free to customize it, as it will be a member of your supporter server

In the Bot tab of your new application, scroll down, and reset its token. <br>
![A screenshot of resetting the bot token](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/discord/reset-token.png)

Copy the new token, <br>
![A screenshot of copying a freshly reset bot token](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/discord/reset-token-copy.png)

And place it within your `settings.toml`, like so:
```
[discord]
token = "MTQ5NTMxMTkyNjY1NjM2ODc4MQ.GFdR_u.2ARoQ0po3TORSgWQWts_FMRM-1cC76pehOLVmM"
```

*Don't forget the quotes around the token.*

## Permissions
If you want your application to be able to do anything, you'll need to give it permissions. More specifically, you'll need to satisfy the required Gateway Intents, else the program will error because it can't see anything.

Scroll down further on the Bot tab, and grant the Server Members Intent. <br>
![A screenshot of providing Server Members Intent in the application settings](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/discord/gateway-intents.png)
<br>This is the only required intent, as the only thing this bot does is check member roles.

## Inviting Your Bot
Once you've finished creating your bot, and giving it the proper intents, you will need to invite it into your supporter server.

Navigate to the Installation tab, and scroll down to Guild Install in your Default Install Settings. <br>
![A screenshot of navigating to the aforementioned location in the application settings](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/discord/install-settings.png)

Give it the scope of Bot, <br>
![A screenshot depicting giving a Bot scope to an application](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/discord/install-bot-scope.png)

And provide it with Administrator permissions. <br>
![A screenshot depicting giving a Bot scope to an application](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/discord/install-administrator-perms.png)
<br>*If you'd prefer not to give the bot administrator permissions, you'll need to ensure it can view a channel that all supporters have access to, such as a general chat. Discord Bots can only see members of a server in channels that it has permission to view, so administrator guarantees it can see all members.*

Once you've set the permissions, scroll up, and copy the Install Link. <br>
![A screenshot of copying an application install link](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/discord/install-link.png)

Open a new tab, paste your install link, and then you'll be able to invite your bot into your supporter server. <br>
![A screenshot of opening an application install link](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/discord/install-link-opened.png)
