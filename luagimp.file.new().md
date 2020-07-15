`luagimp.file.new()` function creates new file basing on given data in argument. As an argument, it takes one table - file model. It automatically creates new layer with name "background" and sets it as the active layer.<br>
<strong>WARNING: This function automatically sets created file as the active file</strong>
<h1>Usage:</h1>

```
luagimp.file.new {
    template = string ("none" by default. Template pre-sets arguments),
    image_size = {
        width = number (100 by default. Defines image width),
        height = number (100 by default. Defines image height),
        unit = string ("px" by default. Defines unit used by width and height fields)
    },
    advanced_options = {
        x_resolution = number (300 by default. Defines x resolution in ppi),
        y_resolution = number (300 by default. Defines y resolution in ppi),
        color_space = string ("RGB-color" by default. Defines image color space),
        gamma = string ("sRGB" by default. Defines image gamma),
        color_manage = bool (true by default. Tells luagimp if it should color manage the image),
        fill_with = string ("background-color" by default. Defines what should the image be filled with when created)
    }
}
```

This function is an element of [[luagimp.file|luagimp.file]]