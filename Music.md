This page is about the music system, i.e., how the game chooses what music to play. For information about the audio file formats the game supports, see the [Asobo Audio Formats page](Asobo-Audio-Formats). All files mentioned on this page are located relative to the `MUSIC` directory and are attempted to be found with the `.AIF` extension before falling back to `.WAV`, as described on the Audio Formats page.

The music is relatively dynamic; the game will pick random cues to start and end at, depending on the "action" or to keep things fresh so you aren't entering freeride at the start of the song every time. I've heard [BWF MetaEdit](https://github.com/MediaArea/BWFMetaEdit) is a good way to view/edit cues in a WAV; also, ImHex has a `wav.hexpat` pattern built-in. `MENU.wav` and `TrackLoading.wav` have no `LIST/INFO` producer/comment string (or cues); `track1MixV1.wav` has "Made with Sony ACID Pro 6.0"; everything else has "Made with ACID Pro 7.0".

The menu and loading music is simple; it plays normally when in a menu (the game is starting) or loading (teleporting somewhere). No funny business.

The `AddMUSIC` commands in `GameTsc/Story/Levels.tsc` register music tracks to be played in missions. The arguments are the file stub, standard cue count, and action cue count. These counts must match the counts found in the WAV; they are duplicated in the TSC, so the game doesn't need to read and parse all the WAVs at startup, which would be slow. The game can also select `extremevar1`; some WAVs have additional extreme markers, but these are never selected. It looks like there is a bug that causes the game to always use the standard cue count even when picking a random action cue, so if there are more action cues than standard ones, the higher action cues will never be selected. The decision between standard, action, or extreme seems to be derived from mission progress percentage, distance from opponents, distance from road, and other state.

`FreeRide` has a cue count of `6` hardcoded in the executable; the `7` cue in the WAV is the end cue for the `6` section, not a new section. `freerideV7marker.wav` appears to be an unused earlier version of the final `FreeRide`; it's 6 seconds shorter and contains fewer cues. The cue names differ between the mission songs and `FreeRide`; you can see the format in the pseudo-code.

Since the freeride music starts at a random cue and then plays in order on loop from there, it would be hard to add your own music on shuffle without rewriting this part of the music system. So, sorry, no easy "drop your files into the music folder and edit a command"; I know a lot of people wish it were that easy.

## AI Decompiled Pseudo Code

```c
/*
 * FUEL.exe music pseudocode
 *
 * This is a behavior-oriented reconstruction of the two functions that make
 * up the relevant path:
 *
 *   0x004E6610  choose/load a music file
 *   0x004E6890  choose/format a cue range within that file
 *
 * It is intentionally not compilable source.  Unknown fields retain explicit
 * names instead of being assigned an unverified gameplay meaning.
 */

typedef unsigned char  u8;
typedef unsigned int   u32;
typedef int            s32;

/* 66 bytes; appended by AddMUSIC at 0x004E5CA0. */
typedef struct RegisteredMusic {
    char filename[64];            /* 0x00: filename without extension */
    u8   standardVariantCount;    /* 0x40: second AddMUSIC argument */
    u8   actionVariantCount;      /* 0x41: third AddMUSIC argument */
} RegisteredMusic;

typedef struct MusicManager {
    /* ... */
    s32 currentRegisteredMusicIndex;  /* +0x03C */
    /* ... */
    RegisteredMusic *registeredMusic; /* +0x174 */
    u32 registeredMusicPackedCount;   /* +0x170; logical count is >> 14 */
    u32 musicStateFlags;              /* +0x190; bit 0x4 = active */
    s32 activeMusicState;             /* +0x194 */
    s32 pendingMusicState;            /* +0x198 */
    u8  currentCueNumber;             /* +0x1A4; -1 stored as 0xFF */
    u8  previousCueNumber;            /* +0x1A5 */
    u8  hasCommittedMusicState;       /* +0x1A6 */
    /* ... */
    char musicControlString[];        /* +0x2A7; tests "#NO_MUSIC##" */
    /* ... */
    u8  supportsCueTransitions;       /* +0x3B0 */
    u8  useFreeRideNumericCues;       /* +0x3B1 */
} MusicManager;

/* Names describe observed behavior, not original symbols. */
extern void StopMusic(float fadeSeconds);                         /* SM +0x90 */
extern void LoadMusic(const char *name, int arg256,
                      float arg0, float arg1);                   /* SM +0x80 */
extern void SetCueRange(const u32 *startCue, const u32 *endCue,
                        int arg0, int mode);                      /* SM +0x84 */
extern int HasMusicTracksAllocatedOrActive(void);                 /* SM +0x94 */
extern int RandomIntInclusive(int maximum, int minimum);          /* 0x6462E0 */
extern float RandomUnitFloat(void);                               /* 0x6460F0 */
extern u32 HashCueName(u32 seed, const char *text);               /* 0x669160 */

/*
 * Its exact test at the call site is:
 * GetActiveMusicContextId() != 0 && GetActiveMusicContextId() != -1.
 */
extern int GetActiveMusicContextId(void);                         /* 0x62AC50 */

/*
 * 0x004E6BA0
 * Returns false only for the exact "#NO_MUSIC##" string.
 */
static int IsNotNoMusicSentinel(const char *text)
{
    return strcmp(text, "#NO_MUSIC##") != 0;
}

/*
 * 0x004E6610
 *
 * Resolving the ScriptManager handle and reading its fields is represented by
 * CanUseScriptedLevelMusic().  The binary implements it as:
 *
 *   resolvedHandleObject->field_0C <= 0
 *   && gScriptManager_Z->unknownByteOrField != 0
 *
 * The other object queried below has a loading flag at offset +0x5C.  A
 * nonzero value selects TrackLoading; zero selects FreeRide.
 */
void MusicManager_LoadNextTrack(MusicManager *music)
{
    char musicPath[256];
    char cueName[516];
    int index;
    u32 startCueHash;

    if (music->musicStateFlags & 0x4)
        return;

    if (!IsNotNoMusicSentinel(music->musicControlString)) {
        /* Legacy path at 0x004E663C. */
        strcpy(musicPath, "\\MUSIC\\MUSIC01.WAV");
        LoadMusic(musicPath, 256, 0.0f, 0.0f);
        music->supportsCueTransitions = 0;
        goto update_active_flag;
    }

    StopMusic(0.0f);
    music->useFreeRideNumericCues = 0;

    if (CanUseScriptedLevelMusic()) {
        /*
         * Preserve the two calls: they are separate calls in the executable.
         * 0x004E66B8 through 0x004E66C9.
         */
        if (GetActiveMusicContextId() != 0 &&
            GetActiveMusicContextId() != -1) {
            index = RandomIntInclusive(
                (music->registeredMusicPackedCount >> 14) - 1, 0);
            music->currentRegisteredMusicIndex = index;

            sprintf(musicPath, "\\MUSIC\\%s",
                    music->registeredMusic[index].filename);
            LoadMusic(musicPath, 256, 0.0f, 0.0f);
            music->supportsCueTransitions = 1;
            goto update_active_flag;
        }

        if (GetLevelLoadingState()->isLoading != 0) {
            strcpy(musicPath, "\\MUSIC\\TrackLoading");
            LoadMusic(musicPath, 256, 0.0f, 0.0f);
            music->supportsCueTransitions = 0;
            goto update_active_flag;
        }

        strcpy(musicPath, "\\MUSIC\\FreeRide");
        LoadMusic(musicPath, 256, 0.0f, 0.0f);

        /* 0x004E67B5 through 0x004E6810. */
        if (RandomIntInclusive(6, 1) != 1) {
            sprintf(cueName, "%d", RandomIntInclusive(6, 1));
            startCueHash = HashCueName(0, cueName);
            SetCueRange(&startCueHash, &dword_A67434, 0, 1);
        }

        music->supportsCueTransitions = 1;
        music->useFreeRideNumericCues = 1;
        goto update_active_flag;
    }

    /* 0x004E6822 through 0x004E6861. */
    strcpy(musicPath, "\\MUSIC\\MENU");
    LoadMusic(musicPath, 256, 0.0f, 0.0f);
    music->supportsCueTransitions = 0;

update_active_flag:
    if (HasMusicTracksAllocatedOrActive())
        music->musicStateFlags |= 0x4;
}

/*
 * 0x004E6890
 *
 * Called later by the manager update loop.  This is where the cue names are
 * formatted.  It calls MusicManager_LoadNextTrack() immediately before it
 * submits the hashed range to the sound manager.
 */
void MusicManager_QueueCueTransition(MusicManager *music,
                                     int transitionMode, int cueMode)
{
    char startCueName[512];
    char endCueName[512];
    int musicState;
    int variantNumber;
    u32 startCueHash;
    u32 endCueHash;

    musicState = music->hasCommittedMusicState
               ? music->activeMusicState
               : music->pendingMusicState;

    if (musicState == -1) {
        /* 0x004E6A47: the introduction uses fixed cue names. */
        strcpy(startCueName, "intro");
        strcpy(endCueName, "introend");
        goto submit_range;
    }

    if (music->useFreeRideNumericCues) {
        /* 0x004E68C9 through 0x004E6937. */
        if (music->currentCueNumber == 0xFF)
            music->currentCueNumber = RandomIntInclusive(6, 1);

        sprintf(startCueName, "%d", music->currentCueNumber);
        ++music->currentCueNumber;
        sprintf(endCueName, "%d", music->currentCueNumber);

        if (music->currentCueNumber == 7)
            music->currentCueNumber = 1;

        goto submit_range;
    }

    if (musicState != 2) {
        /*
         * 0x004E6941 through 0x004E69AF.
         *
         * Select 1..standardVariantCount, avoiding the previous current cue.
         * The actual code uses float arithmetic equivalent to the loop below.
         * Note: this function reads record byte +0x40 only.  It does not read
         * record byte +0x41 here.
         */
        do {
            variantNumber = 1 + (int)(RandomUnitFloat() *
                (music->registeredMusic[music->currentRegisteredMusicIndex]
                     .standardVariantCount - 0.00010002f));
        } while (variantNumber == music->currentCueNumber);

        music->previousCueNumber = music->currentCueNumber;
        music->currentCueNumber = (u8)variantNumber;
    }

    /* 0x004E69B5 through 0x004E6A11: cue-name formatting. */
    switch (musicState) {
    case 0:
        sprintf(startCueName, "standardvar%d", variantNumber);
        break;
    case 1:
        sprintf(startCueName, "actionvar%d", variantNumber);
        break;
    case 2:
        strcpy(startCueName, "extremevar1");
        break;
    }
    sprintf(endCueName, "%send", startCueName);

submit_range:
    MusicManager_LoadNextTrack(music); /* literal call at 0x004E6A14 */

    endCueHash = HashCueName(0, endCueName);
    startCueHash = HashCueName(0, startCueName);
    SetCueRange(&startCueHash, &endCueHash, cueMode, transitionMode);
}

/*
 * ========================================================================
 * Supporting code and call flow
 * ========================================================================
 */

/*
 * 0x004E5CA0 -- the relevant half of AddMUSIC registration.
 *
 * The function also stores filename in a separate string list at manager
 * offsets +0x16C/+0x16F.  The 66-byte array below is the copy later used by
 * MusicManager_LoadNextTrack() and MusicManager_QueueCueTransition().
 */
int MusicManager_AddRegisteredMusic(MusicManager *music,
                                    const char *filename,
                                    u8 secondArgument,
                                    u8 thirdArgument)
{
    int index = Append66ByteMusicRecord(music);  /* sub_4E6C60 */

    strcpy(music->registeredMusic[index].filename, filename);
    music->registeredMusic[index].standardVariantCount = secondArgument;
    music->registeredMusic[index].actionVariantCount = thirdArgument;
    return index;
}

/*
 * 0x0054E2E0 -- script callback AddMUSIC <name> <arg2> <arg3>.
 *
 * A missing/one-character numeric field uses 3.  Thus, the script line
 *
 *     AddMUSIC track1MixV1 3 7
 *
 * stores 3 at record +0x40 and 7 at record +0x41.
 */
void CallbackAddMUSIC_Pseudocode(const char *name,
                                 const char *argument2,
                                 const char *argument3)
{
    u8 secondArgument = 3;
    u8 thirdArgument = 3;

    if (strlen(argument2) > 1)
        secondArgument = (u8)atol(argument2);
    if (strlen(argument3) > 1)
        thirdArgument = (u8)atol(argument3);

    MusicManager_AddRegisteredMusic(gCurrentMusicManager, name,
                                    secondArgument, thirdArgument);
}

/*
 * 0x004E6230 -- per-update music-manager driver.
 *
 * This is a deliberately condensed control-flow map rather than a speculative
 * struct reconstruction.  It records every relevant call and its trigger.
 */
void MusicManager_Update_RelevantFlow(MusicManager *music, float deltaSeconds)
{
    /*
     * 0x004E6230: if active music and GlobalSoundManager vtable +0xB0 says
     * the sound system is unavailable/reset, clear bit 0x4 and stop music.
     */
    if ((music->musicStateFlags & 0x4) && SoundSystemReportsUnavailable()) {
        music->musicStateFlags &= ~0x4;
        StopAndResetMusicManager(music, 0.0f);  /* 0x004E61A0 */
        return;
    }

    if (SoundSystemReportsUnavailable())
        return;

    if (!(music->musicStateFlags & 0x8)) {
        if (music->musicStateFlags & 0x4)
            StopAndResetMusicManager(music, 0.0f);
        return;
    }

    /*
     * 0x004E62E0--0x004E6308: retry timer expires:
     *
     *      MusicManager_LoadNextTrack(music);       // 0x004E6610
     *
     * If the file still did not activate, the retry timer becomes 15 seconds.
     */
    if (!(music->musicStateFlags & 0x4) && RetryTimerExpired(music, deltaSeconds))
        MusicManager_LoadNextTrack(music);

    if (!music->supportsCueTransitions)
        return;

    /*
     * 0x004E6450--0x004E64D0: when its state/timers select a different music
     * intensity, the binary reloads/selects the track, then queues its first
     * cue transition:
     *
     *      MusicManager_LoadNextTrack(music);       // 0x004E6610
     *      MusicManager_QueueCueTransition(music, 1, previousStateWasValid);
     *
     * It then invokes QueueCueTransition(music, 0, 2) in batches while fewer
     * than four music tracks/voices are reported.  The exact batching and
     * break condition is reproduced below.
     */
    if (MusicStateChangedAndTimersAllowTransition(music, deltaSeconds)) {
        MusicManager_LoadNextTrack(music);
        MusicManager_QueueCueTransition(music, 1,
            music->activeMusicState != -1);

        /* This reproduces the batching/break condition in 0x004E64A0. */
        if (HasMusicTracksAllocatedOrActive()) {
            int queuedThisPass = 0;
            int voiceCount = SoundManagerMusicVoiceCount();

            if (voiceCount != 4) {
                do {
                    int missingVoices = 4 - voiceCount;
                    if (missingVoices > 0) {
                        queuedThisPass += missingVoices;
                        for (int i = 0; i < missingVoices; ++i)
                            MusicManager_QueueCueTransition(music, 0, 2);
                    }

                    if (queuedThisPass > 3)
                        break;

                    voiceCount = SoundManagerMusicVoiceCount();
                } while (voiceCount != 4);
            }
        }
    }

    /*
     * 0x004E64E0--0x004E651B: while fewer than four voices exist, retry one
     * background transition every 0.25 seconds.
     */
    if (CueRetryTimerExpired(music, deltaSeconds) &&
        SoundManagerMusicVoiceCount() < 4)
        MusicManager_QueueCueTransition(music, 0, 2);
}

/*
 * 0x004E5A80 installs these three state predicates into the music manager:
 *
 *   state 0  -> 0x004E7320  -> always true       -> standardvarN
 *   state 1  -> 0x004E7330  -> gameplay test     -> actionvarN
 *   state 2  -> 0x004E7530  -> stricter test     -> extremevar1
 *
 * The update loop examines the predicates from the highest eligible state
 * downward.  Therefore action and extreme cues are not merely asset names:
 * they are runtime-selected states.  Their predicates use player position,
 * mission/context, AI-opponent proximity, road-network proximity, and a few
 * MissionStatus values whose exact semantic names remain unverified.
 *
 * Important implementation anomaly:
 * 0x004E6890 picks the N in both standardvarN and actionvarN from
 * RegisteredMusic.standardVariantCount (+0x40).  It does not read
 * actionVariantCount (+0x41).  Thus actionvar labels above the standard count
 * are present in the shipped WAVs but are not selected by this code path.
 *
 * This is almost certainly a dormant bug or a removed feature: AddMUSIC
 * stores +0x41, and its values exactly match the actionvar labels in the WAVs,
 * but a scan of the executable found no read of entry[index * 66 + 0x41].
 */

/*
 * FreeRide numeric cues:
 *
 * current=1..6 is a selectable segment start.  The next label is formatted
 * as its end boundary; after formatting "7" as the end for segment 6, the
 * current start is reset to 1.  So FreeRide's numeric labels mean:
 *
 *   1--6  selectable segment starts
 *   7     end boundary for segment 6, never a selected start
 *
 * The separate zero-padded labels 01--10 occupy the initial 0--5 seconds of
 * freeride.wav and have no observed reference in the music-manager code.
 */

/*
 * State-1 action predicate -- 0x004E7330
 *
 * This is not a placeholder: it is the predicate actually assigned to the
 * action state.  Before context-specific tests it requires a player position
 * and a valid MissionStatus object.  It returns false when:
 *
 *   - the low byte of word_A6543F or byte_A65441 is set;
 *   - sub_46DD80()[10] is nonzero; or
 *   - MissionStatus field +0x48 is below 5 or equals 7.
 *
 * The high byte of word_A6543F is an immediate true override.  Otherwise it
 * classifies MissionStatus with 0x0062AC50 and tests that category with
 * progress/distance helpers.  Exact, verified category behavior:
 *
 *   category 0, 2, 3, 7:       true
 *   category 1, 6:              IsOffRoadOrFarFromRoad(position)
 *                               || RatioAtLeast(0.40)
 *                               || (GetField344(value) && value < 90)
 *   category 4, 9, 10, 11, 12:  (field_270 < 4 && RatioAtLeast(0.30))
 *                               || IsNearActiveRaceAI(position, 30)
 *                               || IsOffRoadOrFarFromRoad(position)
 *                               || RatioAtLeast(0.07)
 *   category 5:                 IsOffRoadOrFarFromRoad(position)
 *                               || (GetField344(value) && value < 30)
 *   category 8:                 (field_270 < 4 && RatioAtLeast(0.30))
 *                               || IsNearActiveRaceAI(position, 30)
 *                               || IsOffRoadOrFarFromRoad(position)
 *
 * RatioAtLeast(x), 0x004E6E80, is literally:
 *   MissionStatus.field_22C / sub_5C2150(MissionStatus + 0xBC) >= x
 * GetField344(), 0x004E6F30, returns MissionStatus.field_344.
 * The semantic names of those fields are not established.
 *
 * The position helpers are verified and are not finish-distance tests:
 *
 *   IsNearActiveRaceAI(position, radius), 0x004E7060, iterates the active
 *   RobotHolder entries of IAManipulator_G and returns true if the 3-D
 *   Euclidean distance to any entry whose state is below 4 is less than
 *   radius.  The action predicate passes radius 30; extreme passes 75.
 *
 *   IsOffRoadOrFarFromRoad(position), 0x004E6F80, submits player X/Z to the
 *   road/GPS graph through maphud_gps_related(..., 50, 0, 0).  It returns true
 *   if no nearby road is found (negative result) or if the returned road
 *   distance is greater than 100.  The helper's result is explicitly named
 *   "dist" by a diagnostic caller.  The unit/scaling of that returned value
 *   is not established here, so this must not be read as a finish distance.
 */

/*
 * State-2 extreme predicate -- 0x004E7530
 *
 * It is evaluated before state 1; therefore state 1/action is chosen only
 * when this predicate is false.  It has analogous availability checks, then
 * dispatches on the same 0x0062AC50 mission category.  Its conditions are
 * substantially stricter and use these verified thresholds:
 *
 *   category 1, 6:        Field22C < 500 || field_344 < 30
 *   category 2:           Field22C < 500
 *   category 3:           IsNearActiveRaceAI(position, 75) || field_344 < 30
 *   category 4,10,11,12:  RatioAtLeast(0.20) && Field22C < 1000,
 *                          followed by RatioAtLeast(0.07), field_270, and
 *                          IsNearMarkedRaceAI(position) tests
 *   category 5:           Field22C < 500 && RatioAtLeast(0.50)
 *                          && field_344 < 7
 *   category 7:           helper_4E6EF0() || helper_4E7240()
 *   category 8,9:         Field22C < 500 plus field_270, RatioAtLeast(0.07),
 *                          IsNearMarkedRaceAI(position), or helper_4E7240()
 *                          tests
 *
 * byte_A65441 is an immediate true override for extreme; word_A6543F or the
 * sub_46DD80()[10] condition suppress it.  Mission categories are computed
 * from MissionStatus fields +0x48, +0x27C, and +0x280 by 0x0062AC50; they are
 * not raw level IDs.
 *
 * IsNearMarkedRaceAI(position), 0x004E71A0, finds the IAManipulator_G AI
 * entry whose marker byte is 3 and returns true only when that entry's state
 * is below 4 and its 3-D distance from the player is less than 10 world
 * units.  The gameplay meaning of marker value 3 is not yet established.
 */

/*
 * 0x00831EE0 -- observed extension resolver used by the Windows sound code.
 *
 * This function first constructs DB:><argument>.AIF and attempts to parse it.
 * Only if that fails does it construct DB:><argument>.WAV and call the WAV
 * reader.  The exact virtual-call linkage between this function and every
 * GlobalSoundManager +0x80 caller is not asserted here; the extension order is
 * directly observed in this loader.
 */
int WinSound_LoadMusicInfo_AifThenWav(const char *argument, WaveInfo *outInfo)
{
    char databasePath[256];

    sprintf(databasePath, "DB:>%s.AIF", argument);
    if (TryResolveAndReadAif(databasePath, outInfo))
        return 0;

    sprintf(databasePath, "DB:>%s.WAV", argument);
    if (TryResolveAndReadWav(databasePath, outInfo))
        return 0;

    ConsolePrintError("LoadMusic GetInfos Error %s", argument);
    return -1;
}

/*
 * Sound-manager boundary: still unresolved
 *
 * All cue references reach the GlobalSoundManager virtual slot +0x84 from:
 *
 *   0x004E6810  initial FreeRide numeric cue
 *   0x004E6AA4  all intro/standard/action/extreme/numeric range requests
 *
 * Inputs are CRC/hash values, not cue-name strings.  The receiver must map
 * those hashes to labels parsed from the WAV's standard RIFF structures:
 *
 *   "cue "               marker sample positions
 *   "LIST" type "adtl"  associated annotations
 *   "labl"               cue-name strings used by FUEL
 *
 * This virtual method is the next place to reverse if exact jump, overlap,
 * fade, and end-marker semantics are needed.  It has not been named or
 * reconstructed here because its implementation was not yet traced.
 */

/*
 * Address/reference index
 *
 *  0x004E5CA0  AddMUSIC record append/store
 *  0x0054E2E0  AddMUSIC script callback/default arguments
 *  0x004E6230  periodic music manager update
 *  0x004E6610  select/load registered track, FreeRide, TrackLoading, MENU,
 *              or legacy MUSIC01
 *  0x004E6890  choose and format cue names; queue hashed cue range
 *  0x004E6BA0  exact "#NO_MUSIC##" sentinel comparison
 *  0x004E6F80  player road/GPS proximity predicate
 *  0x004E7060  player proximity to an active race-AI entry
 *  0x004E71A0  player proximity to the marker-3 race-AI entry
 *  0x004E7330  action-state predicate
 *  0x004E7530  extreme-state predicate
 *  0x0062AC50  context query that gates registered AddMUSIC selection
 *  0x00421F60  retrieves the player vehicle's X/Y/Z position
 *  0x00831EE0  observed .AIF then .WAV resolver
 *
 *  0x009B2884  "\\MUSIC\\"
 *  0x009B28B0  "%sTrackLoading"
 *  0x009B28C0  "%sFreeRide"
 *  0x009B28CC  "%sMENU"
 *  0x009B28EC  "standardvar%d"
 *  0x009B28FC  "actionvar%d"
 *  0x009B2908  "extremevar1"
 *  0x009B2914  "%send"
 *  0x009B2934  "intro"
 *  0x009B293C  "introend"
 */
```
