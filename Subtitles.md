YAT allows to add subtitles to [voice](Translatable-resources#voices) files. This can be used to translate VPVR events.

## Where are subtitles located

Subtitles are located in `UnityInjector\Config\Strings` alongside normal [string](Translatable-resources#strings) translations. Subtitles are put alongside normal text translations. However, translations for subtitles are matched by **voice file name**. Thus, if there is a voice sound file named `S2_25565.ogg` (Innocent maid laughing), the subtitle line looks as follows:

```
; Some normal translations above...

; Next, subtitle for file S2_25565.ogg
S2_25565	[SENSIBLE CHUCKLE]
```