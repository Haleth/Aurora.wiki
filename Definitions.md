## Backdrop ##
Aurora has its own drop-in replacement for Blizzards frame backdrop API. It uses the same arguments as the original, but with three additional methods: `frame:[Get|Set]BackdropBorderLayer(layer, sublevel)`, `frame:GetBackdropTexture(texture)`.

`SetBackdropBorderLayer` allows you to adjust the texture layer and sublevel that the backdrop border is rendered on.

`GetBackdropTexture` provides access to the underlying textures that make up the backdrop. `texture` is a string of value "l", "r", "t", and "b" for each side, "tl", "tr", "bl", and "br" for the corners, and "bg" for the background.


## Color Table ##
All colors in Aurora are defined as tables using the [ColorMixin](https://github.com/Gethe/wow-ui-source/blob/live/SharedXML/Util.lua#L565). While this is not explicitly required, all color tables must have at least the keys:
``` lua
local t = {
	r = 0, -- number 0 - 1
	g = 1, -- number 0 - 1
	b = 1, -- number 0 - 1
	a = 1, -- number 0 - 1 (optional)
	colorStr = "ff00ffff", -- string argb hex (optional)
}
```