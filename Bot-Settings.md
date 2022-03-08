This page contains description of all default bot settings.

# Guild Language | `guild_lang` (default: `en`)
The language used to execute message and slash commands (if `force_guild_lang` is set to True)

Check this page for a list of allowed languages:
https://discord.com/developers/docs/reference#locales

# Force Guild Language | `force_guild_lang` (default: `False`)
Force guild language for all interactions (including slash commands, components, etc.)

# Enable Message Commands | `message_commands` (default: `True`)
If enabled, users will be able to execute slash commands from a message, using a prefix.

# Message Command Prefix | `command_prefix` (default: `!`)
Users will need to use this prefix to execute slash commands from a message.

Note: you can use these prefixes: `!`, `$`, `%`, `^`, `&`, `*`, `+`, `?`, `>`, `<`, `=`, `/`, `|`

# Allow DM Commands | `dm_commands` (default: `False`) [Global]
A global setting that enables or disables ability to run non-guild commands in bot Direct Messages.