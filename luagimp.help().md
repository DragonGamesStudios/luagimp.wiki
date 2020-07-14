`luagimp.help()` function gives information about luaGIMP modules, functions and fields. Not all elements have help strings, but it will most likely change. You can either give arguments or not. When no arguments given, it will return `luagimp` help string and its fields. If given, the function will return specified module help string. If you want to get information about function, e. g. `luagimp.file.new()`, give the "new" key as the second argument. The output is written to the file with path specified by [[luagimp.set_log_output()|luagimp.set_log_output()]]. When no file on given path, the function will create it.
<h1>Usage:</h1>

```
-- no arguments given
luagimp.help()

-- one argument given - information about module
luagimp.help(luagimp.file)

-- two arguments given - information about function/field
luagimp.help(luagimp.file, "new")
```
This function is an element of [[luagimp|luagimp]]