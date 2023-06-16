:speech_balloon: All commands begin with `/factions` (or `/f` shortcut).

:information_source: Some commands can only be accessed under certain conditions, such as being factionless for `/factions join`, or being a Leader or Owner for `/factions declare`.

:grey_question: This mod supports the Fabric Permissions API. Any permissions marked with this symbol are required to execute that command. When the permission is not set, most commands default to operator permission level 0.

## General

<details>
<summary>/factions create &lt;faction name&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Creates a faction with the given name.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.create`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Requirements: factionless

</details>

<details>
<summary>/factions join &lt;faction name&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Joins a faction with that name given it's open or you're invited.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: **Permissions:** `factions.join`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Requirements: factionless

</details>

<details>
<summary>/factions leave</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Leaves your current faction, given that you're not the current owner.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.leave`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Requirements: in a faction, not the owner

</details>

<details>
<summary>/factions info [&lt;faction&gt;]</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Displays your/another faction's description, members and power levels.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.info`, `factions.info.other`

</details>

<details>
<summary>/factions list</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Displays faction members and power levels for every faction.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.list`

</details>

<details>
<summary>/factions map</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Displays a map in chat of nearby claims.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.map`

</details>

<details>
<summary>/factions disband</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Disbands your current faction, given that you're the owner.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.disband`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Requirements: is owner

</details>

<details>
<summary>/factions safe</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Opens your faction's safe, if it's enabled within the config.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.safe`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Requirements: in a faction

</details>

### User settings

<details>
<summary>/factions settings chat [global|faction|focus]</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Changes which chat you're currently sending and receiving from.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:information_source: `global` sends to everyone on the server, and receives both `global` and `faction` chats.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:information_source: `faction` sends to only your faction members, and receives both `global` and `faction` chats.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:information_source: `focus` sends to only your faction members, and receives only your `faction` chat.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.settings.chat`

<img src="https://user-images.githubusercontent.com/14541442/124733371-b5754b80-df46-11eb-882b-489379490006.png" alt="chat example">
</details>

<details>
<summary>/factions settings radar</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Toggles displaying the faction of the chunk you're currently standing inside on the hud.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.settings.radar`

</details>

<details>
<summary>/factions settings sound [all|warnings|factions|none]</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Changes what type of sounds the mod will play.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:information_source: `all` plays all sounds.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:information_source: `warnings` only plays warnings sounds (eg. placing a block inside another factions claim).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:information_source: `faction` only plays faction event sounds (eg. faction losing power).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:information_source: `none` disables all the sounds.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.settings.sounds`

</details>

## Faction Management

### Claiming

:grey_question: Requirements: is commander

<details>
<summary>/factions claim list</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Lists all your faction claims.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.claim.list`

</details>

<details>
<summary>/factions claim add [&lt;size&gt;] [force]</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Claims the chunk you're standing in, or a radius around it.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:information_source: The `size` parameter is limited to a max of 7 (15x15, 225 chunks).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:warning: The `force` parameter will ignore faction power and claim anyway, be careful!

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.claim.add`, `factions.claim.add.size`, `factions.claim.add.force`

</details>

<details>
<summary>/factions claim remove [&lt;size&gt;|all]</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Removes the claim on the chunk you're standing in, or a radius around it.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:information_source: The `size` parameter is limited to a max of 7 (15x15, 225 chunks).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:warning: The `all` parameter will remove all claims, be careful!

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.claim.remove`, `factions.claim.remove.size`, `factions.claim.remove.all`

</details>

<details>
<summary>/factions claim auto</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Toggles automatically claiming every chunk you walk in.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.claim.auto`

</details>

### Home

<details>
<summary>/factions home</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Warps you to your designated faction home.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.home`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Requirements: in a faction

</details>

<details>
<summary>/factions home set</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Sets your faction home to your current position.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.home.set`

</details>

<details>
<summary>/factions claim access [increase|decrease]</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Change the faction rank needed to break blocks, etc. in that claim.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.claim.access`, `factions.claim.access.increase`, `factions.claim.access.decrease`

</details>

### Invite

:grey_question: Requirements: is a commander

<details>
<summary>/factions invite add &lt;player name&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Invites that player to join your faction.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.invite.add`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Requirements: is a leader

</details>

<details>
<summary>/factions invite list</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Lists all your faction's outgoing invites.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.invite.list`

</details>

<details>
<summary>/factions invite remove &lt;player name&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Removes that player's invite to your faction.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.invite.remove`

</details>

### Rank/Player Managment

:grey_question: Requirements: is a leader

<details>
<summary>/factions rank promote &lt;player name&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Promotes a player in your faction.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.rank.promote`

</details>

<details>
<summary>/factions rank demote &lt;player name&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Demotes a player in your faction.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.rank.demote`

</details>

<details>
<summary>/factions rank transfer &lt;player name&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Transfers the ownership of the faction to another player.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.rank.transfer`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Requirements: is the owner

</details>

<details>
<summary>/factions kick &lt;player name&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Kicks a player out of your faction.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.kick`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Requirements: is a leader

</details>

### Faction Settings

:grey_question: Requirements: is a leader

<details>
<summary>/f modify open &lt;true|false&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Sets your faction to public (true) or invite only (false).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.modify.open`

</details>

<details>
<summary>/f modify description &lt;faction description&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Sets your faction description.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.modify.description`

</details>

<details>
<summary>/f modify color &lt;color&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Sets your faction color.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.modify.color`

</details>

<details>
<summary>/f modify motd &lt;motd&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Sets your faction motd.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.modify.motd`

</details>

<details>
<summary>/f modify name &lt;name&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Sets your faction name.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.modify.name`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Requirements: is the owner

</details>

### Relationships

:grey_question: Requirements: is a leader

<details>
<summary>/f declare ally &lt;faction name&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Declares a faction as an ally.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.declare.ally`

</details>

<details>
<summary>/f declare neutral &lt;faction name&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Declares a faction as neutral.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.declare.neutral`

</details>

<details>
<summary>/f declare enemy &lt;faction name&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Declares a faction as an enemy.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.declare.enemy`

</details>

#### Permissions

<details>
<summary>/f permissions [add | remove] &lt;permission name&gt; faction &lt;faction name&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Adds or removes a permission from a faction

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.permission.add.faction` or `factions.permission.remove.faction`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Requirements: is a leader

</details>

<details>
<summary>/f permissions [add | remove] &lt;permission name&gt; guest</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Adds or removes a permission from all guests in your faction

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.permission.add.guest` or `factions.permission.remove.guest`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Requirements: is a leader

</details>

## Admin

:information_source: All commands within this category require the `requiredBypassLevel` operator permission level unless specified otherwise through the Fabric Permission API, see the config for more information.

<details>
<summary>/f admin bypass</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Toggles the ability to bypass other factions' claims.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.admin.bypass`

</details>

<details>
<summary>/f admin reload</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Reloads Dynmap markers if it is installed.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.admin.reload`

</details>

<details>
<summary>/f admin power &lt;power&gt; &lt;faction name&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Adds `power` to the given faction, can be negative.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.admin.power`

</details>

<details>
<summary>/f admin spoof &lt;player&gt;</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: When running commands, run as this person

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:information_source: When run without an argument it will clear the spoof

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.admin.spoof`

</details>

<details>
<summary>/f admin audit</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:speech_balloon: Checks saved data to ensure no issues like a faction with no owner, claims or homes in dimensions that don't exist, etc.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:grey_question: Permissions: `factions.admin.audit`

</details>
