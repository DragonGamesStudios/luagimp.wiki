`luagimp.layer.stack.move()` function moves layers in the stack. It takes from one to two arguments: layer and information where to move the layer. When only one argument is given, the layer is set to [[luagimp.variables.active_file.active_layer]] and the argument is interpreted as information where to move the layer. Layer can be defined by a table or number, and information where to move can be either number or string.

# layer argument: number
When layer is defined by number, for example _n_, the function moves the layer on the _n_-th index. When layer on defined index does not exist, the function will raise an error.

```
-- creating new file
luagimp.file.new{}

-- creating new layer
luagimp.layer.new{name="1"}

-- moving the "background" layer to the top position
luagimp.layer.stack.move(2, "top")
```

# layer argument: table
When layer is defined by table, the function interprets this table as file's layer. If the layer will not be found, the function will raise an error.

```
-- creating new file
luagimp.file.new{}

-- creating new layer
luagimp.layer.new{name="1"}

-- moving the "background" layer to the top position
luagimp.layer.stack.move(luagimp.variables.active_file.layers[2], "top")
```

# layer argument: none
As written before, when only one argument given the moved layer will be the active layer.

```
-- creating new file
luagimp.file.new{}

-- creating new layer
luagimp.layer.new{name="1"}

-- moving the active ("background") layer to the top position
luagimp.layer.stack.move("top")
```

# where argument: string
When "where" argument is a string, it can be either "top", "bottom", "above", "below". Every other value will raise an error.
* "top" means moving the layer to the top position (index 1)
* "bottom" means moving the layer to the bottom position (last index)
* "above" means moving the layer one layer up (index-1)
* "below" means moving the layer one layer down (index+1)

```
-- creating new file
luagimp.file.new{}

-- creating new layer
luagimp.layer.new{name="1"}

-- moving the "background" layer to the top position
luagimp.layer.stack.move("top")

-- moving the "background" layer to the bottom position
luagimp.layer.stack.move("bottom")

-- moving the "background" layer to the top position using "above"
luagimp.layer.stack.move("above")

-- moving the "background" layer to the bottom position using "below"
luagimp.layer.stack.move("below")
```

# where argument: number
When "where" argument is a number, the layer is moved to the index defined by "where". For example, when given _n_, the layer will be moved to _n_-th position.

```
-- creating new file
luagimp.file.new{}

-- creating new layer
luagimp.layer.new{name="1"}

-- moving the "background" layer to the top position
luagimp.layer.stack.move(1)
```

This function is an element of [[luagimp.layer.stack]]