Factions mod contains it's own API that you can hook into to develop your own mods. To register a callback, simply call the method `register` on the event with your callback method. The namespace in which all events are contained is `io.icker.factions.api.events`, which contains each type of event (indicated by the large headers), each of them containing the actual events.

### `int` `ExampleEvent(String exampleParameter)`

:one: The first word in the header (`int`) specifies the expected return type.

:two: The second word `ExampleEvent` specifies the event name.

:heavy_plus_sign: Every parameter (`String exampleParameter`) is a value which will be passed to your callback

:fire: This symbol indicates the condition which causes this event to fire

:leftwards_arrow_with_hook: This symbol indicates a possible return value, and what it does
# Example
```java
import io.icker.factions.api.events.PlayerEvents;

import net.minecraft.entity.Entity;
import net.minecraft.util.ActionResult;

public class Example {
    public static void register() {
        PlayerEvents.IS_INVULNERABLE.register(Example::isInvulnerable); // Register the event listener
    }

    private static ActionResult isInvulnerable(Entity source, Entity target) {
        if (target.getName().asString() != "Notch") {
            return ActionResult.FAIL; // If the targets name wasn't Notch, always take damage
        }

        return ActionResult.PASS; // Name was Notch, continue on executing callbacks
    }
}

```
# Event documentation
## MiscEvents
### `void` `ON_SAVE(MinecraftServer server)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `server` saved, either due to an auto-save, shutting down, or `/save-all`
### `void` `ON_MOB_SPAWN_ATTEMPT()`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: Mob spawned

&nbsp;&nbsp;&nbsp;&nbsp;:information_source: This event is currently not implemented
## FactionEvents
### `void` `CREATE(Faction faction, User owner)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `owner` created `faction`
### `void` `DISBAND(Faction faction)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `faction` disbanded
### `void` `MEMBER_JOIN(Faction faction, User user)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `user` joined `faction`
### `void` `MEMBER_LEAVE(Faction faction, User user)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `user` left `faction`
### `void` `MODIFY(Faction faction)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `faction` modified
### `void` `POWER_CHANGE(Faction faction, int oldPower)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `faction`'s power was changed from `oldPower`
### `void` `SET_HOME(Faction faction)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `faction`'s home was set/changed
### `void` `REMOVE_ALL_CLAIMS(Faction faction)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: A member within `faction` ran `/factions claim remove all`, or the `faction` was disbanded
## PlayerEvents
### `ActionResult` `BREAK_BLOCK(PlayerEntity player, BlockPos position, World world)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `player` breaking block at `position` in `world`

&nbsp;&nbsp;&nbsp;&nbsp;:leftwards_arrow_with_hook: `ActionResult.FAIL` cancels the break event, and cancels further processing.

&nbsp;&nbsp;&nbsp;&nbsp;:leftwards_arrow_with_hook: `ActionResult.SUCCESS` continues the break event, and cancels further processing.

&nbsp;&nbsp;&nbsp;&nbsp;:leftwards_arrow_with_hook: `ActionResult.PASS` continues further processing.
### `ActionResult` `USE_BLOCK(PlayerEntity player, World world, Hand hand, BlockHitResult hitResult)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `player` using block with `hand` in `world`, with the `hitResult` raycast result

&nbsp;&nbsp;&nbsp;&nbsp;:leftwards_arrow_with_hook: `ActionResult.FAIL` cancels the use event, and cancels further processing.

&nbsp;&nbsp;&nbsp;&nbsp;:leftwards_arrow_with_hook: `ActionResult.SUCCESS` continues the use event, and cancels further processing.

&nbsp;&nbsp;&nbsp;&nbsp;:leftwards_arrow_with_hook: `ActionResult.PASS` continues further processing.
### `ActionResult` `USE_ITEM(PlayerEntity player, World world, ItemStack stack, Hand hand)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `player` using `stack` with `hand` in `world`

&nbsp;&nbsp;&nbsp;&nbsp;:leftwards_arrow_with_hook: `ActionResult.FAIL` cancels the use event, and cancels further processing.

&nbsp;&nbsp;&nbsp;&nbsp;:leftwards_arrow_with_hook: `ActionResult.SUCCESS` continues the use event, and cancels further processing.

&nbsp;&nbsp;&nbsp;&nbsp;:leftwards_arrow_with_hook: `ActionResult.PASS` continues further processing.
### `ActionResult` `IS_INVULNERABLE(Entity source, Entity target)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `source` attacking `target`

&nbsp;&nbsp;&nbsp;&nbsp;:leftwards_arrow_with_hook: `ActionResult.FAIL` cancels the damage event, and cancels further processing.

&nbsp;&nbsp;&nbsp;&nbsp;:leftwards_arrow_with_hook: `ActionResult.SUCCESS` continues the damage event, and cancels further processing.

&nbsp;&nbsp;&nbsp;&nbsp;:leftwards_arrow_with_hook: `ActionResult.PASS` continues further processing.
### `void` `ON_MOVE(ServerPlayerEntity player)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `player` moved
### `void` `ON_KILLED_BY_PLAYER(ServerPlayerEntity player, DamageSource source)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `player` killed by `source`
### `void` `ON_POWER_TICK(ServerPlayerEntity player)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `player` faction power tick occured
## ClaimEvents
### `void` `ADD(Claim claim)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `claim` added
### `void` `REMOVE(int x, int z, String level, Faction faction)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: A claim belonging to `faction` and at chunk position (`x`, `z`) in `level` was removed
## HomeEvents
### `void` `SET(Home home)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: Faction `home` set
## RelationshipEvents
### `void` `NEW_DECLARATION(Relationship relationship)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `relationship` formed
### `void` `NEW_MUTUAL(Relationship relationship)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `relationship` mutually formed
### `void` `END_MUTUAL(Relationship relationship, Relationship.Status oldStatus)`
&nbsp;&nbsp;&nbsp;&nbsp;:fire: `relationship` mutually ended, was previously `oldStatus`