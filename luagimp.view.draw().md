`luagimp.view.draw()` function draws active file view to screen on given coordinates (arguments). View origin is in the middle of view, so actual drawing coordinates are `x - luagimp.variables.active_file.width/2` and `y - luagimp.variables.active_file.height/2`. It should be drawn in love.draw().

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