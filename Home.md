# Welcome to the SysSwapBot Wiki
SysSwapBot is a fork of [SysBot](https://github.com/kwsch/SysBot.NET) and provides all of the regular features, but enhances the cloning feature in SV to provide some ease of use options for its users. As of current it is able to do the following:
* Generic Cloning: Makes a duplicate of the Pokémon and offers it to the user
* Tera Type Swapping: Changes the Tera Type Override the clone has
* Ball Swapping: Changes what Ball the clone appears caught in
* OT Info Swapping: Changes the OT information of the clone
* Nickname Removal: Allows removal of a Nickname and relevant flags
* Item Swap: Changes the held item the clone has
* EV Spreads: Allows the user to specify an EV spread via nickname and have it be applied to the clone
* Set Genning: Uses a web frontend to allow the user to select various Pokémon information and have one generated for them

More details for each feature can be found in the sidebar. The Genning and EV spread features utilize a user-facing website to aid in creating the nicknames for the user to use. This site can be found at [SysSwapBotSite](https://sinthrill.github.io/SysSwapBotSite/)

## Additional Changes
There are other minor changes made to the functionality of the bot for SV, such as
* A toggle to enable Cloning while idle, providing user access to the above features without integration
* An experimental feature that allows a user to have a set number of bot interactions per encounter, determined by the host
* Having trade cooldown only begin on a successful trade, unless the user is on cooldown already
* The ability to adjust cooldown and both idle method trade codes through Discord integration
* Automatically banning users after a set number of connections during their cooldown (spamming the bot)
* Enhanced Blacklist and Whitelist features. Includes timed additions to the list that automatically expire
