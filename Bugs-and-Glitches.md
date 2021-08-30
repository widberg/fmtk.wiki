## Audio Popping

Regardless of the SFX Volume and Music Volume settings there will be some short audio pops that play at full volume sporadically while driving. These sounds originate from the Sound Manager; patching out the Sound Manager update function makes them, and every other sound, stop playing. The game thinks it is playing these sounds at the correct volume as the `DisplaySoundInfo` command shows the user selected volume for all of the sounds it displays. It is likely that they are being created using a different interface than the rest of the sounds; one that does not set the Direct Sound buffer volume to be the same as the game's internal sound structure volume. They are played with the same interface as the rest of the sounds so the bug must originate in proximity to creation.

## VSync Settings Not Honored Consistently


## Weird Driver Model Pose On Spawn


## Alt-Tab Unload Behavior


## Camp Menu Text Replacement When Exiting With GFWL


## DirectInput Support Is Broken


## Ghost Barn

