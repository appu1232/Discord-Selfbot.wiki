# Custom Cogs

**General info:** The `cogs` folder is home to most of the bot's commands. Each py file here is a "cog" which the bot loads on startup, giving it access to the commands the cog has. Adding a custom cog is as simple as dropping it in the `cogs` folder and restarting the bot or executing the command `load cogs.name_of_cog` where `name_of_cog` is the file name.

Currently, the bot supports several add-ons that can be downloaded already with the `>cog` command. [Here are all of them.](https://github.com/LyricLy/Selfbot-Cogs/tree/master/cogs)

**Installing Add-ons**

- `>cog list` - view the list of available add-ons
- `>cog view <name of cog>` - view info about this cog (what it does, who made it, etc.)
- `>cog install <name of cog>` - installs the cog
  + Follow this up with `>load cogs.name_of_cog` to load the cog and start using it.

**Creating add-ons and adding it to the cogs list**

- This will require python experience as well as some experience with discord.py at the minimum. If you know what you are doing, create the cog and ensure that it works without any problems with the bot. Then, add it to the cogs list by following [these instructions.](https://github.com/LyricLy/Selfbot-Cogs/wiki/Adding-a-cog-to-the-server) This will allow anyone that uses this bot to seemlessly download and install your cog view the `>cogs` command as shown above.