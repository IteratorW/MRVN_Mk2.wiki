Here you can find some information on default bot extensions, contained in "extensions" folder in this repo.

# Bot Status
This extension provides an ability to change your bot's status (bot owners only)

A status can have a Discord-status (such as online, idle, dnd and invisible), an activity (playing, watching, etc.) and a text.

You can add a status to the list using `/bot_status add` and remove a status using `/bot_status remove`.

Each status from the list is cycled every 30 seconds. If you add or remove a status, the current status resets to the first in the list.

# Execute
This extension allows bot owners to execute Python code and run shell commands. This, of course, is very dangerous in wrong hands, since all the code is executed on the machine that runs the bot, with no restrictions. Be careful when executing someone else's code, or, better yet, just remove this extension if you don't need it.

# Fun Stuff
This extension adds a variety of useless commands and features to the bot.

# Moderation
This extension adds some commands to assist moderators in... moderating. Here's a list of commands:

### `/ban` or `/unban`
Bans or unbans the specified member.

### `/mute` or `/unmute`
Timeouts or removes a timeout from the specified member.

### `/purge`
Bulk-removes up to 100 last messages from a channel where the command was executed.

# Search
This extensions allows bot users to search in a variety of places.

You can perform a search in: google (both a website search and image search), youtube and Wikipedia.

## Setting up

In order to search in Google and Youtube you need to create a CSE (Custom Search Engine)

You can use this API for free, however, you are limited to 10k requests a day (which is not a problem, I think)

Create a CSE here: https://cse.google.com/cse/all

When creating a CSE, you will be required to specify a site to search in. Since we need to search the entire web, you will need to specify any valid site and then remove in later in the control panel.

Also make sure to enable these options: `Image Search`, `Search the entire web`

Get an API key from "Custom Search JSON API" Get Started button.

## Environment Variables

### Google CSE CX | `mrvn_search_cse_cx`
CX (Search Engine ID).

### Google CSE API Key | `mrvn_search_cse_api_key`
API Key of your CSE.

## Settings

### Safe Search | `safe_search`
If enabled, safe search will be activated for Youtube, Google Website and Image search.

# Statistics
This extension provides stats on most used commands in a guild and daily messages in a guild.

Use commands `/stats messages` and `/stats commands` accordingly.

# Vision
This extension uses a third-party API to analyze images. Command `/vision` requires a photo and returns all recognized text and a description on what happens in it.
