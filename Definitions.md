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