Here is the information about assets that YAT is able to translate.

## Strings

Strings are arrays of characters. That is, a string may be a number, a word, a sentence or an icon.

### How strings are translated (basic idea)

When the game launches, YAT will scan `UnityInjector\Config\Strings` folder and all its subfolders. It reads every text file and caches original-to-translation string pairs into memory as a dictionary. After that, it waits for CM3D2 to pass a string to translate. Therafter, when YAT encouters an in-game string, it looks up an appropriate translation from the cached dictionary and replaces the original text with the translation.

### Translation file structure

**File type:** Normal TXT file (extension: `.txt`)

**File name:** Does not matter. [Level restriction](#scene-levels) is after the name separated with a dot.

**File contents:** Lines of text. A line is

* **a comment** if it starts with `;`. The comments are ignored.
* **a translation** if it is of form `<Original>	<Translation>`. `<Original>` is the original text and `<Translation>` is the translation of the original text. The original and translation are separated by **one TAB**.
    * If `<Original>` starts with a dollar sign (`$`), it will be treated as a [RegEx translation](#regex-translations)
    * CM3D2's template strings (with `[HF]` and `[SF]`) are supported in the in-game dialogs. YAT handles them as normal strings.
    * **NOTE:** If `<Original>` or `<Translation>` contains any special characters (line breaks, tabs, etc; full list [below](#list-of-special-characters-that-must-be-escaped)), they must be escaped with the escape codes found [below](#list-of-special-characters-that-must-be-escaped).
    * YAT **will remove any line breaks and trailing spaces** found in `<Original>` before attempting to translate it.

Any other lines and incomplete translations (the ones without `<Translation>`) are automatically ignored.

#### List of special characters that must be escaped

| Escape code | Meaning |
| --- | --- |
| `\n` | Line break (aka. newline character) |
| `\t` | Tab |
| `\a` | Alarm (Hardware beep) |
| `\b` | Back-space (Return) |
| `\f` | Form-feed |
| `\r` | Carriage return |
| `\v` | "Vertical" tab |
| `\0` | NULL character |


### Scene levels

Since a normal translation may contain myriad separate original-translated string pairs, translating a single string would require **at worst** to go through every single pair to find the right translation. This scenario is very unlikely for most common translations, but with RegExes the iteration must be done **every single translation**. The performance issue can be mitigated by properly categorizing the translations.

Almost every scene in CM3D2 (main menu, events, etc.) is a part of a group of similar scenes. Each group is denoted by an integer. Such integer is called a *level*.
Just like the Unified Translation Plug-in, YAT allows to categorize translation files by levels. This is done by specifying the levels in the file name. Each level is separated by a hyphen (`-`). The level categorization itself is separated from the file name with a dot (`.`).

If you specify level categorization, YAT will load translations in a translation file **only** when CM3D2 will change its level to that specified in the file name. Use this to speed up YAT.
If the level is not specified, the translation will be loaded on **any level**. Use this to translate some common UI elements or when the level is not known.

When [dumping resources](Resource-dumping), YAT will also dump a level on which the string occurred. **Note** that the same string may still occur on some other level as well.

### RegEx translations

YAT supports using **Reg**ular **Ex**pressions to translate strings. To use RegEx, **start the translation line** with a dollar sign (`$`). After that, `<Original>` is used as the RegEx string and `<Translation>` is used as the replacement text. In `<Translation>`, you can use `$1`, `$2`, etc. to insert text from the original text captured in the RegEx's match groups.

**NOTE:** Due to the nature of RegExes, YAT has to iterate through **every loaded** RegEx for a level to find a valid match. Thus it is best not to use RegExes overwhelmingly and avoid RegExes in translation files without [level restriction](#scene-levels).

### Example file names

```
translation.txt           // Loaded for all levels
translation.15.txt        // Loaded for level 15
translation.1-2.txt       // Loaded for levels 1 and 2
translation.1-2-15.txt    // Loaded for levels 1, 2 and 15
translation               // INVALID NAME: No extension
translation1-2.txt        // ERROR: Will load for all levels instead of 1 and 2
```

### Example file structure

```
; This is a comment

今日は	Good day
; Special characters, like newline (\n) and tab (\t) must be escaped in order to work in-game
テスト	This\nis\na\ttest
```

## Voices

Voices are in-game sounds that are internally marked as someone's voice. 

### How voices are translated (basic idea)

While YAT does not allow to replace sound files, it allows to transcript and translate them by name. When YAT loads, all voice transcripts are loaded alongside [strings](#strings). Then, when CM3D2 tries to play a sound file, it passes control to YAT which in turn attempts to **translate sound file name as a string**. Thus voice files are translated **as strings** using file name. You can acquire the file names by setting correct [verbosity level](Configuration#verbosity), enabling [untranslated subtitles](Subtitles#showing-file-names) or [dumping them like strings](Resource-dumping#enabling-dumping).

### Voice file structure

Voice files are translated as **strings** using file's **filename**. Thus the file structure is the same as in [strings](#translation-file-structure).

## Assets

Assets are textures that are (usually) common UI elements used throughout CM3D2.

> **NOTE**: VPVR/KPVR UI elements are handled as [textures](#textures).

### How assets are translated

When the game launches, YAT will scan `UnityInjector\Config\Assets` folder and all its subfolders. It reads every asset file and caches the file names and their paths into memory as a dictionary. After that, it waits for CM3D2 to create an UI element to translate. Therafter, when YAT encouters an in-game asset, it uses its texture name to find a file path from the dictionary. If such path is found, YAT loads the asset into memory as a texture and replaces the game's texture with the custom one.

### Asset file structure

**File type:** PNG image (extension: `.png`)

**File name:** Same as the asset's in-game name. The easiest way to acquire the name is through [logging]() or [dumping](Resource-dumping).

**File contents:** Any valid encoding supported by PNG file format.

## Textures

Textures are the rest images YAT catches and is able to translate. Textures vary from buttons and UI elements in yotogi menus and VPVR UIs to clothing, face and skin textures.

### How textures are translated

When the game launches, YAT will scan `UnityInjector\Config\Textures` folder and all its subfolders. It reads every asset file and caches the file names and their paths into memory as a dictionary. After that, it waits for CM3D2 to load a texture using `ImportCM.LoadTexture`. YAT catches the call to the method and uses the texture name passed as a parameter to get the file path from the dictionary. The texture is loaded into memory and served as the result of the aforementioned method.

### Texture file structure

**File type:** PNG image (extension: `.png`)

**File name:** The same as passed to `ImportCM.LoadTexture` method. The easiest way to acquire the name is through [logging]() or [dumping](Resource-dumping).

**File contents:** Any valid encoding supported by PNG file format.

### Note about VPVR/KPVR UI

In CM3D2, UI elements for VPVR (and other VR-based DLC) are handled as textures, **not assets**. That is why the UI elements for such DLC must be placed into the `Textures` folder.