`luagimp.log()` function is used to log information to specified by [[luagimp.set_log_output()|luagimp.set_log_output()]] file. It takes unlimited amount of arguments - it will write everything given to it.<br>
<strong>WARNING: The function works only when luagimp._DEBUG == true</strong>
<h1>Usage:</h1>

```
a, b = 1, 2
luagimp.log(a, b) -- output: [[
1
2
]]
```
This function is an element of [[luagimp|luagimp]]