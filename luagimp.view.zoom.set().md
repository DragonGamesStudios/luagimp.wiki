`luagimp.view.zoom.set()` function sets your view zoom level to given value.

# Usage:
```
-- creating new file
luagimp.file.new{name="file"}

-- creating new view
luagimp.view.new()

-- zoom = 1

-- zooming in
luagimp.view.zoom.set(24)

-- zoom = 24

-- zooming out
luagimp.view.zoom.set(6)

-- zoom = 6
```

This function is an element of [[luagimp.view.zoom]]