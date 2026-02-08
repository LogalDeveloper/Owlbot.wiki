# Custom Commands

The `custom_commands` module lets moderators create, edit, and delete chat commands at runtime without code changes or restarts. Commands support a placeholder system for dynamic responses.

This module is included with Owlbot and enabled by default.

## Quick Start

Create a command:

```
!addcommand !hello Hello, $(user)! Welcome to the stream.
```

Now anyone typing `!hello` in chat sees "Hello, Alice! Welcome to the stream." (with their name substituted). Edit it, add an alias, set a cooldown:

```
!editcommand !hello Hey $(user), glad you're here!
!addalias !hello !hi
!commandcooldown !hello 30
```

Delete it when it's no longer needed:

```
!deletecommand !hello
```

## Management Commands

| Command | Aliases | Usage | Permission | Description |
|---------|---------|-------|------------|-------------|
| `!addcommand` | `!addcmd` | `!addcommand !name response text` | Moderator | Create a new custom command. |
| `!editcommand` | `!editcmd` | `!editcommand !name new response` | Moderator | Edit an existing command's response. |
| `!deletecommand` | `!delcmd` | `!deletecommand !name` | Moderator | Delete a custom command. |
| `!commandmodonly` | `!cmdmodonly` | `!commandmodonly !name <on\|off>` | Moderator | Toggle moderator-only access. |
| `!resetcommand` | `!resetcmd` | `!resetcommand !name` | Moderator | Reset a command's use counter to 0. |
| `!commandcooldown` | `!cmdcooldown` | `!commandcooldown !name <seconds>` | Moderator | Set a cooldown in seconds (0 to disable). |
| `!addalias` | | `!addalias !command !alias` | Moderator | Add an alias to an existing command. |
| `!removealias` | | `!removealias !alias` | Moderator | Remove an alias from a command. |
| `!listcommands` | `!listcmds` | `!listcommands` | Everyone | Send a link to the command list web page. |

### Command Names

Command names can only contain lowercase letters, numbers, and underscores. The leading `!` in the name argument is optional (both `!addcommand !hello ...` and `!addcommand hello ...` work). Names are case-insensitive.

If a custom command name conflicts with a command from another module, creation is rejected.

## Placeholders

Custom command responses support placeholders that are replaced at runtime.

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `$(1)` through `$(9)` | Command arguments by position. Empty string if not provided. | `!greet $(1)` with `!greet Alice` produces `Alice` |
| `$(count)` | Number of times the command has been used (incremented before display). | `This command has been used $(count) times.` |
| `$(user)` | Display name of the user who ran the command. | `Hello, $(user)!` |
| `$(rand start stop)` | Random integer between `start` and `stop` (inclusive). | `$(rand 1 100)` produces `42` |
| `$(countdown date)` | Human-readable time remaining until a date. | `$(countdown Dec 25 2025 12:00:00 AM EST)` produces `3 days 4 hours` |
| `$(countup date)` | Human-readable time elapsed since a date. | `$(countup Jan 1 2024 12:00:00 AM UTC)` produces `365 days 3 hours` |
| `\$(...)` | Escaped. Outputs the literal placeholder text without expanding it. | `\$(count)` produces `$(count)` |

Placeholders are validated when a command is created or edited. If a placeholder has invalid syntax (e.g., `$(rand abc)` or `$(countdown bad date)`), the command is rejected with an error message.

Unknown placeholder names are left as-is in the output.

### Date Format

`$(countdown)` and `$(countup)` use the following date format:

```
Mon DD YYYY HH:MM:SS AM/PM TZ
```

For example: `Dec 25 2025 12:00:00 AM EST`

If the target date is in the past for `$(countdown)`, it returns "0 seconds". The same applies to `$(countup)` when the date is in the future.

**Supported timezones:** UTC, GMT, EST, EDT, CST, CDT, MST, MDT, PST, PDT, AKST, AKDT, HST.

## Cooldowns

Cooldowns are global per-command, not per-user. Setting `!commandcooldown !hello 30` means `!hello` can only fire once every 30 seconds regardless of who invokes it. A cooldown of 0 disables it.

New commands default to a 5-second cooldown.

When a command is on cooldown, the user receives a private system message with the remaining wait time.

## Moderator-Only Commands

By default, custom commands are available to everyone. Use `!commandmodonly !name on` to restrict a command to moderators. When a non-moderator tries to use a restricted command, they receive a private system message explaining why.

## Aliases

A command can have multiple aliases. All aliases share the same response, cooldown, use counter, and permissions as the primary command. Users can invoke the command with any of its aliases.

```
!addcommand !hello Hello, $(user)!
!addalias !hello !hi
!addalias !hello !hey
```

Now `!hello`, `!hi`, and `!hey` all produce the same response. Removing an alias does not affect the command or its other aliases.

Deleting a command deletes all of its aliases. If you try to `!deletecommand` an alias, the bot will warn you and suggest using `!removealias` to remove just the alias or `!deletecommand` with the actual command name.

Alias names follow the same rules as command names (lowercase alphanumeric and underscores). An alias cannot share a name with any existing command or alias from any module.

## Web UI

The module serves a command list page at `/owlbot/custom_commands/list` showing all custom commands in a table with their aliases, responses, cooldowns, and permissions. The `!listcommands` command sends a link to this page in chat.

## Examples

```
# Basic greeting
!addcommand !hello Hello, $(user)! Welcome to the stream.

# Dice roll
!addcommand !roll $(user) rolled a $(rand 1 6)!

# Stream uptime tracker
!addcommand !uptime Stream has been live for $(countup Jan 15 2025 07:00:00 PM EST).

# Event countdown
!addcommand !nextstream Next stream: $(countdown Jan 20 2025 07:00:00 PM EST)

# Use counter
!addcommand !hype The hype train has been called $(count) times! HYPE!

# Command with arguments
!addcommand !shoutout Go check out $(1)! They're awesome.

# Restrict to moderators
!commandmodonly !shoutout on

# Add aliases and set cooldown
!addalias !shoutout !so
!commandcooldown !shoutout 10

# Show literal placeholder text (escaped)
!addcommand !placeholderhelp Use \$(user) to insert your name.
```
