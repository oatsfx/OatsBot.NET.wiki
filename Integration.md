_This fork of SysBot.NET has been edited for Discord hosting over Twitch or YouTube. This means that Twitch and YouTube integration has not changed, but there have been changes to the Discord integration._

**BotGameStatus** - A new feature was added that shows what trade the bot is completing in the game status. By adding `{0}` to the game text, it will replace that with "On Trade #256". 

Example Input: `{0} | $help`
Example Output: `On Trade #256 | $help`

**PingRoleOnAltDetection** - This will help moderators or bot hosts easily identify if alternate Discord accounts are being used to abuse queues. If the bot detects the same IGN from 2 different Discord accounts, it will log it and ping whatever Discord Role ID is placed. Leave this section blank to disable Alt Detection.

**TimedMessage** - The bot will post a message as often as requested (see next section). Leave this section blank to disable Timed Messages.

**TimedMessagesTimer** - The amount of time, in minutes, to wait before posting another timed message.