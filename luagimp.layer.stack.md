`luagimp.layer.stack` module contains functions allowing to move layers, delete layers, select layers and do another operations with layers stack. Most functions here take layer as one of the arguments. When you don't give it, the functions will operate on [[luagimp.variables.active_file.active_layer]]. If no active layer, functions will raise error.
<h1>Usage:</h1>

```
luagimp.layer.stack
```
<hr>
<h1>Functions:</h1>
<ul>
<li>[[select|luagimp.layer.stack.select]]</li>
<li>[[move|luagimp.layer.stack.move]]</li>
<li>[[delete|luagimp.layer.stack.delete]]</li>
</ul>
This module is an element of [[luagimp.layer]]