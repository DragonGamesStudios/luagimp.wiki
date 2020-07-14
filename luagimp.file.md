`luagimp.file` module contains GIMP filesystem functions. It allows you to create, export, save, open etc. files. For every file operation it uses your project's identity (appData Directory). If you have not set it, in most cases, the module won't work. To do that, simply use:
```
function love.load()
    love.filesystem.setIdentity("name-of-your-directory")

    -- your love.load() code here

end
```
<h1>Usage:</h1>

```
luagimp.file
```

You will find the directory in AppData. (win+r, %appdata%, LOVE directory->name-of-your-directory directory).
<hr>

<h1>Functions:</h1>
<ul>
<li>[[new()|luagimp.file.new()]]</li>
<li>[[set_active_file()|luagimp.file.set_active_file()]]</li>
</ul>
<h1>Fields (read-only):</h1>
<ul>
<li>[[variables.files|luagimp.file.variables.files]]</li>
</ul>
This module is an element of [[luagimp|luagimp]]