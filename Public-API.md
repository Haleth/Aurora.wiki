The public API is housed in the global variable `Aurora`. It contains two tables, `Hook` and `Skin`, as well as a number of basic functions at the root level.

# [Aurora.Hook](https://github.com/Haleth/Aurora/wiki/Hook) #
This contains all of the functions that are securely hooked to a FrameXML function.

# [Aurora.Skin](https://github.com/Haleth/Aurora/wiki/Skin) #
This contains all of the functions used to skin a specific template.

# Aurora #
This contains the most basic skinning functions that all skins use.

### Aurora.SetHighlight(button, highlightType) ###
This will use HookScript to change the highlight texture. For `OnEnter` it is set to whatever is defined in [`private.highlightcolor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatehighlightcolor). For `OnLeave` it is set to [`private.normalColor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatenormalColor).

**Arguments**
 * `button` - button widget
 * `highlightType` - A string of value "color", "texture", or "backdrop"

### Aurora.SetBackdrop(frame, r, g, b[, a]) ###
This will use HookScript to change the highlight texture. For `OnEnter` it is set to whatever is defined in [`private.highlightcolor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatehighlightcolor). For `OnLeave` it is set to [`private.buttonColor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatebuttonColor).

**Arguments**
 * `frame` - button widget
 * `r`, `g`, `b` - decimal numbers representing a color
 * `a` - decimal number representing the alpha value of the color (optional)

**Notes**
The r, g, b color channels will be reduced by 60% for the background portion to provide contrast against the border. The border will always use an alpha value of 1.
