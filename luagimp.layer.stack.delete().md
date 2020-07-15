`luagimp.layer.delete()` function is used to delete layers. It takes one or zero arguments. When zero, it deletes the active layer and activates layer below the active layer. The argument can also be either number or table. When number, let's say _n_ is given, the layer on index _n_ is removed. When table, the layer given as table is removed. When trying to remove layer, that doesn't exist, function will raise an error. When active layer gets deleted, the layer, that was below it gets activated. If no layer below, the layer above will be activated.

# Usage:
```
-- creating new file
luagimp.file.new{}

-- creating new layer
luagimp.layer.new{name="1"}

-- deleting new layer with index
luagimp.layer.stack.delete(1)

-- restoring
luagimp.layer.new{name="1"}

-- deleting new layer with table
luagimp.layer.stack.delete(luagimp.variables.new_file.layers[1])

-- restoring
luagimp.layer.new{name="1"}

-- activating new layer
luagimp.stack.select(1)

-- deleting new layer as active layer
luagimp.stack.delete()
```

This function is an element of [[luagimp.layer.stack]]