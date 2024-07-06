# NOTE 

NEVER change the file names. That will break the bot.

<hr>

# Commands display in /commands
When setting the collectible name and bot name while configuring, it doesn't change the slash commands' names when you do `/commands` though. So that's what you should change. So in GitHub, search "kirbo" and replace all mentions of kirbo with your collectible name.

> You may also think about changing all mentions of "countryball" and "countryballs" to your collectible name. ***Don't.*** Most will be changed automatically to your collectible name, and some are essential to the functioning of your bot. 

# Remove mentions of "KirboDex Support Server"
- In `ballsdex/packages/players/cog.py`, replace `line 164` with whatever message you want when an error occurs when running a command.

- In `ballsdex/packages/config/components.py`, `line 20` and `ballsdex/packages/info/cog.py`, `line 111`, replace "KirboDex" with the name of your dex bot and ONLY that.

- In `ballsdex/core/bot.py`, replace `lines 393, 399, 425, 457 and 463` with whatever message you want when an error occurs when running a command.

# Remove mentions of KirboDex

- In `ballsdex/packages/config/cog.py`, `line 25`, replace "KirboDex" with your dex name.

- In `ballsdex/packages/balls/cog.py`, `line 237`, replace "KirboDex" with your dex name.