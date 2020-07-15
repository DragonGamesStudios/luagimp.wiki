`luagimp.layer.stack.select()` function selects layer based on what given argument. It take one argument, which can be either string, number or table. The selected layer becomes [[luagimp.variables.active_file.active_layer]]<br>
<strong>WARNING: This function needs [[luagimp.variables.active_file]] to work.</strong>
### argument: string
You can give string as an argument to the function, it can be either "top", "bottom", "below", "above".
* "top" means the top layer of active file. It is basically the first element of [[luagimp.variables.active_file.layers]].
* "bottom" means the bottom layer of active file. It is basically the last element of [[luagimp.variables.active_file.layers]].
* "below" means one layer below [[luagimp.variables.active_file.active_layer]].
* "above" means one layer above [[luagimp.variables.active_file.active_layer]].

<strong>WARNING: "above" and "below" values need [[luagimp.variables.active_file.active_layer]] in order to work</strong>

Every other value will raise an error.

```
-- creating new file
luagimp.file.new {} 

-- creating new layer
luagimp.layer.new {name="1"} 

-- selecting layer above automatically generated "background" layer
luagimp.layer.stack.select("above")

-- layer "1" is now selected

-- selecting layer below "1" layer
luagimp.layer.stack.select("below")

-- layer "background" is now selected.

-- selecting the top layer
luagimp.layer.stack.select("top")

-- layer "1" is now selected

-- selecting the bottom layer
luagimp.layer.stack.select("bottom")

-- layer "background" is now selected
```
### argument: number
You can give number as an argument to the function. If you give _n_ as argument, the function will select _n_-th layer from the top.
When you try to select layer, that doesn't exist, the function will raise an error.

```
-- creating new file
luagimp.file.new {} 

-- creating new layer
luagimp.layer.new {name="1"}

-- selecting the "1" layer (it has index 1, since it's created over default "background layer")
luagimp.layer.stack.select(1)
```

### argument: table
You can give table as an argument to the function. The table must be a layer in [[luagimp.variables.active_file]]. If the function won't find the layer in [[luagimp.variables.active_file.layers]], it will raise an error.

```
-- creating new file
luagimp.file.new {} 

-- creating new layer
luagimp.layer.new {name="1"}

-- selecting "1" layer.
luagimp.layer.stack.select(luagimp.variables.active_file.layers[1])
```

This function is an element of [[luagimp.layer.stack]]