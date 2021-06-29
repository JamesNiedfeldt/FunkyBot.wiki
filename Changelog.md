### Version 2.0.1
- The `!hello` command now lists the most popular commands as well as the number of timers (reminders and polls) that are currently running.
- The `!game` command no longer returns pinball tables.
- When searching for a random `!magic` card with additional Scryfall search syntax, the `|` character is now used to separate the word "random" from the search syntax. For example, searching for a random red and green commander would now be done by sending `!magic [random|is:commander c=gr]`.
- The `!magic` command now returns an error if an argument has nothing to the left of a `|` character (eg, `!magic [|lea]`).
- The `!magic` command is now more accurate with returning the correct card if a specific printing is requested but not found.
- Text with dynamic variables now properly pluralize (eg, "1 hour" instead of "1 hours").
- :boom: Fixed bug where the `!game` command would fail if the retrieved game was missing some information.
- :boom: Fixed bug where the `!calc` command would not properly read equations if there were more negative symbols than operands.
- :computer: Added the `reset_command_usage` property to `files/funkybot.conf`. This is a boolean property that determines whether or not to clear command usage statistics that are listed when the `!hello` command is used. 
    - If the property is set to false, any uses of commands will be recorded and persist even if FunkyBot is restarted. 
    - If this property is set to true, then when FunkyBot starts up it will act as if no commands had been logged for statistics.
    - Note that this property is checked when FunkyBot starts up, not shuts down. If the property is set to true (ie, configured to forget usage stats) but set to false _before_ starting FunkyBot up again, then the statistics from the last runtime will not be forgotten. Likewise if the property is set to false (ie, configured to remember usage stats) but set to true before starting FunkyBot again, the stats will be forgotten.
- :computer: **IMPORTANT:** Starting with FunkyBot version 2.0.1, the database file used to keep track of reminders is renamed from `reminders.db` to `funkydata.db` as it now holds more data, resulting in the need of a more accurate name. This change does not destroy the data from the old `reminders.db`, however data can no longer be read from that file. It is possible to save data from `reminders.db` by renaming the file to `funkydata.db` _before_ running the new version of FunkyBot. If the new version of FunkyBot is started before renaming the file, then the only way to get lost data from `reminders.db` is to manually migrate it into the new database.
---
### Version 2.0.0
- :star: FunkyBot commands now use a different syntax for arguments.
    - Instead of arguments surrounded by _double_ brackets and separated by the `|` character, individual arguments now must be in their own separate set of _single_ brackets. For example, now instead of `!choose [[X|Y]]`, you would send `!choose [X][Y]`.
    - Commands that take multiple arguments can read them from anywhere in the message, even if there are characters in between them.
    - This change also means that the `|` character is no longer used in parsing arguments (except for `!magic`, see below) meaning it can be used in the argument itself.
