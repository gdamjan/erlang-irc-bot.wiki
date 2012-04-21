With all the plugins loaded, the bot supports the following commands (commands are written on the beginning of the line):

* `!tell <nick> something` - leave a message for another user, he'll get it as soon as he joins any channel the bot is on, or if he sends a message
* `!ask <nick> something` - alias for above
* `!title <url>` - wil fetch the url and respond with the title
* `!title` - find the title of the last url that was pasted on the channel
* `!t` - alias for above
* `!rock/paper/scissors/spock/lizard` - play the famous game against the random generator
* `!google search term(s)` - perform a google I'm feeling lucky search for the "search terms"
* `!g` - alias for above
* `!uptime` - show the bot uptime


The bot responds to CTCP-PING, CTCP-VERSION and irc invites. Also, it will detect .pdf, .tiff, .doc urls on the channel and respond with a coresponding google [docs viewer url](https://docs.google.com/viewer).

Please report problems, bugs and feature requests in the [github issues](http://github.com/gdamjan/erlang-irc-bot/issues) system.