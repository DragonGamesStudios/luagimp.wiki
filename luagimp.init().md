`luagimp.init()` is the most important function in library. It loads every module. Without it, library won't work. It should be called in the beginning of the main.lua file, right after including the library. In order to work properly, the library needs to know the way it was included ("dofile/require") and its path (based on "dofile/require"). It takes two arguments. First defines the way it was included, second defines path.
<h1>Usage:</h1>

```
-- require
require "libraries.luagimp.main"
luagimp.init("require", "libraries.luagimp")

-- dofile (or every other function using its kind of path)
dofile "libraries/luagimp/main.lua"
luagimp.init("dofile", "libraries/luagimp")
```

This function is an element of [[luagimp|luagimp]]