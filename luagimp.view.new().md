`luagimp.view.new()` function creates new view for active file. Every file can have only one view. View can be drawn and updated. The function doesn't take any arguments. If active file already has its view, this view is replaced.

# Usage:
```
-- creating new file
luagimp.file.new{}

-- creating new view
luagimp.view.new()
```

This function is an element of [[luagimp.view]]