Since v1.6, I've added Rocket Translation.
With Rocket Translation, you can use your own formatted text, even with mIRC standard colours and **bold**!

**Note:** If you got any questions don't hesitate to ask for help!

This is the default translation file:
```xml
<?xml version="1.0" encoding="utf-8"?>
<Translations xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <TranslationEntry Id="game_ircjoin" Value="[IRC JOIN] {irc_usernick} has joined IRC channel." />
  <TranslationEntry Id="game_ircpart" Value="[IRC PART] {irc_usernick} has parted IRC channel." />
  <TranslationEntry Id="game_ircsay" Value="[IRC] {irc_usernick}: {irc_message}" />
  <TranslationEntry Id="irc_playerslist" Value="Connected Players[{players_amount}/{players_max}]: {players_list}" />
  <TranslationEntry Id="game_ircpm" Value="[IRC PM] {irc_usernick}: {irc_message}" />
  <TranslationEntry Id="game_ircbroadcast" Value="[IRC Broadcast]: {irc_message}" />
  <TranslationEntry Id="irc_kicksuccess" Value="[SUCCESS] Player {irc_targetnick} is kicked!" />
  <TranslationEntry Id="irc_pbansuccess" Value="[SUCCESS] Player {irc_targetnick} is banned!" />
  <TranslationEntry Id="irc_sbansuccess" Value="[SUCCESS] SteamID {irc_targetsteamid} is banned." />
  <TranslationEntry Id="irc_unbanresponse" Value="Unban response: {irc_response}" />
  <TranslationEntry Id="irc_onsave" Value="Saving server settings..." />
  <TranslationEntry Id="game_onsave" Value="[IRC] Saving server settings..." />
  <TranslationEntry Id="irc_saveexec" Value="Save response: {irc_response}" />
  <TranslationEntry Id="game_saveexec" Value="[IRC] Server settings, Player items saved!" />
  <TranslationEntry Id="game_shutdownwarning" Value="[IRC WARNING]: SERVER IS SHUTTING DOWN IN {shutdown_secs} SECONDS!" />
  <TranslationEntry Id="irc_shutdownwarning" Value="Shutting down in {shutdown_secs} seconds" />
  <TranslationEntry Id="irc_onchat" Value="[CHAT] {playername}: {message}" />
  <TranslationEntry Id="irc_onplayerconnect" Value="[CONNECT] {playername} has connected!" />
  <TranslationEntry Id="irc_onplayerdisconnect" Value="[DISCONNECT] {playername} has disconnected!" />
  <TranslationEntry Id="irc_onplayerdeath_unknown" Value="[DEATH] {playername} has died." />
  <TranslationEntry Id="irc_onplayerdeath_killed" Value="[DEATH] {playername} has been killed by {killername}. (Cause:{cause}, Limb:{limb})" />
  <TranslationEntry Id="irc_onplayerdeath_suicided" Value="[DEATH] {playername} has suicided." />
  <TranslationEntry Id="irc_onplayerdeath_byzombie" Value="[DEATH] {playername} has been killed by a zombie." />
  <TranslationEntry Id="irc_onplayerdeath_other" Value="[DEATH] {playername} has died (Cause: {cause})." />
</Translations>
```

So, Let's talk first about the entries, and the available placeholder for each of them.

## Rocket Translation entries:

1. game_ircjoin
  * **Description:** A message printed in game chat when an IRC user joins the main channel.
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has joined the channel
    3. irc_userident - The IRC user's ident that has joined the channel
    4. irc_userhost - The IRC user's host that has joined the channel
    5. irc_channel - The channel name
2. game_ircpart
  * **Description:** A message printed in game chat when an IRC user parts the main channel.
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has parted  the channel
    3. irc_userident - The IRC user's ident that has parted the channel
    4. irc_userhost - The IRC user's host that has parted the channel
    5. irc_channel - The channel name
    6. irc_partreason - The IRC user's part reason
