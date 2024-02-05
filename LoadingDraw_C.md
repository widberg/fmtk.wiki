The class `LoadingDraw_C` has some bitmap data embedded in the executable. Presumably, this is so the game has something to show before the first BigFile is loaded.

### Splash Image

The alpha channel is weird. This is the raw image data ripped before shader processing.

![loadingdraw0](https://github.com/widberg/fmtk/assets/6676723/daa9ae86-01e8-4ab9-b96a-749578413237)

Here's how it looks in game

![first](https://github.com/widberg/fmtk/assets/6676723/8c9f2623-a686-42ae-b8fd-d1dd2f0bab2a)

The circular throbber does not appear to be embedded.

### Tribal [Throbber](https://en.wikipedia.org/wiki/Throbber)

Once again the image looks weird.

![loadingdraw1](https://github.com/widberg/fmtk/assets/6676723/fdead0a6-b5dd-4341-b111-ff494c7d9ed6)

And in-game

![20240205144839_1](https://github.com/widberg/fmtk/assets/6676723/895026d5-3fac-41ac-83be-15adb44d3eb8)

And you can see the bug where the throbber is drawn over the cursor. The background image does not appear to be embedded.
