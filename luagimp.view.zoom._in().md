`luagimp.view.zoom._in()` function zooms in your view by given value. It's exact opposite of [[luagimp.view.zoom.out()]]. <br>
<strong>This function is luagimp.view.zoom_in(), not luagimp.view.zoom.in() (Syntax reasons)</strong>

# Usage:
```
-- creating new file
luagimp.file.new{name="file"}

-- creating new view
luagimp.view.new()

-- zoom = 1

-- zooming in
luagimp.view.zoom_in(2)

-- zoom = 2

-- zooming in
luagimp.view.zoom._in(3)

-- zoom = 6
```

This function is an element of [[luagimp.view.zoom]]