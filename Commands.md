:speech_balloon: All commands begin with `/factions` (or `/f` shortcut).

:information_source: Some commands can only be accessed under certain conditions, such as being factionless for `/factions join`, or being a Leader or Owner for `/factions declare`.

:grey_question: This mod supports the Fabric Permissions API. Any permissions marked with this symbol are required to execute that command when the Fabric Permissions API is installed. When the permission is not set, or Fabric Permissions API isn't installed, most commands default to operator permission level 0.

## General 

<details>
<summary>/factions chat [global|faction|focus]</summary>
:speech_balloon: Changes which chat you're currently sending and receiving from.

:information_source: `global` sends to everyone on the server, and receives both `global` and `faction` chats.

:information_source: `faction` sends to only your faction members, and receives both `global` and `faction` chats.

:information_source: `focus` sends to only your faction members, and receives only your `faction` chat.

:grey_question: Permissions: `factions.chat`

<img src="https://user-images.githubusercontent.com/14541442/124733371-b5754b80-df46-11eb-882b-489379490006.png" alt="chat example">
</details>

<details>
<summary>/factions create &lt;faction name&gt;</summary>
:speech_balloon: Creates a faction with the given name.

:grey_question: Permissions: `factions.create`
</details>

<details>
<summary>/factions join &lt;faction name&gt;</summary>
:speech_balloon: Joins a faction with that name given it's open or you're invited.

:grey_question: Permissions: `factions.join`
</details>

<details>
<summary>/factions leave</summary>
:speech_balloon: Leaves your current faction, given that you're not the current owner.

:grey_question: Permissions: `factions.leave`
</details>

<details>
<summary>/factions info [&lt;faction&gt;]</summary>
:speech_balloon: Displays your/another faction's description, members and power levels.

:grey_question: Permissions: `factions.info`
</details>

<details>
<summary>/factions list</summary>
:speech_balloon: Displays faction members and power levels for every faction.

:grey_question: Permissions: `factions.list`
</details>

<details>
<summary>/factions map</summary>
:speech_balloon: Displays a map in chat of nearby claims.

:grey_question: Permissions: `factions.map`
</details>

<details>
<summary>/factions radar</summary>
:speech_balloon: Toggles displaying the faction of the chunk you're currently standing inside on the hud.

:grey_question: Permissions: `factions.radar`
</details>

<details>
<summary>/factions disband</summary>
:speech_balloon: Disbands your current faction, given that you're the owner.

:grey_question: Permissions: `factions.disband`
</details>

## Faction Management

### Claiming

<details>
<summary>/factions claim list</summary>
:speech_balloon: Lists all your faction claims.

:grey_question: Permissions: `factions.claim.list`
</details>

<details>
<summary>/factions claim add [&lt;size&gt;] [force]</summary>
:speech_balloon: Claims the chunk you're standing in, or a radius around it.

:information_source: The `size` parameter is limited to a max of 7 (15x15, 225 chunks).

:warning: The `force` parameter will ignore faction power and claim anyway, be careful!

:grey_question: Permissions: `factions.claim.add`, `factions.claim.add.size`, `factions.claim.add.force`
</details>

<details>
<summary>/factions claim remove [&lt;size&gt;|all]</summary>
:speech_balloon: Removes the claim on the chunk you're standing in, or a radius around it.

:information_source: The `size` parameter is limited to a max of 7 (15x15, 225 chunks).

:warning: The `all` parameter will remove all claims, be careful!

:grey_question: Permissions: `factions.claim.remove`, `factions.claim.remove.size`, `factions.claim.remove.all`
</details>

<details>
<summary>/factions claim auto</summary>
:speech_balloon: Toggles automatically claiming every chunk you walk in.

:grey_question: Permissions: `factions.claim.auto`
</details>

### Home

<details>
<summary>/factions home</summary>
:speech_balloon: Warps you to your designated faction home.

:grey_question: Permissions: `factions.home`
</details>

<details>
<summary>/factions home set</summary>
:speech_balloon: Sets your faction home to your current position.

:grey_question: Permissions: `factions.home.set`
</details>

### Invite

<details>
<summary>/factions invite add &lt;player name&gt;</summary>
:speech_balloon: Invites that player to join your faction.

:grey_question: Permissions: `factions.invite.add`
</details>

<details>
<summary>/factions invite list</summary>
:speech_balloon: Lists all your faction's outgoing invites.

:grey_question: Permissions: `factions.invite.list`
</details>

<details>
<summary>/factions invite remove &lt;player name&gt;</summary>
:speech_balloon: Removes that player's invite to your faction.

:grey_question: Permissions: `factions.invite.remove`
</details>

### Rank/Player Managment

<details>
<summary>/factions rank promote &lt;player name&gt;</summary>
:speech_balloon: Promotes a player in your faction.

:grey_question: Permissions: `factions.rank.promote`
</details>

<details>
<summary>/factions rank demote &lt;player name&gt;</summary>
:speech_balloon: Demotes a player in your faction.

:grey_question: Permissions: `factions.rank.demote`
</details>

<details>
<summary>/factions rank transfer &lt;player name&gt;</summary>
:speech_balloon: Transfers the ownership of the faction to another player.

:grey_question: Permissions: `factions.transfer`
</details>

<details>
<summary>/factions kick &lt;player name&gt;</summary>
:speech_balloon: Kicks a player out of your faction.

:grey_question: Permissions: `factions.kick`
</details>

### Faction Settings

<details>
<summary>/f modify open &lt;true|false&gt;</summary>
:speech_balloon: Sets your faction to public (true) or invite only (false).

:grey_question: Permissions: `factions.modify.open`
</details>

<details>
<summary>/f modify description &lt;faction description&gt;</summary>
:speech_balloon: Sets your faction description.

:grey_question: Permissions: `factions.modify.description`
</details>

<details>
<summary>/f modify color &lt;color&gt;</summary>
:speech_balloon: Sets your faction color.

:grey_question: Permissions: `factions.modify.color`
</details>

<details>
<summary>/f modify motd &lt;motd&gt;</summary>
:speech_balloon: Sets your faction motd.

:grey_question: Permissions: `factions.modify.motd`
</details>

<details>
<summary>/f modify name &lt;name&gt;</summary>
:speech_balloon: Sets your faction name.

:grey_question: Permissions: `factions.modify.name`
</details>

### Relationships

<details>
<summary>/f declare ally &lt;faction name&gt;</summary>
:speech_balloon: Declares a faction as an ally.

:grey_question: Permissions: `factions.declare.ally`
</details>

<details>
<summary>/f declare neutral &lt;faction name&gt;</summary>
:speech_balloon: Declares a faction as neutral.

:grey_question: Permissions: `factions.declare.neutral`
</details>

<details>
<summary>/f declare enemy &lt;faction name&gt;</summary>
:speech_balloon: Declares a faction as an enemy.

:grey_question: Permissions: `factions.declare.enemy`
</details>

## Admin

:information_source: All commands within this category require the `requiredBypassLevel` operator permission level unless specified otherwise through the Fabric Permission API, see the config for more information.

<details>
<summary>/f admin bypass</summary>
:speech_balloon: Toggles the ability to bypass other factions' claims.

:grey_question: Permissions: `factions.admin.bypass`
</details>

<details>
<summary>/f admin reload</summary>
:speech_balloon: Reloads Dynmap markers if it is installed.

:grey_question: Permissions: `factions.admin.reload`
</details>

<details>
<summary>/f admin disband &lt;faction name&gt;</summary>
:speech_balloon: Disbands a faction without needing to join the faction.

:grey_question: Permissions: `factions.admin.disband`
</details>