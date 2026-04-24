## Ids
After setting your bot token, you'll still need to set the Ids so that the program knows *where*, and *what* to look for.

If you haven't already, you'll need to enable developer mode for this. <br>
![A screenshot of enabling developer mode in your discord settings](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/discord-ids/developer-mode.png)
<br>You can disable developer mode immediately after, as its not required for anything other than copying Ids.

## Server Id
Right click on your server icon, <br>
![A screenshot of a server icon](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/discord-ids/server-icon.png)

And at the bottom of the right click menu, you should see "Copy Server Info", where you can copy the Server Id. <br>
![A screenshot of copying a server Id](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/discord-ids/copy-server-id.png)

This can then be pasted into your `settings.toml`, as follows:
```
[discord]
token = "your token from earlier"
server_id = 1407568711925370900
```

*If you attempt to set `server_id` to one the bot isn't in, then the program will error. Please do not surround this value with quotes, it should remain just a plain number.*

## Role Ids

### Foreword
Before you set your Role Id's, you should first know *why* its set up in such an odd way, as it solves a pretty important problem.

If you have both Ko-fi and Patreon supporters, and you use the same supporter role for each bot, then they will randomly assign and remove roles from users. This is because they both have a different list of supporters, and you'll need to give them separate roles for them to work properly.

In order to account for this, the settings file allows you to define a tier name, and a list of roles for that tier. To help visualize, here's an example:
```
[discord.roles]`
"Super Duper Supporters" = [1407576171125801020, 1412347090151145482]
"Super Supporters" = [1407576104688025630, 1412347302756093993]
"Supporters" = [1407576019166302359, 1412347424080531589]
```
In this example, each tier of supporters has two roles. One for Patreon, and one for Ko-fi. This allows us to list all supporters within a given tier, without having to separate them by platform.


### Setup
First, enter the name of each supporter tier into the left side of the roles
- This is the name that'll be displayed above a list of each of the supporters in that tier.
- It can be anything you want, it doesn't have to match the actual role name, but you'd want it to be similar.
- The final role list will be displayed in the same order as you enter it here, so I recommend putting higher tier supporters first.
- You may enter as many tiers or roles for tiers as you want, there is no limit.

Something like this:
```
[discord.roles]
"Tier 2 Supporters" = []
"Tier 1 Supporters" = []
```

Next, navigate to your server settings, <br>
![A screenshot of server settings](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/discord-ids/server-settings.png)

Then server roles, <br>
![A screenshot of server roles](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/discord-ids/server-roles.png)

Copy a role ID,
![A screenshot of copying role Ids](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/discord-ids/copy-role-id.png)


And paste it into your settings, based on this example:
```
[discord.roles]
"Tier with only one role" = [ 1412347090151145482 ]
"Tier with two roles" = [ 1407576104688025630, 1407576019166302359 ]
```

Repeat until you've copied each of the id's for your supporter roles. Note that you must keep the roles within [ the brackets ], and separate ID's with commas, as otherwise the program will mistake it for one very large number.