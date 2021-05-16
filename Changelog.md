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