3. game_ircsay
  * **Description:** A message printed in game chat when an IRC user uses command !say
  * **Placeholders:**
    1. irc_usernick - The IRC user's nickname that has used this command
    2. irc_userident - The IRC user's ident that has used this command
    3. irc_userhost - The IRC user's host that has used this command
    4. irc_channel - The channel name
    5. irc_message - The !say message the user has entered
4. irc_playerslist
  * **Description:** A message printed in IRC channel when the command !players is executed
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has used this command
    3. irc_userident - The IRC user's ident that has used this command
    4. irc_userhost - The IRC user's host that has used this command
    5. players_amount - The amount of current online players
    6. players_max - The server's max players slot
    7. players_list - The list of the online players
5. game_ircpm
  * **Description:** A message printed in game chat (to a specific user) when the command !pm is executed
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has used this command
    3. irc_userident - The IRC user's ident that has used this command
    4. irc_userhost - The IRC user's host that has used this command
    5. irc_channel - The channel name
    6. irc_message - The !pm message the user has entered
6. game_ircbroadcast
  * **Description:** A message printed in game chat when the command !broadcast is executed
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has used this command
    3. irc_userident - The IRC user's ident that has used this command
    4. irc_userhost - The IRC user's host that has used this command
    5. irc_channel - The channel name
    6. irc_message - The !pm message the user has entered
7. irc_kicksuccess
  * **Description:** A message printed in IRC channel when the command !kick succeeds
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has used this command
    3. irc_userident - The IRC user's ident that has used this command
    4. irc_userhost - The IRC user's host that has used this command
    5. irc_channel - The channel name
    6. irc_targetnick - The kicked player name
    7. irc_kickreason - The reason used to kick the player
8. irc_pbansuccess
  * **Description:** A message printed in IRC channel when the command !ban succeeds **on a player name**
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has used this command
    3. irc_userident - The IRC user's ident that has used this command
    4. irc_userhost - The IRC user's host that has used this command
    5. irc_channel - The channel name
    6. irc_targetnick - The banned player name
    7. irc_banreason - The reason used to ban the player
    8. irc_banduration - The duration used to ban the player
8. irc_sbansuccess
  * **Description:** A message printed in IRC channel when the command !ban succeeds **on a steam id**
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has used this command
    3. irc_userident - The IRC user's ident that has used this command
    4. irc_userhost - The IRC user's host that has used this command
    5. irc_channel - The channel name
    6. irc_targetsteamid - The banned steam id
    7. irc_banreason - The reason used to ban the player
    8. irc_banduration - The duration used to ban the player
9. irc_unbanresponse
  * **Description:** A message printed in IRC channel when the command !unban is executed
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has used this command
    3. irc_userident - The IRC user's ident that has used this command
    4. irc_userhost - The IRC user's host that has used this command
    5. irc_channel - The channel name
    6. irc_targetsteamid - The unbanned steam id
    7. irc_response - The response from the server console
10. irc_onsave
  * **Description:** A message printed in IRC channel when the command !save is executed
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has used this command
    3. irc_userident - The IRC user's ident that has used this command
    4. irc_userhost - The IRC user's host that has used this command
    5. irc_channel - The channel name
11. game_onsave
  * **Description:** A message printed in game chat when the command !save is executed
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has used this command
    3. irc_userident - The IRC user's ident that has used this command
    4. irc_userhost - The IRC user's host that has used this command
    5. irc_channel - The channel name
12. irc_saveexec
  * **Description:** A message printed in IRC channel when the command !save has finished it's execution
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has used this command
    3. irc_userident - The IRC user's ident that has used this command
    4. irc_userhost - The IRC user's host that has used this command
    5. irc_channel - The channel name
    6. irc_response - The response from the server console
13. game_saveexec
  * **Description:** A message printed in game chat when the command !save has finished it's execution
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has used this command
    3. irc_userident - The IRC user's ident that has used this command
    4. irc_userhost - The IRC user's host that has used this command
    5. irc_channel - The channel name
    6. irc_response - The response from the server console
14. game_shutdownwarning
  * **Description:** A message printed in game chat when the command !shutdown is executed
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has used this command
    3. irc_userident - The IRC user's ident that has used this command
    4. irc_userhost - The IRC user's host that has used this command
    5. irc_channel - The channel name
    6. shutdown_secs - The amount of seconds remaining when this message was called
