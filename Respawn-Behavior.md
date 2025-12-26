The way respawning works in FUEL is that as you are playing, the game saves a list of your current positions, so when you die or reset, it can place you nearby; however, there are some interesting quirks in how this was implemented that lead to weird behavior in specific instances. Ways one can die are discussed on the [Death page](Death).

## On Save

Once every second, the game will try to save the player's position three times, first with the player's current position and then again with the position `5` and `10` units away from the current position in the direction of the forward vector.

If you are greater than or equal to `10` units from the last saved respawn and your current position is "good" for a saved respawn, then the position will be saved. The position will also be saved if the list is empty, regardless of the checks, so if you somehow manage to end up underwater with an empty list, then the current position will be saved underwater, and you will end up in a respawn loop. A position is good if it is in bounds and on the ground (terrain and structures count, but the Trident on water does not), among other things. If the condition below is true, then the position is immediately discarded.

```cpp
is_out_of_area(vehicle->pos_x, vehicle->pos_z)// Out-of-area
    || vehicle->up.y < 0.0                      // Upsidedown
    || !is_all_suspension_compressed(vehicle)   // Not on the ground
    || vehicle->velocity.y < -30.0              // Falling
    || vehicle->terrain_steepness < 0.81900001  // Steep terrain: 1 - horizontal, 0 - vertical
    || vehicle->forward.y > 0.5                 // Facing too far up or down
    || vehicle->forward.y < -0.70700002         // 1/sqrt(2)
    || vehicle->underwater > 0.0                // In water
    || is_colliding(position_1, position, vehicle, vehicle)// Something physicsy is happening
```

Following this condition, there are a few more checks. The integrity of the world is validated making sure that it only saves if the world exists where you are. If the vehicle's position is within `1` unit of the position trying to be saved then it will immediately succeed. Finally, if you are over `50` units above the terrain the position will not be saved, otherwise, it will be. `is_out_of_area` actually checks if you are within +/-65500.0 along each axis, which isn't exactly an out-of-area check since out of area begins after +/-65536.0 along each axis. Also, if you are playing the demo it will instead check that you are in the demo area.

You can get it to save many positions without moving by saving where the current position and the position `10` units ahead are good, and then stay still. This is related to the `10` unit limit combined with the `10` unit projection along the forward vector leading to some interesting behavior when the player is not moving and both positions are good. This could be fixed by checking that the last saved position was strictly greater than `10` units away with a small epsilon to mitigate floating point rounding errors. This will cause the count to tick up by `2` per second as opposed to `3` because only the current position and `10`-unit projection will count, not the `5`-unit projection.

The exact series of events that leads to this behavior is that the player's current position is saved initially, then the position `10` units ahead is saved which is okay because it is far enough away from the last saved position (the current position), then the next second it will save the player's current position again which is okay because it is far enough away from the last saved position (the `10`-unit projection), this repeats forever.

## On Clear

The respawn list will be cleared if you (1) enter a hub, (2) use a helipad, (3) start a mission, or (4) are over `1000` units away from the last saved respawn.

There is a 5th, less likely, way the list will be "cleared". The size of the list is stored in an `unsigned short` and there are no apparent checks for overflows. So, if you manage to fill the list, a size of `(2^16)-1`, and then add `1` more, the size of the list will overflow and go back to `0`; in this state, the game thinks that the list isn't empty but also that it has a size of `0`. The reason the game thinks the list is not empty despite the size being `0` is that there are several size members that do not equal each other and the one that is used to check if the list is empty has not overflowed but the one used to index into the list has.

So when it tries to look up the last item in the list using `positions[size-1]`, to check if its within `10` units, it tries to access the element before the start of the list, which will at best be an erroneous out-of-bounds read and at worse be an access violation depending on how the buffer was allocated. After leaving the game running for several hours, `65535/2/3600=9.1hrs`, with the saved respawns counting up using the trick described above, the size overflowed and the game crashed with a `(C0000005, EXCEPTION_ACCESS_VIOLATION)` since the buffer was allocated at the beginning of a page and there was no accessible memory directly before that.

## On Respawn

There are a few cases where the game will respawn you. Most notably, when you die or reset, these will play the death rtc. Switching vehicles when you are in a bad position will reset you without the rtc.

While searching for the position to respawn you at, the game will search the list backward for the farthest saved respawn within `100` units. Whichever is farthest when the first saved respawn that is greater than or equal to `100` units away is encountered will be used. The saved respawn that is used, and all saved respawns following it, will be discarded from the list. If the list is empty or no saved respawns meet the criteria, the death position will be used.

When the game respawns you, it will use the terrain height at the X and Z coordinates of the position in the list, and not the Y value from the position. This means that if it saves your position while on a structure and you die, you might respawn on the terrain inside of the structure or under it. I say might because some structures count as terrain when calculating the height to spawn you at. This seems to be correlated with whether the camera can pass through them or not. If you jump off the skywalk in Redrock Bluffs, you'll respawn on the ground way below it, and of course, the camera goes right through it. However, the camera goes through the dam in Dead Lady's Lake, and you spawn on top of it, so maybe it's unrelated. On bridges, the camera will go through, and you'll spawn on the ground below them. Also, have you ever noticed that there's never a bridge with another road under it? I think either the GPS or RoadMesh don't or didn't like that, so they didn't do it. But I don't see why it wouldn't work. The bridge models are hand-placed with WorldRef_Zs, I think, so RoadMesh shouldn't care. And it's not like the intersection of the roads is known to the GPS, so it shouldn't make a difference. There is at least 1 bridge with a river under it, and rivers are roads, so it should be possible. I know "The Good, the Fast & the Dirty" career race in Dry Rigs has a bridge over the road between checkpoints 3 and 4, but it's not a road on the map, just a mesh placed to make the race look more interesting. There are probably others that I'm forgetting.
