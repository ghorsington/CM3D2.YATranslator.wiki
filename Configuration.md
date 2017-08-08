YAT is configured using INI configuration file provided by UnityInjector.

## Configuration file location

The configuration file is located in `UnityInjector\Config\YATranslator.ini`. If the file does not exist, run the game once. This will create a default configuration file.

## Available configuration options

### `Load` (Default: `All`)

Specifies which assets are loaded.

Possible values:

Value | Description
--- | ---
`Assets` | Loads [assets](../Translation-types#assets) from `UnityInjector\Config\Assets`.
