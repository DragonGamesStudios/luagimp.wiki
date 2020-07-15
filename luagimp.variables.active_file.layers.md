`luagimp.variables.active_file.layers` stores the file's layers. The lower the layer index is, the higher the layer is, which means, that the top layer is `luagimp.variables.active_file.layers[1]` and the bottom layer is `luagimp.variables.active_file.layers[#luagimp.variables.active_file.layers]`.
# Usage:

```
luagimp.variables.active_file.layers
```

This field is an element of [[luagimp.variables.active_file]]