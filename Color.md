A rainbow of predefined colors as well as a few color modification
functions. These all use a custom [ColorMixin] when manipulating colors.
Contains predefined colors as well as a few methods to create or modify
colors.

[ColorMixin]: https://github.com/Haleth/Aurora/wiki/Color#colormixin

***

### Color.Create(_r, g, b[, a]_)

Create a new color with the given color values. If `a` is not provided,
it defaults to `1`.

**Args:**
* `r` - red value between 0 and 1 _(number)_
* `g` - green value between 0 and 1 _(number)_
* `b` - blue value between 0 and 1 _(number)_
* `a` - _optional_ alpha value between 0 and 1 _(number)_

**Returns:**
* `color` - a new color object _(ColorMixin)_

***

### Color.Hue(_color, delta_)

Create a new color where the hue is offset by a percentage from the
given color. `color` can be a ColorMixin or a table with `r`, `g`, and
`b` keys.

**Args:**
* `color` - the color to be modified _(ColorMixin)_
* `delta` - a decimal from -1 to 1 where 0 confers no change _(number)_

**Returns:**
* `color` - a new color object _(ColorMixin)_
