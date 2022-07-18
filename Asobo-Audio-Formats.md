In addition to the [Sound_Z DPC Objects](https://github.com/widberg/fmtk/wiki/Sound_Z), there are a number of other audio formats supported by FUEL and other Asobo games. The first and least interesting is the `.wav` Waveform Audio File Format. This format can be read by any standard audio playback tool. The second and considerably more interesting format is the `.aif` Asobo Interchange Format (presumably this is the meaning). Finally and most interestingly, there is the `.sdx` Sound Archive (also a guess). Instructions on how to open the latter two formats are supplied below.

An important note is that when a game tries to load an `.aif` file and the file does not exist, it will fall back to the `.wav` file with the same name. If neither file exists the sound is not found. This makes audio modding easy since to replace a sound file one does not need to reverse engineer the `.aif` format. They must only remove/rename the `.aif` file and replace it with a `.wav` file with the same name and the game will load that file instead. Since WAVE is a well-known format this is a trivial task.

## How to play `.aif` and `.sdk` files

### Step 1: Install foobar2000

Find the "Latest stable version" of [foobar2000](https://www.foobar2000.org/) for Windows under the [downloads page on their website](https://www.foobar2000.org/download). Download and run the installer.

### Step 2: Install the vgmstream component to foobar2000

Find the "foobar2000 component" of [vgmstream](https://vgmstream.org/) under Windows on the [downloads page on their website](https://vgmstream.org/downloads/). 