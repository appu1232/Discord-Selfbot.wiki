**Note:** I am listing these commands assuming that your cmd_prefix is set to `>` If you changed it then use your prefix instead.

Run any command by typing whatever cmd_prefix you have set followed by the command. Ex: `>about`

## General bot commands
### `about`
*Description:* `link to this github project and some more info.`  
*Usage:* `about`

### `help`
*Description:* `list of all commands and what they do (not as detailed as this section)`  
*Usage:* `help` or `help <command>`

### `restart` - restart the bot. If there is an update available it will prompt you if you want to update as well.
*Description:* `list of all commands and what they do (not as detailed as this section)`  
*Usage:* `help` or `help <command>`

### `quit` - quits the bot.
*Description:* `list of all commands and what they do (not as detailed as this section)`  
*Usage:* `help` or `help <command>`

### `update` - updates the bot to the latest version.
*Description:* `list of all commands and what they do (not as detailed as this section)`  
*Usage:* `help` or `help <command>`

### `stats` - Bot stats and some user info. Includes information such as uptime, messages sent and received across servers (since the bot started) and some other info. What it looks like:
*Description:* `list of all commands and what they do (not as detailed as this section)`  
*Usage:* `help` or `help <command>`

![img](https://i.imgur.com/YTzl1d1.png)

## Setting/cycling game and avatar
### `game`
*Description:* `list of all commands and what they do (not as detailed as this section)`  
*Usage:* `help` or `help <command>`
`>game <text>` or ``>game <text1> | <text2> | <text3> | ...`` - Set your game. If multiple are given, it will cycle through them. **The game won't show for yourself but other people can see it.** The bot sets the game status on startup as well if you set it up once. Do ``>game`` with nothing else to turn off your game.
  + ``>stream <text>=<url_to_stream>`` - Set stream.
### `>avatar`

 - sets your avatar by cycling through the images you have under the ``avatars`` folder (.jpg, .jpeg, and .png only). It will prompt you with your desired interval and whether to change randomly or in order.
  + On first use, this command will require your discord password. This is just a limitation of the API. In no way is your password being distributed. It is just stored locally and called on internally to change your avatar. Just make sure you input the password in a private channel so no one sees it.

## Custom Commands
### `>customcmds`
`>customcmds` or ``>customcmds long`` - List all custom commands. The long version is more detailed (shows all the replies for each cmd as well). A sample custom command that outputs a picture:

![img](http://i.imgur.com/gBoKnjQ.png)
### `add`
``>add <command> <response>`` or ``>add <command> <response_name> <response>`` - Add a custom command.
### `remove`
``>remove <command>`` or ``>remove <command> <response_name>`` - Remove a custom command.
- Invoke the custom command with ``.command`` or ``.command response_name`` for that specific response if multiple were given.

**See the [Custom Commands](https://github.com/appu1232/Discord-Selfbot/wiki/Creating-Custom-Commands) section for more info on how to invoke commands and set up multiple responses to the same command.**

## Google web and image search commands
### `g`
``>g <tags>`` - Google search. Depending on the type of result, certain google cards can be parsed. Some results:

![img](http://i.imgur.com/xaqzej9.png?2)
![img](http://i.imgur.com/6isT5T0.png)
### `i`
``>i <tags>`` - Google image search. ``>i <n> <tags>`` gives the nth result. An image search result:

![img](http://i.imgur.com/neisYXe.png)

**You will need a Google API key and custom search engine id in order to use the ``>i`` command. Follow the steps in the [Google API](https://github.com/appu1232/Discord-Selfbot/wiki/Google-API-Setup-for-Image-Search-Command) section to grab those.**

## Imagedump saver
### `imagedump`
This command goes through ``n`` messages in a channel and downloads all the images/gifs/webms it finds (attachments and urls). It detects and ignores duplicate images. Also has many flags that can be specified which gives more options as to what images to download and where to look.

Simple:

`>imagedump <n>` - checks the last ``<n>`` messages in this chat and downloads all the images/gifs/webms found.

More options:

`>imagedump <n> | items=<m> | before=YYYY-MM-DD | after=YYYY-MM-DD | dim=WidthxHeight | ratio=Width:Height | type=<type_of_item> | channel=<id> | user=<id>` - add any one or more of these to the command to furthur specify your requirements to find items.
  + ``items=<m>`` - when checking the last ``<n>`` messages, only download ``<m>`` items max.
  + ``before=YYYY-MM-DD`` - check ``<n>`` messages before this date. Ex: ``before=2017-02-16``
  + ``after=YYYY-MM-DD`` - check ``<n>`` messages after this date.
  + ``dim=WidthxHeight`` - only download items with these dimensions. Ex: ``dim=1920x1080`` Optionally, do ``dim>=WidthxHeight`` for images greater than or equal and ``dim<=WidthxHeight`` for less than or equal to these dimensions.
  + ``ratio=Width:Height`` - only download items with these ratios. Ex: ``ratio=16:9``
  + ``type=<type_of_item>`` - only download these types of files. Ex: ``type=png`` or ``type=gif, webm`` All options: jpg, png, gif (includes gifv), webm.
  + ``channel=<id>`` - download from a different channel (can be from a different server). Useful if you can't send messages in that channel. [Enable developer mode,](http://i.imgur.com/KMDS8cb.png) right click on the channel name, and hit ``copy id`` to get the id. Ex: ``channel=299293492645986307``
  + ``user=<id>`` - download only items posted by this user. Right click on the user to get their id. Ex: ``user=124910128582361092``
  
Example: I want a new wallpaper. I download 100 items with type .png that fit on my 16:9 monitor with at least 720p quality:

- ``>imagedump 5000 | items=100 | type=png | ratio=16:9 | dim>=1280x720``
  + Note that the number of messages to check is still needed here. You don't need any exact number, just specify a vague number of messages that you think will cover the amount.

Other imagedump options:

- ``>imagedump dir path/to/directory/`` - if you want to change where the images/gifs are automatically saved to.
  + ``>imagedump dir`` - see the current path set to save images to.
- ``>imagedump s <n>`` - downloads silently without sending a "Downloading..." message or a "Done" message at the end. Useful if you don't want to clog up the channel.
- ``>imagedump pause`` - pause any imagedumps occurring right now.
- ``>imagedump resume`` - resume any paused imagedumps. Imagedumps can be resumed even after the bot is turned off and on.
- ``>imagedump stop`` - stop any imagedump downloads occurring right now.

Note: Large number of messages specified for ``<n>`` (> 100,000) will take a decent amount of time to just fetch, let alone download. The console may be stuck at fetching for a while and may say "Unclosed client session" but it's fine, it will just take some time.

## MyAnimeList commands

- ``>mal anime <tags>`` or ``>mal manga <tags>`` - Searches MyAnimeList for specified entry. Use ``manga`` for light novels as well.
- ``>mal anime [link] <tags>`` or ``>mal manga [link] <tags>`` - Just gets the link to the MAL page instead of the full info.

A MAL search result:

![img](http://i.imgur.com/NmqmzdM.png)

## Server commands

- ``>server`` or ``>server <name of server>`` - Get various information about the server. What it looks like:

![img](http://i.imgur.com/gPF7K73.png)
- ``>server role <name of role>`` - Get info about said role.
- ``>server members`` - Uploads a txt file containing detailed information about every member on the server including join date, account created, color, top role, and more.
- ``>server avi`` or ``>server avi <name of server>`` - Gets the server image.
- ``>server emojis`` - Lists all the custom emojis for the current server.

## Misc

- ``>ping`` - Responds with ``pong`` and also gives the response time.
- ``>poll <title> = <Option 1> | <Option 2> | ...`` - Create a strawpoll.
- ``>spoiler <word> <some spoilers>`` or ``>spoiler <words> | <some spoiler>`` - Encrypt the spoiler and provides a link to decode it using ROT13. Basically spoiler tagging a message. Ex: ``>spoiler Book He lives`` or ``>spoiler Some movie | He was his brother all along``
- ``>calc`` - calculator. Ex: ``>calc 44 * (45-15)``
- ``>8ball <text>`` - let the 8ball show you your future.
- ``>choose <Option 1> | <Option 2> | ...`` - Randomly chooses one of the given options.
- ``>d`` or ``>d <n>`` - Remove the last message or last n messages you sent (along with this one). ``>d !<n>`` will wait ``<n>`` seconds before deleting the message. It will also repeatedly edit the message and count down the seconds and show a little animation. Very stupid, very unnecessary, and it abuses the rate-limit...but it's pretty funny to see people's reactions. :P
- ``>info`` or ``>info <user>`` - See various discord info about yourself or a specified user. Also, ``>info avi`` or ``>info avi <user>`` to see a bigger verion of the users profile picture.

![img](http://i.imgur.com/n4mSRyD.png)
- ``>embed`` - Make an embed out of the message. You can customize all attributes of the embed. Do ``>embed`` to see more specific instructions and the syntax.
	+ Pro tip: save custom embeds by adding the entire command as a custom command. Ex: ``>add "customembed" ">embed title=hello world | description=this is a test | color=3AB35E"``

![img](https://i.imgur.com/0VBktGI.png)

- ``>emoji <emoji>`` - Gets the image url for the specified emoji.
- ``>quote`` or ``>quote <words>`` - Quotes the last message in the channel if no words are given or finds the message (if it wasn't too long ago) with the given words and quotes that. Deleted messages can be quoted.
![quote](https://cloud.githubusercontent.com/assets/14967932/24776240/f509e02a-1aed-11e7-95f5-6ecf30eb367a.gif)  

- ``>l2g <tags>`` - Gives a https://googleitfor.me link with the specified tags for when you want to be a smartass.
- ``>gist <text>`` - posts the given text to Gist. Also can do ``>gist file /path/to/file`` to post the file if the file is in the bot folder.
- ``>regional <text>`` - send each letter in this message as regional indicator emojis.
- ``>space <text>`` or ``>space <n> <text>`` - put a space between each letter in the message. Optionally, specify how many spaces to put between each letter with ``<n>``
- ``>react <text>`` or ``>react <text> <id>`` - react to the above message with the given text. If the message id is given, it will react to that message instead.
- ``>uni <emoji>`` - convert the emoji to unicode emoji if possible.
- ``>afk <status>`` - Set your default status when you are not online Discord but the bot is still on. All options: idle, dnd, offline. Default is idle.

## Keyword logging and chat history commands

- ``>log`` - See what, where, and how you are logging/tracking. See the [Keyword Notifier](https://github.com/appu1232/Discord-Selfbot/wiki/Keyword-Notifier---User-Following-Info-and-Setup) section below for more commands used for keyword logging. A logged message:

![img](http://i.imgur.com/4I8B2IW.png)
- ``>log history <n>`` - Output/save the last ``<n>`` number of messages from the chat you just used the command in, including deleted messages.

## Python Interpreter

- ``>py <code>`` - python interpreter. Similiar to RoboDanny's ?debug command. Works with exec and eval statements. Also has the ``>load <module>`` ``>unload <module>`` and ``>reload`` cmds to load, unload, and reload modules.

Example usage of the python interpreter:

![img](http://i.imgur.com/MpAtJ7W.png)

- ``>py save <filename>`` ``>py run <filename>`` ``>py list`` ``>py view <filename>`` ``>py delete <filename>`` - Save/run/delete/view the contents of scripts. ``>py save <filename>`` saves the last ``>py <code>`` you did into a file. ``>py list`` or ``>py list <page_number>`` lets you see the list of scripts you have saved.
![pyscripts](https://cloud.githubusercontent.com/assets/14967932/24776287/1b93ec36-1aee-11e7-8418-14d91105e5f5.gif)

Alternatively, there is also the ``>repl`` command which uses an embed shell like so:
![img](https://i.imgur.com/jg2dmAq.png)

- Input by putting the code in \` like this: \`print('test')\`
- Make the shell jump to the most recent message with ``>repl jump`` and clear the current shell with ``>repl clear``
- Quit the shell with \`quit\`
- Based entirely off of eye-sigil's repl shell. Kind of unnecessarily huge and fancy but hey, it looks nice.