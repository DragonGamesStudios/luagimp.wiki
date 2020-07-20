`luagimp.view.zoom._in()` function zooms out your view by given value. It's exact opposite of [[luagimp.view.zoom._in()]]. <br>

# Usage:
```
-- creating new file
luagimp.file.new{name="file"}

-- creating new view
luagimp.view.new()

-- zoom = 1

-- zooming in
luagimp.view.zoom._in(6)

-- zoom = 6

-- zooming out
luagimp.view.zoom.out(3)

-- zoom = 2
```

This function is an element of [[luagimp.view.zoom]]