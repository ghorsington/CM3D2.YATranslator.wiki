> # **Note**
> You must **remove** TranslationPlus, UTP or any other translation loaders before installing YAT.  
> YAT is a replacement for these tools. 
>
> The plug-in **will not work** properly if any other translation loaders are present at the same time.

## Requirements

YAT depends on the following programs/tools:

* CM3D2 **1.49+**
* One of the supported patchers:
    * ReiPatcher 0.9.0.8+ ([**HongFire**](http://www.hongfire.com/forum/showthread.php/444566-ReiPatcher-General-Purpose-Net-Assembly-Patcher))
        * In addition you'll need UnityInjector 1.0.4.0+ ([**HongFire**](http://www.hongfire.com/forum/showthread.php/444567-UnityInjector-Plugin-Powered-Unity-Code-Injector))
    * Sybaris 15117+ ([**Seesawiki**](http://seesaawiki.jp/cm3d2-mod/d/%a5%d7%a5%e9%a5%b0%a5%a4%a5%f3/%a4%b7%a4%d0%a4%ea%a4%b9))
* Cecil.Inject 1.2.6+ ([**GitHub**](https://github.com/denikson/Mono.Cecil.Inject/releases))

For Sybaris version, the [Sybaris AIO](https://pastebin.com/va3qWhaQ) is recommended.

## Getting YAT

You can get YAT using one of the following options:

* Download the latest available build from [releases](https://github.com/denikson/CM3D2.YATranslator/releases)
* Build the plug-in from latest source (more information to come)

## Installation (ReiPatcher)

ReiPatcher build of YAT contains the following DLLs:

* `CM3D2.YATranslator.Hook.dll`
* `CM3D2.YATranslator.Patch.dll`
* `CM3D2.YATranslator.Plugin.dll`

To install, do the following:

1. Remove any of previous translation loaders (the patcher, hook and plug-in). You can leave the translations, as they will be used by YAT instead.
1. Put `CM3D2.YATranslator.Hook.dll` to `<CM3D2 root>\CM3D2x(86/64)_Data\Managed`
2. Put `CM3D2.YATranslator.Patch.dll` to folder that contains your ReiPatcher patches
3. Put `CM3D2.YATranslator.Plugin.dll` to your `UnityInjector` folder
4. Run ReiPatcher to patch assemblies. **NOTE:** Make sure `Assembly-CSharp.dll` and `UnityEngine.UI.dll` are unpatched. If needed, either restore them from back-ups or download the original ones.

Here `<CM3D2 root>` is the folder where `CM3D2.exe` is located. Make sure to select either x86 or x64 Data folder depending on the version of CM3D2 you use.

## Installation (Sybaris)

Sybaris build of YAT contains the following DLLs:

* `CM3D2.YATranslator.Hook.dll`
* `CM3D2.YATranslator.Sybaris.Patcher.dll`
* `CM3D2.YATranslator.Plugin.dll`

To install, do the following:

### Sybaris 2.0

1. Remove previous translation loader (the patcher, hook and plug-in). You can leave the translations, as they will be used by YAT instead.
1. Put `CM3D2.YATranslator.Hook.dll` to `<CM3D2 root>\Sybaris`
2. Put `CM3D2.YATranslator.Sybaris.Patcher.dll` to `<CM3D2 root>\Sybaris`
3. Put `CM3D2.YATranslator.Plugin.dll` to `<CM3D2 root>\Sybaris\UnityInjector`

### Sybaris 1.0

1. Remove previous translation loader (the patcher, hook and plug-in). You can leave the translations, as they will be used by YAT instead.
1. Put `CM3D2.YATranslator.Hook.dll` to to `<CM3D2 root>\Sybaris\Loader`
2. Put `CM3D2.YATranslator.Sybaris.Patcher.dll` to `<CM3D2 root>\Sybaris\Loader`
3. Put `CM3D2.YATranslator.Plugin.dll` to `Sybaris\Plugins\UnityInjector`

Here `<CM3D2 root>` is the folder where `CM3D2.exe` is located.

## What now?

After you have placed the assemblies accordingly, run the game.
If the plug-in launches successfully, the debug console should output messages starting with `YATranslator::`.
Next, consider [configuring](Configuration) the plug-in and [installing translations](Translations).