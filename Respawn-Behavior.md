## On Save

Every second the game will try to save the position three times, first with the player's current position and then again with the position `5` and `10` units away from the current position in the direction of the forward vector.

If you are greater than or equal to `10` units from the last saved respawn and your current position is "good" for a saved respawn, then the position will be saved. The position will also be saved if the list is empty regardless of the checks. A position is good if it is in bounds and on the ground (terrain and structures count, but the Trident on water does not) among other things. If the condition below is true, then the position is bad.

```cpp
positon_is_out_of_bounds(vehicle->pos_x, vehicle->pos_z)
    || vehicle->a < 0.0
    || !meth_0x52e6d0(vehicle)
    || vehicle->b < -30.0
    || vehicle->c < 0.81900001
    || vehicle->d > 0.5
    || vehicle->d < -0.70700002
    || vehicle->e > 0.0
    || meth_0x527bf0((int *)position_1, position, vehicle, vehicle)
```

Somehow you can get it to save many positions without moving by moving a small amount so it saves and then stay still. This is probably related to the `10` unit limit combined with the `10` unit projection along the forward vector leading to some interesting behavior when the player is not moving.

The respawn list will be cleared if you (1) enter a hub, (2) use a helipad, (3) start a mission, or (4) are over `1000` units away from the last saved respawn.

## On Death/Reset

It will search the list backward for the farthest saved respawn within 100 units on death or reset. If the list is empty or no saved respawns meet the criteria the death position will be used.
