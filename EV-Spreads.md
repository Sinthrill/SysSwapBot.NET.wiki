A user has two different methods that can be used to apply an EV spread to a Pokémon while following the process in [Generic Cloning](https://github.com/Sinthrill/SysSwapBot.NET/wiki/Generic-Cloning), outlined below. All EV Spread methods will clear the nickname of the Pokémon offered back to the user.

All EV Spread nicknames follow the stat order of HP, ATK, DEF, Speed, SPAtk, SPDef.

## Applying Simple EV Spreads
This method uses only one letter per stat, which allows it to be used by players of languages that limit Pokémon nicknames to only 6 characters. The user should nickname their Pokémon based on the following letters in the stat order listed above
* "M" will set a stat to 252 EVs
* "0" will set a stat to 0 EVs
* "A" will keep the EV as it currently is
* "S" will split all remaining EVs after the above among the stats it's used for

For example, naming a Pokémon "0M0M00" will apply max EVs to ATK and Speed. A name of "MS00S0" will apply max HP EVs and split the remainder between ATK and SPAtk.

## Applying Specific EV Spreads
This method uses hexadecimal to allow a user to apply more specific spreads. There are some adjustments made to attempt to alleviate issues encountered from having a 5 digit limit in a Pokémon nickname
* Use "NN" instead of "00" to apply 0 EVs
* Use "SS" to keep the EV what it currently is

Note that some very specific spreads will still not fit within the 5 digit limit. For those the user is able to use the Pokémon that is discarded to the bot (Trashmon) to help complete the trade in a single encounter with the bot. Have the desired Pokémon be nicknamed the first 3 stats followed by 6 "N"s and the Trashmon be nicknamed 6 "S"s followed by the last 3 stats. I am hosting an [EV Nickname Calculator](http://sinthrill.me:8006/EVNickname.html) and will post the code in the near future. An example would be the following scenario
1. User wishes a spread of 70 HP, 10 ATK, 100 DEF, 100 Speed, 40 SPAtk, 186 SPDef
2. The resulting nickname would be "460A646428BA" which exceeds the 5 digit limit
3. The desired Pokémon should have a nickname of "460A64NNNNNN" to ensure that we clear any EVs in the last 3 stats
4. The Trashmon should have a nickname of "SSSSSS6428BA" to ensure we keep the stats set by the first name and apply the last 3 stats

There are yet extremely unlikely spreads that a user may encounter that will still not be possible with only 2 names. Encourage the user to attempt to split the name up, following the 2 character hex pairs for each stat, in a manner that works. If not possible, they will have to split the name into 3 parts and complete the trade over 2 bot encounters to apply the spread.

## Pokémon You Can't Nickname
If for some reason you are unable to nickname the Pokémon you wish to apply an EV spread to, you can follow the instructions for applying a specific EV spread above. The nickname in this case will be given to the Trashmon, meaning that doing spreads that require multiple nicknames will require multiple trades with the bot.