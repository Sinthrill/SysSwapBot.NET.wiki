The following commands have been added to the bot to enable minor remote adjustments to the operation of the bot through Discord integration
* cooldown [minutes] - Sets the cooldown to the chosen number of minutes and updates the CooldownUpdate in config. Requires sudo permissions
* clonecode [trade code] - Sets the trade code for idle cloning to the chosen code. Requires sudo permissions
* distrocode [trade code] - Sets the trade code for idle distribution to the chosen code. Requires sudo permissions
* wluser [NID], [Name], [Duration:Days/Hours]\(optional), [Comment]\(optional) - Adds a user to the whitelist. If no duration is set, adds them permanently
* bluser [NID], [Name], [Duration:Days/Hours]\(optional), [Comment]\(optional) - Adds a user to the blacklist. If no duration is set, adds them permanently
* generate [Nickname] - Allows testing of a genning nickname so long as a bot running is for SV
