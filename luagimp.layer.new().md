`luagimp.layer.new()` function creates new layer. Like [[luagimp.file.new()]], it takes one argument - model.

<strong>WARNING: Needs [[luagimp.variables.active_file]] to work properly.</strong>

# Usage:

```
luagimp.layer.new {
    name = string ("Unnamed") (layer name. When layer with such name exists, it'll get proper ending ( #45 and so on)),
    mode = string ("normal") (layer blend mode),
    composite_space = string ("auto") (layer composite space),
    composite_mode = string ("auto") (layer composite mode),
    width = number (image width) (layer width),
    height = number (image height) (layer height),
    dimension_unit = string ("px") (unit used for dimension size calculation),
    x_offset = number (0) (layer x-offset),
    y_offset = number (0) (layer y-offset),
    offset_unit = string ("px") (unit used for offset calculation),
    opacity = number (100), (0-100, layer opacity),
    fill_with = string ("background-color") (information about what should layer be filled with),
    switches = {
        visible = boolean (false) (defines layer visibility),
        linked = boolean (false) (defines if layer should be linked),
        lock_pixels = boolean (false) (defines if layer should lock pixels),
        lock_position_and_size = boolean (false) (defines if layer should lock position and size),
        lock_alpha = boolean (false) (defines if layer should lock alpha),
    }
}
```

This function is an element of [[luagimp.layer]]