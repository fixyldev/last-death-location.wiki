## Usage
```mcfunction
function ldl:_uninstall
```

## Description
Removes all scoreboards, data storage, and loaded entities of the datapack. However, it does not automatically disable the datapack. Ensure that no other functionalities, such as commands or other functions, are run after executing this function. Also, avoid any deaths as these actions will eventually recreate scoreboards and data storage. To disable the datapack, use the command `/datapack disable <datapack>`. To re-enable, use `/datapack enable <datapack>` or if it was never disabled, use `/reload`. For further instructions on how to uninstall the datapack, click [here](Installation#uninstallation).

## Return Values
- `0` with level of `success` is always returned.