15. irc_shutdownwarning
  * **Description:** A message printed in IRC channel when the command !shutdown is executed
  * **Placeholders:**
    1. time - Contains the date and time of the occurrence of the event
    2. irc_usernick - The IRC user's nickname that has used this command
    3. irc_userident - The IRC user's ident that has used this command
    4. irc_userhost - The IRC user's host that has used this command
    5. irc_channel - The channel name
    6. shutdown_secs - The amount of seconds remaining when this message was called
16. irc_onchat
  * **Description:** A message printed in IRC channel when a player sends a message in game chat
  * **Placeholders:**
    1. playername - The name of the player
    2. steamid - The steamid of the player
    3. message - The chat message the player has sent
17. irc_onconnect
  * **Description:** A message printed in IRC channel when a player connects to the game
  * **Placeholders:**
    1. playername - The name of the player
    2. steamid - The steamid of the player
    3. time - Contains the date and time of the occurrence of the event
18. irc_ondisconnect
  * **Description:** A message printed in IRC channel when a player disconnects from the game
  * **Placeholders:**
    1. playername - The name of the player
    2. steamid - The steamid of the player
    3. time - Contains the date and time of the occurrence of the event
19. irc_onplayerdeath_unknown
  * **Description:** A message printed in IRC channel when a player dies without a specific reason
  * **Placeholders:**
    1. playername - The name of the player
    2. steamid - The steamid of the player
    3. time - Contains the date and time of the occurrence of the event
20. irc_onplayerdeath_killed
  * **Description:** A message printed in IRC channel when a player is killed
  * **Placeholders:**
    1. playername - The name of the player
    2. steamid - The steamid of the player
    3. time - Contains the date and time of the occurrence of the event
    4. cause - The cause of the death
    5. limb - 
    6. killername - The name of the murderer
    7. killersteamid - The steam id of the murderer
21. irc_onplayerdeath_suicided
  * **Description:** A message printed in IRC channel when a player suicides
  * **Placeholders:**
    1. playername - The name of the player
    2. steamid - The steamid of the player
    3. time - Contains the date and time of the occurrence of the event
22. irc_onplayerdeath_byzombie
  * **Description:** A message printed in IRC channel when a player is killed by a zombie
  * **Placeholders:**
    1. playername - The name of the player
    2. steamid - The steamid of the player
    3. time - Contains the date and time of the occurrence of the event
23. irc_onplayerdeath_other
  * **Description:** A message printed in IRC channel when a player dies for other reasons **not mentioned above**
  * **Placeholders:**
    1. playername - The name of the player
    2. steamid - The steamid of the player
    3. time - Contains the date and time of the occurrence of the event
    4. cause - The cause of the death

***

## Colour placeholders
I also decided to add colour placeholder because some people requested to implement colours in code, so I said why not let the owners add their own colours?

So here comes the list of the [standard mIRC colours](http://www.mirc.com/colors.html)
**Note:** I implemented the code according to the mIRC standard colours and I am not responsible if other clients have their own colour indexes.

```csharp
enum mIRC_Colours
{
white = 0, // {irccolor:white} // white
black, // {irccolor:black} // black
blue, // {irccolor:blue} // blue
green, // {irccolor:green} // green
lred, // {irccolor:lred} // light red
brown, // {irccolor:brown} // brown
purple, // {irccolor:purple} // purple
orange, // {irccolor:orange} // orange
yellow, // {irccolor:yellow} // yellow
lgreen, // {irccolor:lgreen} // light green
cyan, // {irccolor:cyan} // cyan
lcyan, // {irccolor:lcyan} // light cyan
lblue, // {irccolor:lblue} // light blue
pink, // {irccolor:pink} // pink
grey, // {irccolor:grey} // grey
lgrey // {irccolor:lgrey} // light grey
}
```

## Using mIRC colours in the translation

Using colours is easy, it's usage is ```{irccolor:COLOUR_NAME_HERE}```, and bolds usage is ```{ircbold}```