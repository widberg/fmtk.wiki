See the [Tron: Evolution Mod Documentation on XLive](https://tem.nekz.me/reversed/xlive.html) and the [PCGamingWiki Games for Windows - LIVE entry](https://www.pcgamingwiki.com/wiki/Games_for_Windows_-_LIVE) for more information.

The game can also handle updates using GFWL via [FuelUpdate.exe](https://github.com/widberg/fmtk/wiki/FuelUpdate.exe).

## XLiveLess

Originally a [DLL replacement for GTA IV](https://gtaforums.com/topic/388658-relgtaiv-xliveless/), XLiveLess has grown to become a staple in the Games For Windows Live space. Most GFWL games have a modification of this to patch out the GFWL requirement due to the service being awful and [FUEL is no exception](https://steamcommunity.com/sharedfiles/filedetails/?id=268031297) ([PCGamingWiki Fuel GFWL Fix (XliveLess)](https://community.pcgamingwiki.com/files/file/2392-fuel-gfwl-fix-xliveless/)). Both the original XLiveLess and the one for FUEL do the bare minimum to stub out the xlive.dll exports meaning that online functionality will not work. There are projects which aim to maintain online functionality in addition to the usual XLiveLess features.

### [XLLN - xlivelessness - A complete Games For Windows Live rewrite](https://gitlab.com/GlitchyScripts/xlivelessness)
* [XLLN Wiki](https://gitlab.com/GlitchyScripts/xlivelessness/-/wikis/home)
* [XLLN FAQ](https://gitlab.com/GlitchyScripts/xlivelessness/-/wikis/FAQ-for-Users)
* [XLive Exports (Ordinal <-> Symbol Name)](https://gitlab.com/GlitchyScripts/xlivelessness/-/blob/master/xlivelessness/xlive_exports.def)
* [Previously on GitHub - Archived](https://github.com/GlitchyScripts/xlivelessness)

The following patch is required to make it to the main menu since the game looks up the achievements but xlivelessness returns uninitalized data by default.

```diff
diff --git a/xlivelessness/xlive/xlive.cpp b/xlivelessness/xlive/xlive.cpp
index 3ff1dd4..93b4543 100644
--- a/xlivelessness/xlive/xlive.cpp
+++ b/xlivelessness/xlive/xlive.cpp
@@ -932,6 +932,14 @@ DWORD WINAPI XEnumerate(HANDLE hEnum, void *pvBuffer, DWORD cbBuffer, DWORD *pcI
 		EnterCriticalSection(&xlive_critsec_xuser_achievement_enumerators);
 		if (xlive_xuser_achievement_enumerators.count(hEnum)) {
 			foundEnumerator = true;
+			auto xachievementDetailsVector = xlive_xuser_achievement_enumerators[hEnum];
+			uint32_t maxResults = cbBuffer / sizeof(XACHIEVEMENT_DETAILS);
+			uint32_t numberOfResults = 0;
+
+			while (numberOfResults < maxResults) {
+				XACHIEVEMENT_DETAILS* achievementDetails = &((XACHIEVEMENT_DETAILS*)pvBuffer)[numberOfResults++];
+				memset(achievementDetails, 0, sizeof(XACHIEVEMENT_DETAILS));
+			}
 
 			LeaveCriticalSection(&xlive_critsec_xuser_achievement_enumerators);
 
```

Furthermore, if you try to enter an online match the game will try to use voice chat and crash since xlivelessness does not support this. This can be circumvented by noping out the function starting at `00875040` in the US version, or `0085ADF0` in the RU version.

### [Age of Empires Online xlive bypass with online multiplayer](https://github.com/ellepereira/aoeo)
