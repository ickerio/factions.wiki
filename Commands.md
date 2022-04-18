All commands begin with `/factions` (or `/f` shortcut)

*Note*: Some commands can only be accessed when in a faction (e.g. `/f claim`) and others when not in a faction (e.g. `/f join`)

This mod supports the Fabric Permissions API, details can be found [here](Fabric-Permissions-API).

## General 

<details>
<summary>/f chat [global/faction/focus]</summary>
Global receives all messages & sends to everyone, Faction receives all messages & sends to your faction only, Focus only sends and receives messages from your faction
<img src="https://user-images.githubusercontent.com/14541442/124733371-b5754b80-df46-11eb-882b-489379490006.png" alt="chat example">
</details>

<details>
<summary>/f create &lt;faction name&gt;</summary>
Create a faction with the given name (Note: Faction names cannot be changed)
</details>

<details>
<summary>/f join &lt;faction name&gt;</summary>
Joins a faction with that name given it's open or you're invited
</details>

<details>
<summary>/f leave</summary>
Leaves your current faction
</details>

<details>
<summary>/f info</summary>
Displays your faction members and power levels
</details>

<details>
<summary>/f info &lt;faction name&gt;</summary>
Displays faction members and power levels. (Note: hover over the values for additional information)
</details>

<details>
<summary>/f list</summary>
Displays faction members and power levels for every faction
</details>

<details>
<summary>/f map</summary>
Displays a map in chat of nearby claims
</details>

<details>
<summary>/f zonemsg</summary>
Displays the current zone on the hud
</details>

## Faction Management

### Claiming

<details>
<summary>/f claim</summary>
Claims the chunk you're standing in
</details>

<details>
<summary>/f claim list</summary>
Lists all your faction claims
</details>

<details>
<summary>/f claim remove</summary>
Removes the claim on the chunk you're standing in
</details>

<details>
<summary>/f claim remove all</summary>
:warning: Removes all your faction claims 
</details>

### Home

<details>
<summary>/f home</summary>
Warps you to your designated faction home
</details>

<details>
<summary>/f home set</summary>
Sets your faction home to your current position
</details>

### Invite

<details>
<summary>/f invite add &lt;player name&gt;</summary>
Invite that player to join your faction
</details>

<details>
<summary>/f invite list</summary>
Lists all your faction's outgoing invites
</details>

<details>
<summary>/f invite remove &lt;player name&gt;</summary>
Removes that player's invite to your faction
</details>

### Rank/Player Managment

<details>
<summary>/f rank premote &lt;player name&gt;</summary>
Promote a player in your faction
</details>

<details>
<summary>/f rank demote &lt;player name&gt;</summary>
Demote a player in your faction
</details>

<details>
<summary>/f transferOwner &lt;player name&gt;</summary>
Transfer the ownership of the faction to another player
</details>

<details>
<summary>/f kickMember &lt;player name&gt;</summary>
Kick a player out of your faction
</details>

<details>
<summary>/f rank demote &lt;player name&gt;</summary>
Demote a player in your faction
</details>

## Faction Settings

<details>
<summary>/f modify open [true / false]</summary>
Sets your faction to public (true) or invite only (false)
</details>

<details>
<summary>/f modify description &lt;faction description&gt;</summary>
Sets your faction description
</details>

<details>
<summary>/f modify color &lt;color&gt;</summary>
Sets your faction color
</details>

## Admin

<details>
<summary>/f admin bypass</summary>
Toggles allowing players with the required bypass level to edit claimed chunks (See config value requiredBypassLevel)
</details>

<details>
<summary>/f admin reload</summary>
Reloads Dynmap markers if it is installed
</details>

## Ally

<details>
<summary>/f ally add &lt;person name&gt;</summary>
Allies the the faction that person belongs to. 
</details>

<details>
<summary>/f ally accept &lt;person name&gt;</summary>
Accept an ally invite from that person or faction.
</details>

<details>
<summary>/f ally remove &lt;person name&gt;</summary>
Removes an ally from your faction (removes the entire faction not just the person).
</details>

<details>
<summary>/f ally list</summary>
Lists current invites.
</details>