- :star: Added the `!game` command to search [Giant Bomb](https://giantbomb.com) for video game information.
    - Send a single game name to search for it and get certain information such as platforms, companies that worked on it, and similar games.
    - For example, to search for Minecraft, send: `!game [Minecraft]`.
- :star: Added the `!rps` command to play rock paper scissors.
    - Send either `rock`, `paper`, or `scissors` to play against FunkyBot.
    - For example to play rock paper scissors choosing paper, send: `!rps [paper]`.
- `!remind` and `!announce` have received additional flexibility in how they parse dates.
    - They can now accept 2-digit years. For example, `21` will be read as `2021`.
    - Timezones are now expected in hour offsets rather than as 4-digit time offsets. For example, instead of `-0600` or `+1250`, you would now use `-6` or `+12.5` respectively.
    - The date argument is now optional. If it is missing, the date is set to the current date based on the timezone passed in to the argument. For example, sending `!remind [6:00 pm -6]` will set a reminder for 6:00 pm on the current date in the UTC-6 timezone.
- The `!magic` command has additional functionality and a change in the embedded result.
    - Magic card embeds are now colored according to the cards' color identity.
    - Cards with multiple text boxes on the same face are now formatted in the embed differently to save on space.
    - You can now search for specific printings of Magic cards by adding the `|` character and the set code you want to search for, such as `!magic [Lightning Bolt|4ED]`. If FunkyBot can't find that particular printing, it will run a general search for the card. This is currently the only command that still uses the `|` symbol to parse arguments.
- The `!calc` command can now accept more complex equations.
    - It can now differentiate better between negative numbers and the subtraction symbol. For example, `6-6` would originally result in an error as FunkyBot would read it as "six negative six"; now FunkyBot properly reads it as "six minus six" and returns `0` as expected.
    - It can now support implicit multiplication. For example, `2(2)` would originally result in an error; now FunkyBot reads it as `2 * 2` and returns `4` as expected.
    - It now supports base 10 logarithms `log()` and absolute value `abs()` as functions.
- The `!hello` command now contains an abridged list of changes, as well as a link to the full changelog.
- The `!magic` and `!wiki` commands now add their API hosts' website in their embed footers.
- Arguments that accept messages in addition to proper arguments (such as `!remind` or `!poll`) will now collapse extra spaces down to a single one between each word.
- The command list provided by `!help` is now much easier to read.
- :computer: Added a configuration file, `files/funkybot.conf`, to allow for easy customization of certain aspects. More properties may be added in the future. Editing properties requires restarting FunkyBot. If any properties (not related to enabling/disabling commands) are missing or malformed, FunkyBot will not start.
    - Name and email used for API requests as well as the bot's login token are now stored in this file.
    - The Giant Bomb API key used for the `!game` command is stored in this file. If the command is disabled (see below for disabling commands) then this value can be left blank, but the property must still exist in the conf file.
    - Certain values used by FunkyBot, such as maximum number of arguments in some commands or the maximum time allowed for `!time` can be customized via configuration properties.
    - You can now set whether or not `!react` and `!cute` delete their respective messages when they post pictures. `!cute` being able to delete messages is a new feature. If message deletion is enabled but FunkyBot's permissions do not allow it to delete messages, it will act as normal and post the picture without deleting the message.
    - Commands can now be disabled by adding a property to the conf file, such as `magic=false`. There are default properties set to `true` in the `files/funkybot.conf.sample` file that only exist there for convenience as those commands make API requests or tag @everyone and thus may be likely candidates for disabling. Setting a command's property to `true` is redundant, as if a command isn't present in the conf file it is considered enabled by default.
- :boom: Fixed bug where `!remind` and `!announce` would not correctly accept time between 12:00 and 12:59 AM or PM.
---
### Version 1.9.0
- :star: Added the `!calc` command to perform mathematical calculations.
    - Send a single equation as an argument to calculate it. This command can support +, -, *, /, ^ (exponent) operators, the sqrt() (square root) function, and parentheses.
    - For example, to calculate 6 plus the square root of 4, send: `!calc [[6 + sqrt(4)]]`
- Separated `!remind` into `!remind` and `!time`. Now, `!remind` and `!announce` only support date arguments, while `!time` only supports duration arguments.
- When a user sends an incorrect command, FunkyBot tries to make more accurate suggestions. Certain common mistakes will provide specific suggestions.
- When FunkyBot makes a suggestion of a command to use after a user enters an incorrect command, that user can respond with `!yes` within 15 seconds to automatically use that command with any arguments they tried to send with the incorrect command.
- :boom: Fixed a bug where `!roll` wouldn't accept an argument of `2`.
- :boom: Fixed a bug where reminders and announcements wouldn't trigger after FunkyBot resets.
---
### Version 1.8.6
- FunkyBot now makes suggestions to users when they try to enter a command that doesn't exist.
- The `!magic` command now provides the card's price in USD in the embed footer.
- Made `!cute` and `!react` commands less likely to post images recently posted using them.
---
### Version 1.8.5
- `!binary` and `!hex` can now convert up to three numbers.
- `!roll` can now roll up to five dice. If more than one die roll is requested, FunkyBot will calculate the total rolled in addition to each individual result.
- Changed dashes used in help messages and changelog to bullets to increase readability.
- Increased poll running time from one hour to three.
- Slightly changed the possible answers for the `!ask` command to make noncommittal answers less common.
---
### Version 1.8.4
- FunkyBot's Discord status now displays `!help`.
- Made the confirmation message when setting an announcement distinct from when setting a reminder.
- The `!hello` command now contains a list of user-facing changes and a link to [FunkyBot's GitHub repository](https://github.com/JamesNiedfeldt/FunkyBot).
- Links from `!magic` and `!wiki` searches are now in their embed titles, rather than separately in the message.
---
### Version 1.8.3
- Added support for searching for modal double-faced cards in the `!magic` command.
- :boom: Fixed bug where incorrectly formatted arguments for `!remind` and `!announce` would still ask for confirmation to start a reminder.
---
### Version 1.8.2
- FunkyBot now sends more useful suggestions to correct command usage when a user sends incorrectly formatted arguments.
- Increased the maximum value able to be calculated by `!binary` from 1023 to 65535.
---
### Version 1.8.1
- Changed the `!shibe` command to `!cute`. This command no longer discriminates against non-shiba cute animals.
- Message text FunkyBot sends when setting up polls or displaying results is now friendlier and more clear.
---
### Version 1.8.0
- :star: Added the `!poll` command to create polls that server members can vote on.
    - Send `!poll` and between two and five options to vote on. Anywhere outside of the arguments will be listed as the poll question.
    - Polls will run for one hour. To vote, members can click on emoji reactions created by FunkyBot corresponding to the poll choice. 
    - After the poll time is up or the poll's creator chooses to end it, FunkyBot will tally the votes and display the results.
    - For example, to poll people on what their favorite color is, send `!poll What is your favorite color? [[Red|Yellow|Blue]]`
- Unified style and grammar in help messages.