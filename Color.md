# Aurora.Color #
Contains predefined [colors](ColorTable) as well as a few methods to create or modify colors.

### Color.Create(r, g, b[, a]) ###
Creates a new [ColorTable] using the provided color values. `a` will default to `1` if not defined.

**Arguments**
 * `r`, `g`, `b` - Number: 0 - 1 to represent a color
 * `a` - Number: 0 - 1 to represent the alpha value of the color (optional)

**Returns**
 * `color` - [ColorTable]

### Colors - _[ColorTable]_ ###
 * Color.yellow - [1, 0.82, 0](http://chir.ag/projects/name-that-color/#FFD100)
 * Color.black - [0, 0, 0](http://chir.ag/projects/name-that-color/#000000)
 * Color.darkGray - [0.2, 0.2, 0.2](http://chir.ag/projects/name-that-color/#333333)
 * Color.gray - [0.5, 0.5, 0.5](http://chir.ag/projects/name-that-color/#808080)
 * Color.white - [1, 1, 1](http://chir.ag/projects/name-that-color/#FFFFFF)

### Color.highlight - _[ColorTable]_ ###
The color definition for highlights across the UI. `highlight` is used in hover events for buttons, as well as an accent color in other contexts. By default, this will be set to the player's class color.

### Color.button - _[ColorTable]_ ###
The color definition used for buttons. By default, this is set to `darkGray`.

### Color.frame - _[ColorTable]_ ###
The color definition used for the frame background. By default, this will be `black` with an alpha value of 20%.

[ColorTable]: https://github.com/Haleth/Aurora/wiki/Definitions#color-table