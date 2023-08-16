See the [Tron: Evolution Mod Documentation on XLive](https://tem.nekz.me/reversed/xlive.html) and the [PCGamingWiki Games for Windows - LIVE entry](https://www.pcgamingwiki.com/wiki/Games_for_Windows_-_LIVE) for more information.

The game can also handle updates using GFWL via [FuelUpdate.exe](FuelUpdate.exe).

[XLive Exports (Ordinal <-> Symbol Name)](https://gitlab.com/GlitchyScripts/xlivelessness/-/blob/master/xlivelessness/xlive_exports.def)

## FUEL.exe.cfg

This is a configuration file used by GFWL to retrieve information about the game.

US

```xml
<Liveconfig>
    <titleid>434D082F</titleid> 
    <titleversion>10000084</titleversion> 
    <lankey>FEEFF00D01020304506071728a8da99d</lankey> 
    <enableCrossPlatformSystemLink>false</enableCrossPlatformSystemLink> 
  <OriginalXliveTarget>2.0.0673.0</OriginalXliveTarget>
</Liveconfig> 

```

RU

```xml
<Liveconfig>
    <titleid>434D082F</titleid> 
    <titleversion>10000085</titleversion> 
    <lankey>FEEFF00D01020304506071728a8da99d</lankey> 
    <enableCrossPlatformSystemLink>false</enableCrossPlatformSystemLink> 
  <OriginalXliveTarget>2.0.0687.0</OriginalXliveTarget>
</Liveconfig> 

```

There are two differences between the regions (1) `titleversion` is `10000084` in US and `10000085` in RU and (2) `OriginalXliveTarget` is `2.0.0673.0` in US and `2.0.0687.0` in RU. It makes sense that these are higher in RU than US since the Russian release was later.

## Exports

FUEL uses the following exported functions from `xlive.dll`. The "XLiveLessNess Status" column represents the completeness of the [XLiveLessNess](#xlivelessness) implementation of the function. ✔️ means that an honest attempt was made to implement the function, not necessarily that the function works as intended. ❌ means that the function is a `TODO` item, either entirely or in specific cases.

| Ordinal | Identifier | XLiveLessNess Status |
| --- | --- | --- |
| 3 | XSocketCreate | ✔️ |
| 4 | XSocketClose | ✔️ |
| 5 | XSocketShutdown | ✔️ |
| 6 | XSocketIOCTLSocket | ✔️ |
| 7 | XSocketSetSockOpt | ✔️ |
| 11 | XSocketBind | ✔️ |
| 12 | XSocketConnect | ✔️ |
| 13 | XSocketListen | ✔️ |
| 18 | XSocketRecv | ✔️ |
| 20 | XSocketRecvFrom | ✔️ |
| 22 | XSocketSend | ✔️ |
| 24 | XSocketSendTo | ✔️ |
| 26 | XSocketInet_Addr | ✔️ |
| 37 | XSocketHTONL | ✔️ |
| 38 | XSocketNTOHS | ✔️ |
| 39 | XSocketNTOHL | ✔️ |
| 40 | XSocketHTONS | ✔️ |
| 51 | XNetStartup | ✔️ |
| 52 | XNetCleanup | ✔️ |
| 55 | XNetRegisterKey | ✔️ |
| 56 | XNetUnregisterKey | ✔️ |
| 57 | XNetXnAddrToInAddr | ✔️ |
| 62 | XNetInAddrToString | ✔️ |
| 63 | XNetUnregisterInAddr | ❌ (`UnregisterSecureAddr`) |
| 65 | XNetConnect | ❌ |
| 66 | XNetGetConnectStatus | ❌ |
| 651 | XNotifyGetNext | ✔️ |
| 652 | XNotifyPositionUI | ✔️ |
| 1082 | XGetOverlappedExtendedError | ✔️ |
| 1083 | XGetOverlappedResult | ✔️ |
| 5002 | XLiveRender | ✔️ |
| 5003 | XLiveUninitialize | ✔️ |
| 5008 | XHVCreateEngine | ✔️ |
| 5022 | XLiveGetUpdateInformation | ✔️ |
| 5024 | XLiveUpdateSystem | ❌ (this is not very important) |
| 5030 | XLivePreTranslateMessage | ✔️ |
| 5031 | XLiveSetDebugLevel | ✔️ |
| 5034 | XLiveProtectData | ✔️ |
| 5035 | XLiveUnprotectData | ✔️ |
| 5036 | XLiveCreateProtectedDataContext | ✔️ |
| 5038 | XLiveCloseProtectedDataContext | ✔️ |
| 5215 | XShowGuideUI | ✔️ |
| 5251 | XCloseHandle | ✔️ |
| 5252 | XShowGamerCardUI | ✔️ |
| 5254 | XCancelOverlapped | ❌ |
| 5256 | XEnumerate | ✔️ |
| 5260 | XShowSigninUI | ✔️ |
| 5261 | XUserGetXUID | ✔️ |
| 5262 | XUserGetSigninState | ✔️ |
| 5263 | XUserGetName | ✔️ |
| 5264 | XUserAreUsersFriends | ✔️ |
| 5265 | XUserCheckPrivilege | ✔️ |
| 5270 | XNotifyCreateListener | ✔️ |
| 5276 | XUserSetProperty | ❌ |
| 5278 | XUserWriteAchievements | ❌ (this is not very important) |
| 5280 | XUserCreateAchievementEnumerator | ❌ (this is not very important) |
| 5284 | XUserCreateStatsEnumeratorByRank | ✔️ |
| 5286 | XUserCreateStatsEnumeratorByXuid | ✔️ |
| 5291 | XUserResetStatsViewAllUsers | ❌ |
| 5292 | XUserSetContextEx | ❌ (`dwContextId (0x00008001)` not handled) |
| 5293 | XUserSetPropertyEx | ❌ |
| 5297 | XLiveInitializeEx | ✔️ (`pPii->wLivePortOverride` not handled but we do not need it) |
| 5300 | XSessionCreate | ✔️ |
| 5310 | XOnlineStartup | ✔️ |
| 5311 | XOnlineCleanup | ✔️ |
| 5312 | XFriendsCreateEnumerator | ✔️ |
| 5314 | XUserMuteListQuery | ✔️ |
| 5315 | XInviteGetAcceptedInfo | ✔️ |
| 5316 | XInviteSend | ❌ |
| 5317 | XSessionWriteStats | ❌ |
| 5318 | XSessionStart | ✔️ |
| 5321 | XSessionSearch | ✔️ (search criteria not handled but we do not need it) |
| 5326 | XSessionJoinRemote | ✔️ (always says "Not enough slots" but this is likely due to a problem somewhere else) |
| 5327 | XSessionJoinLocal | ✔️ (always says "Not enough slots" but this is likely due to a problem somewhere else) |
| 5329 | XSessionFlushStats | ❌ |
| 5330 | XSessionDelete | ❌ |
| 5331 | XUserReadProfileSettings | ✔️ |
| 5332 | XSessionEnd | ❌ |
| 5336 | XSessionLeaveRemote | ❌ |

## [XLiveLess](https://gtaforums.com/topic/388658-relgtaiv-xliveless/)

Originally a [DLL replacement for GTA IV](https://gtaforums.com/topic/388658-relgtaiv-xliveless/), XLiveLess has grown to become a staple in the Games For Windows Live space. Most GFWL games have a modification of this to patch out the GFWL requirement due to the service being awful, and [FUEL is no exception](https://steamcommunity.com/sharedfiles/filedetails/?id=268031297) ([PCGamingWiki Fuel GFWL Fix (XliveLess)](https://community.pcgamingwiki.com/files/file/2392-fuel-gfwl-fix-xliveless/)). Both the original XLiveLess and the one for FUEL do the bare minimum to stub out the xlive.dll exports meaning that basically none of the original GFWL functionality will work. However, there are projects which aim to maintain online functionality in addition to the expected XLiveLess features.

## [XLiveLessNess](https://gitlab.com/GlitchyScripts/xlivelessness)

> It is a replacement for Games For Windows / Games For Windows Live (GFWL). That is (for clarity), you cannot use XLiveLessNess and GFWL at the same time. Xliveless is a different project and is not the same thing as XLiveLessNess. Xliveless does not restore any online functionality and has limited support for attempting to replicate GFWL functionality which leads to issues or crashes in the games themselves. XLLN tries to replicate GFWL functionality such that the game itself does not know it is not actually running on the real GFWL. - [What is XLiveLessNess / XLLN?](https://gitlab.com/GlitchyScripts/xlivelessness/-/wikis/FAQ-for-Users#what-is-xlivelessness-xlln)

* [Wiki](https://gitlab.com/GlitchyScripts/xlivelessness/-/wikis/home)
* [FAQ](https://gitlab.com/GlitchyScripts/xlivelessness/-/wikis/FAQ-for-Users)
* [Discord](https://discord.gg/9fhY3ucmAf)
* [Previously on GitHub - Archived](https://github.com/GlitchyScripts/xlivelessness)

It is not yet possible to play FUEL multiplayer with another person using XLiveLessNess. While you will connect to the hub and the game will display as online, it is not possible to connect to another player in freeride or career races. Even if both players appear as connected to the hub, a session created by one player will never be found by the other. The closed XLiveLessNess issue [Add direct IP joining / invitations](https://gitlab.com/GlitchyScripts/xlivelessness/-/issues/9) improved things here, but FUEL multiplayer still does not work. The continuing issues with multiplayer are likely due to the large number of [networking-related TODOs](#exports). See also: [Networking](Networking)

The following patch to XLiveLessNess is required to make it to the main menu since the game looks up the achievements but XLiveLessNess returns uninitialized data by default. There is no plan to [support achievements in XLiveLessNess](https://gitlab.com/GlitchyScripts/xlivelessness/-/wikis/FAQ-for-Users#can-i-add-friends-can-i-send-private-messages-to-other-users-can-i-earn-achievements).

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

Furthermore, if you try to enter an online match the game will try to use voice chat and crash since XLiveLessNess does not support this. The open XLiveLessNess issue [Add Voice Chat support](https://gitlab.com/GlitchyScripts/xlivelessness/-/issues/8) is tracking voice chat support. In the meantime, this can be circumvented by noping out the function starting at `00875040` in the US version, or `0085ADF0` in the RU version.

Attempting to access the leaderboards will also crash the game but that is not necessary for multiplayer. When returning to freeride in single player the game will crash without the patches due to accessing the leaderboards.

An x32dbg patch file for the US version of FUEL for the voice chat and leaderboards follows; this should be an [XLLN-Modules module](https://gitlab.com/GlitchyScripts/xlln-modules) but the game doesn't work well enough with XLiveLessNess to justify that just yet.

```plaintext
>FUEL.exe
0072F020:51->C2
0072F021:53->04
0072F022:55->00
0084B620:B8->C3
00875040:55->C3
```

XLiveLessNess is the most complete project in the "replace xlive.dll" market and will be the first thing I reach for when I decide to get FUEL working without GFWL, whenever that may be.

## [Age of Empires Online xlive bypass with online multiplayer](https://github.com/ellepereira/aoeo)

Far more incomplete than XLiveLessNess and specific to Age of Empires Online.
