YAT is configured using INI configuration file provided by UnityInjector.

## Configuration file location

The configuration file is located in `UnityInjector\Config\YATranslator.ini`. If the file does not exist, run the game once. This will create a default configuration file.

Most options allow to specify one value or combine multiple values using `|`. For instance, `Strings | Assets` specifies both `Strings` and `Assets` values.

## Available configuration options

### `Load`
**(Default: `All`)**

Specifies, which assets are loaded. Combine multiple values with `|`.

Possible values:

Value | Description
--- | ---
`Assets` | Loads [assets](Translation-types#assets) from `UnityInjector\Config\Assets`.
`Strings` | Loads [strings](Translation-types#strings) from `UnityInjector\Config\Strings`.
`Textures` | Loads [textures](Translation-types#textures) from `UnityInjector\Config\Textures`.
`All` | Loads all assets. Same as  `Assets \| Strings \| Textures`

***

### `Verbosity`
**(Default: `None`)**

Specifies, which messages are logged to the debug console. Combine multiple values with `|`.

Value | Description
--- | ---
`None` | Don't log anything. Will only output errors and important messages.
`Assets` | Logs messages related to asset textures.
`Strings` | Logs messages related to translatable strings.
`Textures` | Logs messages related to textures.
`All` | Logs everything. Same as `Assets \| Strings \| Textures`.

***

### `Dump`
**(Default: `None`)**

Specifies, which assets are [dumped](Translation-dumping). Combine multiple values with `|`.

Option | Description
--- | ---
`None` | Dump nothing
`Strings` | Dumps strings that YAT fails to translate. Also dumps a level where the string was encountered.
`Assets` | Dumps asset texture as a PNG file. The name of the file is the same that YAT uses to find the translated asset.
`Textures` | Dumps textures as a PNG file. The name of the file is the same that YAT uses to find the translated texture.
`TexSprites` | Dumps a texture that is used in some UIs. This just a special type of texture. The name of the file is the same that YAT uses to find the translated asset.

***

### `EnableStringReload`
**(Default: `False`)**

An optimization flag to prevent re-translating translated text.

If set to `True`, every time YAT will encounter a string that has been previously translated, the plug-in will reverse the translation before translating the same string again. This is useful if the translation files are [reloaded in-game](Translations#reloading-translation-files-in-game), as this will update all visible string translations right away.

If set to `False`, YAT will not re-translate strings, but reloading translation files will not update visible string translations until the in-game scene is reloaded manually.