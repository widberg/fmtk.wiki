The TransText file for the chosen language is selected by formatting the string `trtext/tt%02d.%s` with the chosen language ID and platform name. For example `trtext/tt01.pc` is the TransText file for English on PC. A TransText file is just a TotemScript file with TransText commands in it.

## IDs

The list of language name strings corresponding to each TransText file ID number is below. Where `PATCH_STR_LANG_JAPANESE_Z` is ID 0 and the ID increments by one for each line. This list is current as of FUEL, future games add new languages.

```plaintext
PATCH_STR_LANG_JAPANESE_Z   // 00
PATCH_STR_LANG_ENGLISH_Z    // 01
PATCH_STR_LANG_FRENCH_Z     // 02
PATCH_STR_LANG_SPANISH_Z    // 03
PATCH_STR_LANG_GERMAN_Z     // 04
PATCH_STR_LANG_ITALIAN_Z    // 05
PATCH_STR_LANG_DUTCH_Z      // 06
PATCH_STR_LANG_NORWEGIAN_Z  // 07
PATCH_STR_LANG_POLISH_Z     // 08
PATCH_STR_LANG_KOREAN_Z     // 09
PATCH_STR_LANG_ENGLISH_UK_Z // 10
PATCH_STR_LANG_CZECH_Z      // 11
PATCH_STR_LANG_DANISH_Z     // 12
PATCH_STR_LANG_SWEDISH_Z    // 13
PATCH_STR_LANG_BRAZIL_Z     // 14 Brazilian Portuguese
PATCH_STR_LANG_GREEK_Z      // 15
PATCH_STR_LANG_FINLANDAIS_Z // 16 Finnish
PATCH_STR_LANG_RUSSIAN_Z    // 17
PATCH_STR_LANG_PORTUGESE_Z  // 18
PATCH_STR_LANG_FRENCH_US_Z  // 19
PATCH_STR_LANG_SPANISH_US_Z // 20
PATCH_STR_LANG_TCHINESE_Z   // 21 Traditional Chinese
PATCH_STR_LANG_SCHINESE_Z   // 22 Simplified Chinese
```

## Randomizer

The [Asobo file randomizer](https://pizzart.github.io/experiments/editor/editor.html) by [PizzArt](https://pizzart.github.io/index.html) can be used to shuffle and colorize the TransText.
