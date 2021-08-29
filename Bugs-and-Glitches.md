## Audio Popping

Regardless of the SFX Volume and Music Volume settings there will be some short audio pops that play at full volume sporadically while driving. These sounds originate from the Sound Manager; patching out the Sound Manager update function makes them, and every other sound, stop playing. The game thinks it is playing these sounds at the correct volume as the `DisplaySoundInfo` command shows the user selected volume for all of the sounds it displays. This indicates that the game is ignoring the volume of these sounds when playing them or they are otherwise disconnected from the list of sounds displayed by `DisplaySoundInfo`. Since these sounds are not only disconnected from the volume settings but also the Sound Manager display itself, it is likely that they are being played using a different interface than the rest of the sounds; one that does not set the Direct Sound buffer volume to be the same as the game's internal sound structure volume.

## VSync Settings Not Honored Consistently


