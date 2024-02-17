## Usage
```mcfunction
function ldl:_uninstall
```

## Description
Removes all scoreboards, data storage, and loaded entities of the datapack. The datapack will not be automatically disabled. Ensure that no other functionalities such as commands or other functions are run, and that no deaths occur after running this function, as these actions will eventually recreate scoreboards and data storage. To disable the datapack, use `/datapack disable <datapack>`. To re-enable, use `/datapack enable <datapack>` or if it was never disabled, use `/reload`.

## Return Values
- `0` with level of `success` is always returned.
