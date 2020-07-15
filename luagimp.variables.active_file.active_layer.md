`luagimp.variables.active_file.active_layer` stores active layer. When creating new file, the automatically generated "background" layer becomes the active layer. Most functions need the active_layer to exist. Its value can be changed through [[luagimp.layer.stack.select()]] function.
# Usage:

```
luagimp.variables.active_file.active_layer
```

This field is an element of [[luagimp.variables.active_file]]