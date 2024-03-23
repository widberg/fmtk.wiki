In FUEL, the 46 achievements are handled by Games for Windows - Live (see [XLive](XLive)). Miscellaneous scripts I used while researching this are available in the [FUEL Achievements Gist](https://gist.github.com/widberg/aef2e1a068cad55cf2cb342e20dc9044). While researching this I found [GFWL Achievement Manager](http://www.dev-c.com/misc/gfwlam/) ([wemod forum post](https://community.wemod.com/t/games-for-windows-live-achievement-unlocker/1872)) which is cool and a similar approach could be used to dump achievement details XMLs from games in a more automated fashion. You can view achievement progress online using the Xbox website at the URL `printf("https://account.xbox.com/%s/GameInfoHub?titleid=%d&activetab=main:mainTab2", locale, dwTitleId)` where `locale` can be `en-us`, `fr-fr`, `de-de`, or another locale name, and `dwTitleId` is `1129121839` (while the title ID is normally formated as an unprefixed hexadecimal number, `434d082f`, this URL expects it formated in decimal) for FUEL; https://account.xbox.com/en-us/GameInfoHub?titleid=1129121839&activetab=main:mainTab2.

## Achievement List

Poorly stitched-together scroll of the achievement menu in GFWL (sorted in the order I achieved them, most recent at the top, ties broken by `dwId` higher IDs first):

![achievements](https://github.com/widberg/fmtk/assets/6676723/fc4ae5f9-1543-4a68-aa17-70041ef7665e)

View of an individual achievement:

![achievment](https://github.com/widberg/fmtk/assets/6676723/2b35321b-0f4c-4ac6-90f7-18d1211086cf)

Table of `XACHIEVEMENT_DETAILS` values (sorted by `dwId` ascending, the actual data is sorted roughly as in the screenshot above, it seems there are some differences when the `ftAchieved`s are equal. The enumerator data is likely sorted by the order achievements are written):

| dwId | pwszLabel | pwszDescription | pwszUnachieved | dwImageId | dwCred | dwFlags.XACHIEVEMENT_TYPE | dwFlags.XACHIEVEMENT_DETAILS_SHOWUNACHIEVED |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 10 | Completion obsession syndrome | Now, go breathe some fresh air! | Now, go breathe some fresh air! | 20 | 40 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 11 | Hello, world! | In free ride, go from Offshore Shack Camp to Tsunami Reef Camp without resorting to the chopper. | In free ride, go from Offshore Shack Camp to Tsunami Reef Camp without resorting to the chopper. | 4 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 12 | Born under a lucky star | Win your first Star in career mode. | Win your first Star in career mode. | 1 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 13 | Open your eyes | Find and contemplate a Vista Point. | Find and contemplate a Vista Point. | 21 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 14 | Here comes a new challenger! | Win a challenge. | Win a challenge. | 7 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 15 | DIY | Create a race using the race editor. | Create a race using the race editor. | 1 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 16 | All your camps are belong to us | Unlock all 19 camps for great justice! | Unlock all 19 camps for great justice! | 5 | 30 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 17 | Humble beginnings | Win all three Stars on ‘Riders on the Storm’. | Win all three Stars on ‘Riders on the Storm’. | 1 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 18 | Path to glory | Win all three Stars on ‘Twisted Minds’. | Win all three Stars on ‘Twisted Minds’. | 1 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 19 | Under the limelight | Win all three Stars on ‘All’s Well That Ends Well’. | Win all three Stars on ‘All’s Well That Ends Well’. | 1 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 20 | One of each, please! | Own at least one vehicle of each type. | Own at least one vehicle of each type. | 14 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 21 | Hobbyist collector | Own 10 vehicles. | Own 10 vehicles. | 14 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 22 | Regular collector | Own 40 vehicles. | Own 40 vehicles. | 14 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 23 | Obsessional collector | Own all 74 vehicles. | Own all 74 vehicles. | 15 | 30 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 24 | Hobbyist sightseer | Find and contemplate 10 Vista Points. | Find and contemplate 10 Vista Points. | 21 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 25 | Regular sightseer | Find and contemplate 50 Vista Points. | Find and contemplate 50 Vista Points. | 21 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 26 | Obsessional sightseer | Find and contemplate all 95 Vista Points. | Find and contemplate all 95 Vista Points. | 22 | 30 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 27 | Hobbyist stargazer | Win 40 Stars in career mode. | Win 40 Stars in career mode. | 1 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 28 | Regular stargazer | Win 120 Stars in career mode. | Win 120 Stars in career mode. | 2 | 30 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 29 | Obsessional stargazer | Win all 216 Stars in career mode. | Win all 216 Stars in career mode. | 3 | 90 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 30 | Hobbyist challenger | Win 30 challenges. | Win 30 challenges. | 7 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 31 | Regular challenger | Win 100 challenges. | Win 100 challenges. | 8 | 30 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 32 | Obsessional challenger | Win all 190 challenges. | Win all 190 challenges. | 9 | 90 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 33 | Hobbyist painter | Collect 50 vehicle liveries. | Collect 50 vehicle liveries. | 11 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 34 | Regular painter | Collect 100 vehicle liveries. | Collect 100 vehicle liveries. | 11 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 35 | Obsessional painter | Collect 148 vehicle liveries. | Collect 148 vehicle liveries. | 12 | 30 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 36 | Gear lover | Own 24 pieces of gear for the driver in career mode. | Own 24 pieces of gear for the driver in career mode. | 17 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 37 | Gear buff | Own 48 pieces of gear for the driver in career mode. | Own 48 pieces of gear for the driver in career mode. | 17 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 38 | Gear freak | Own 72 pieces of gear for the driver in career mode. | Own 72 pieces of gear for the driver in career mode. | 18 | 30 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 39 | Oil strike | Collect your first oil drum. | Collect your first oil drum. | 10 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 40 | Oil rig | Collect 100 oil drums on the field. | Collect 100 oil drums on the field. | 10 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 41 | Black gold tycoon | Collect 500 oil drums on the field | Collect 500 oil drums on the field | 10 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 42 | A stroll in the park | Drive a cumulative total of 62 mi (100 km) in free ride mode | Drive a cumulative total of 62 mi (100 km) in free ride mode | 14 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 43 | Safari adept | Drive a cumulative total of 310 mi (500 km) in free ride mode | Drive a cumulative total of 310 mi (500 km) in free ride mode | 14 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 44 | Globetrotter | Drive a cumulative total of 620 mi (1000 km) in free ride mode | Drive a cumulative total of 620 mi (1000 km) in free ride mode | 15 | 30 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 45 | Rocket science | Travel 80 meters in a single jump. | Travel 80 meters in a single jump. | 14 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 46 | Salt over snow | In free ride, go from White Flats Camp to Pinwheels Ridge Camp without resorting to the chopper. |  | 4 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 0 |
| 47 | 'Tis but a scratch! | Finish a career race ranked 1st without wrecking your ride. | Finish a career race ranked 1st without wrecking your ride. | 2 | 30 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 48 | Blind man's buff | Finish a career race ranked 1st without GPS. | Finish a career race ranked 1st without GPS. | 1 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 49 | Newton was right, after all! | Fall 150 meters. |  | 14 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 0 |
| 50 | Sand to stone | In free ride, go from Tsunami Reef Camp to Redrock Bluffs Camp without resorting to the chopper. |  | 14 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 0 |
| 51 | Squadala, we're off! | Use heliports one hundred times. Faster than a magic carpet, huh? |  | 4 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 0 |
| 52 | Natural selection | Finish 30 online Career races ranked 1st. | Finish 30 online Career races ranked 1st. | 1 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 53 | Underground brotherhood | Play and win 30 online custom races you haven't created. | Play and win 30 online custom races you haven't created. | 1 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 54 | A prophet in his own country | Finish ranked 1st on 10 online custom races you HAVE created. | Finish ranked 1st on 10 online custom races you HAVE created. | 1 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |
| 55 | Wriggling about | Perform 200 tricks (bikes and quads). | Perform 200 tricks (bikes and quads). | 14 | 15 | XACHIEVEMENT_TYPE_COMPLETION | 1 |

## Achievement Icons

The achievement icons can be downloaded via the `printf("https://image-ssl.xboxlive.com/global/t.%x/ach/0/%x", dwTitleID, dwImageId)` style URLs, where `dwTitleID` is `434d082f` for FUEL and `dwImageId` is any of the values below in hex. There don't appear to be any icons for the "missing" `dwImageId`s on the server, for example https://image-ssl.xboxlive.com/global/t.434d082f/ach/0/6 results in a 404, at least for FUEL, I cannot speak for other games. There also does not appear to be any authentication requirement to request the icons, so it would be easy to mass scrape these if you know title ids and assume a range of `dwImageId` values to try. Icon used for each `dwImageId`:

| dwImageId | Icon |
| --- | --- |
| 1 | ![1](https://github.com/widberg/fmtk/assets/6676723/feebd5de-9571-4736-99ef-6645cecc19a3) |
| 2 | ![2](https://github.com/widberg/fmtk/assets/6676723/4bbd7212-914f-40b7-b1bb-5dd2b3a7d281) |
| 3 | ![3](https://github.com/widberg/fmtk/assets/6676723/a34c8ae0-9f02-40eb-af8f-03eca96435fd) |
| 4 | ![4](https://github.com/widberg/fmtk/assets/6676723/51550be1-2ed8-419e-a7ec-67e70473e04c) |
| 5 | ![5](https://github.com/widberg/fmtk/assets/6676723/c77ff4ce-0b18-43a5-bab5-9cb149f1e623) |
| 7 | ![7](https://github.com/widberg/fmtk/assets/6676723/fbfc18d5-1d6c-493a-8c71-642021e24e4d) |
| 8 | ![8](https://github.com/widberg/fmtk/assets/6676723/98607428-c9d0-496f-82f8-75e791e1d581) |
| 9 | ![9](https://github.com/widberg/fmtk/assets/6676723/66a2ec75-0eda-4457-a027-4ebf79f0c214) |
| 10 | ![a](https://github.com/widberg/fmtk/assets/6676723/4f1e3927-9c12-4f52-bd8c-2f5a9f382872) |
| 11 | ![b](https://github.com/widberg/fmtk/assets/6676723/bb926586-b96a-4c3b-99ee-520741ff747a) |
| 12 | ![c](https://github.com/widberg/fmtk/assets/6676723/89624f66-565c-4877-a52f-e6ad5c1fe824) |
| 14 | ![e](https://github.com/widberg/fmtk/assets/6676723/61879cdb-b76c-4a04-8304-e51bba6a616a) |
| 15 | ![f](https://github.com/widberg/fmtk/assets/6676723/73c5f89c-0f2b-45b0-a4c2-cb26a12c5a3f) |
| 17 | ![11](https://github.com/widberg/fmtk/assets/6676723/2f6c9f11-8804-44bb-a37a-a75c7cd2c1e6) |
| 18 | ![12](https://github.com/widberg/fmtk/assets/6676723/d0c0cefb-cfd2-42d8-b33e-5df14b04bf79) |
| 20 | ![14](https://github.com/widberg/fmtk/assets/6676723/e13ffa9a-fdf5-4e2d-9eaa-43e890720714) |
| 21 | ![15](https://github.com/widberg/fmtk/assets/6676723/eeea1967-4cf7-4a50-8ff2-616661b40f1a) |
| 22 | ![16](https://github.com/widberg/fmtk/assets/6676723/a03fee94-f77f-4964-9b32-6857f80b3d0a) |
