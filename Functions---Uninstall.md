## Usage
```mcfunction
function ldl:_uninstall
```

## Description
Removes all scoreboards, data storage, and loaded entities of the data pack. However, it does not automatically disable the data pack. Ensure that no other functionalities, such as commands or other functions, are run after executing this function. Also, avoid any deaths as these actions will eventually recreate scoreboards and data storage. To disable the data pack, use the command `/datapack disable <data pack>`. To re-enable, use `/datapack enable <data pack>` or if it was never disabled, use `/reload`. For further instructions on how to uninstall the data pack, click [here](Installation#uninstallation).

## Return Values
- `0` with level of `success` is always returned.
