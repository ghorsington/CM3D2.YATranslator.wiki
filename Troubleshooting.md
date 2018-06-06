If you have any problems, refer first to this page.

## Common troubleshooting

Before [reporting](Contributing#issues) an issue, make sure you have **at least** tried to do the following:

1. You have **the latest YAT** that works with your version of CM3D2.
1. You have TranslationPlus and UTP **removed**.
2. You have **the latest** [requirements](Installation#requirements) installed.
3. You **installed everything correctly**. Make sure you put the files as specified in the README or the [installation guide](Installation).
4. Check if your issue is [already known](#common-issues-and-solutions).
5. **Disable** YAT from your game by removing the plug-in's DLL files. Does the error still persist? If yes, YAT is not the culprit.

If the issue is still unresolved, you may [report it](Contributing#issues).

## Common issues and solutions

> **NOTE**:  
> Not all solutions are listed here. If your problem is not in the list, check the list of [reported issues on GitHub](https://github.com/denikson/CM3D2.YATranslator/issues?utf8=%E2%9C%93&q=is%3Aissue)

#### Skill icons are overlapping during Night Service; new game crashes before first maid edit

You **must** remove TranslationPlus or UTP (whichever you have) before installing YAT. Go to your CM3D2 folder and remove any files starting with either `CM3D2.Translation` or `CM3D2.TranslationPlus`.

#### `NullReferenceException`

**Problem:** Debug console shows `NullReferenceException: Object reference not set to an instance of an object` **repeatedly**. 

**Solution:** For instance, as reported in [#1](../issues/1): Make sure YAT was **patched** successfully. If you are running Sybaris, you can try [custom Sybaris.Loader.dll](https://github.com/denikson/CM3D2.YATranslator/files/1203210/Sybaris.Loader_Custom.zip). It will create `Sybaris_patch.log` that is a patch log. You may use it to see if YAT or some other patcher is failing.

#### Pose Editor does not work in Photo/Studio Mode; buttons stop working in other UI

Refer to issue [#20](https://github.com/denikson/CM3D2.YATranslator/issues/20)