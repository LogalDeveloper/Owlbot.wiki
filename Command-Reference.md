# Command Reference

A quick listing of all commands included with Owlbot.

## Built-in

| Command | Aliases | Description |
|---------|---------|-------------|
| `!about` | | Display bot version and project link. |
| `!connect` | | Send a private link to connect your browser to your Owncast chat user for protected Owlbot pages. |

## Clips

| Command | Aliases | Description |
|---------|---------|-------------|
| `!clip` | | Create a clip from the current stream. |
| `!clips` | | Send a link to the clips list page. |
| `!delclip` | | Delete a clip by ID. |

For more information, see [Clips](Clips).

## Custom Commands

| Command | Aliases | Description |
|---------|---------|-------------|
| `!addcommand` | `!addcmd` | Create a new custom command. |
| `!editcommand` | `!editcmd` | Edit an existing command's response. |
| `!deletecommand` | `!delcmd` | Delete a custom command. |
| `!commandmodonly` | `!cmdmodonly` | Toggle moderator-only access. |
| `!resetcommand` | `!resetcmd` | Reset a command's use counter to 0. |
| `!editcounter` | `!editcount` | Set, increment, or decrement a named counter. |
| `!commandcooldown` | `!cmdcooldown` | Set a cooldown in seconds. |
| `!addalias` | | Add an alias to a command. |
| `!removealias` | | Remove an alias from a command. |
| `!listcommands` | `!listcmds` | Send a link to the command list page. |

For more information, see [Custom Commands](Custom-Commands).

## Polls

| Command | Aliases | Description |
|---------|---------|-------------|
| `!poll` | | Start the poll creation process. Sends a private link to the creation form. |
| `!vote` | | Vote in the active poll. With a number, votes directly (single-select only). Without arguments, sends a voting page link. |
| `!endpoll` | | End the active poll early and announce results. |
| `!cancelpoll` | | Cancel the active poll without saving results. |

For more information, see [Polls](Polls).

## Quotes

| Command | Aliases | Description |
|---------|---------|-------------|
| `!quote` | `!q` | Display a random quote, or a specific quote by ID. |
| `!addquote` | | Add a new quote. |
| `!deletequote` | `!delquote` | Delete a quote by ID. |
| `!listquotes` | | Send a link to the quotes list page. |

For more information, see [Quotes](Quotes).

## Timers

| Command | Aliases | Description |
|---------|---------|-------------|
| `!addtimer` | | Create a new empty timer with an optional name. |
| `!settimermessage` | | Set the message text for a timer. |
| `!settimerinterval` | | Set the interval (simple duration or cron expression). |
| `!settimerlines` | | Set minimum chat lines between firings. |
| `!enabletimer` | | Enable a timer. |
| `!disabletimer` | | Disable a timer. |
| `!deletetimer` | | Permanently delete a timer. |
| `!listtimers` | | Send a link to the timer list page. |

For more information, see [Timers](Timers).
