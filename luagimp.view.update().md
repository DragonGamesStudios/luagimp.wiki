`luagimp.view.update()` function is responsible for updating the view. It doesn't take any arguments and should be called in love.update(). It needs active view to work.

# Usage:
```
function love.load()
-- creating new file
luagimp.file.new{image_size={width=100, height=100}}

-- creating new view
luagimp.view.new()
end

function love.update(dt)
-- updating view
luagimp.view.update()
end

function love.draw()
--drawing view to the screen
luagimp.view.draw(150, 150)
end
```

This function is an element of [[luagimp.view]]