# Public Commands
## No permissions Required

### bored
Arguments: none
<br>
Gets an activity from [Bored API](http://www.boredapi.com) and displays it in an embed.

### botstats
Arguments: none
<br>
Gets the current bot statistics (Latency, guild count) and certain links (Vote, invite) and displays them in an embed.

### bugreport
Arguments: \<Message>
<br>
Sends a message to a channel in our [support server](https://discord.gg/xnY4SZV2Cd) where we can deal with it. Used to send a bug, exploit, feature request, feedback, etc.

### embed
Arguments: \<Content JSON>
<br>
Sends a custom embed to a channel using JSON from a message generator such as [nadeko.bot](https://eb.nadeko.bot)

### expand
Arguments: \<Long URL>
<br>
Attempts to take a shortened URL (such as from [bit.ly](https://bitly.com)) and return it to the original URL.

### fact
Arguments: none
<br>
Gets a random fact from a [fact API](https://uselessfacts.jsph.pl) and displays it in an embed.

### formatting
Arguments: none
<br>
Displays a helpful embed containing methods to format your discord messages with markdown.

### help
Arguments: [command name]
<br>
If a command name is supplied, it will show command information (description, usage, cooldown) and a link to the support server, otherwise it will display a list of public commands commands and a link to the support server.

### insult
Arguments: none
<br>
Gets an insult from a [insult API](https://insult.mattbas.org) and sends it in the text channel it was called in.

### joke
Arguments: none
<br>
Gets a joke from a [joke API](https://v2.jokeapi.dev) and displays it in an embed along with a link to the [joke API](https://jokeapi.dev).

### mcping
Arguments: \<type> \<ip> [port]
<br>
Attempts to ping a Minecraft server with the given information and displays a response in an embed.

### meme
Arguments: none
<br>
Gets a random meme from [r/dankmemes](https://reddit.com/r/dankmemes) and displays it in an embed, along with a link to the post author, rank, comment count, and timestamp.

### profile
Arguments: [Target user]
<br>
Gets a user's publicly accessible information and guild information (if applicable).

### randomreddit
Arguments: [subreddit]
<br>
Gets a random post from the specified subreddit or a random subreddit if none is specified.

### serverinfo
Arguments: none
<br>
Gets information about the current guild.

### shorten
Arguments: \<Long URL>
<br>
Shortens a URL. URLs are stored indefinitely. Contact Harold support by joining the [support discord](https://discord.gg/xnY4SZV2Cd) and opening a ticket, or emailing [support@theharoldbot.com](mailto:support@theharold.bot.com) with your short URL to get your URL removed from Harold. URLs (long or short) are not shared with anyone.

### sudo
Arguments: \<user>
<br>
Imitates a user by creating a webhook with their name and profile icon and sending a message using it, then deleting the webhook.

### trivia
Arguments: none
<br>
Gets a trivia question from a [trivia API](https://jservice.io) and displays it in an embed.

### xkcd
Arguments: [comic number OR `latest`]
<br>
Gets a random [xkcd](https://xkcd.com) comic, or specific one if specified.

### yomama
Arguments: none
<br>
Gets a random yo mama joke from a [yo mama API](https://yomomma.info/) and sends it in the text channel it was called in.

## Permissions Required

### decorate
Arguments: none
<br>
Replies with an ephemeral select menu that allows you to choose a theme. Choosing a theme will cause Harold to add an emoji to the beginning and end of all the channel names it has access to. Use the clear option in the select menu to remove the emojis.

### slowmode
Arguments: \<time in seconds>
<br>
Sets the channel slowmode to the specified time.
# Owner Commands

### block
Arguments: \<add|remove> \<user>
<br>
Adds/removes a blocked user. Blocked users are ignored by Harold. If an owner is blocked, they will be notified next time they attempt to use Harold.

### eval
Arguments: \<script>
<br>
Executes a script using the eval function.

### message
Arguments: \<user id> \<message>
<br>
Attempts to send a message to the user associated with the provided id.

### reload
Arguments: \<command>
<br>
Refreshes a command to update a command without restarting the bot. Mainly used with Harold Beta for debugging.

### set
#### presence
Arguments: \<online|idle|dnd|invisible>
<br>
Sets Harold's presence.
#### activity
Arguments: \<playing|streaming|listening|watching|competing> \<name> [URL]
<br>
Sets Harold's activity.
#### avatar
Arguments: \<image URL>
<br>
Set's Harolds profile image to the provided URL.

### test
Arguments: Variable
<br>
Mainly used in Harold Beta, used for testing snippets of code. Not always enabled. Arguments vary based on what is being tested.