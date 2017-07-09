The public API is housed in the global variable `Aurora`. It contains two tables, `Hook` and `Skin`, as well as a number of basic functions at the root level.

# [Aurora.Hook](https://github.com/Haleth/Aurora/wiki/Hook) #
This contains all of the functions that are securely hooked to a FrameXML function.

# [Aurora.Skin](https://github.com/Haleth/Aurora/wiki/Skin) #
This contains all of the functions used to skin a specific template.

# Aurora #
This contains the most basic skinning functions that all skins use.

### Aurora.SetHighlight(button, highlightType) ###
This will use HookScript to change the highlight texture. For `OnEnter` it is set to whatever is defined in [`private.highlightcolor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatehighlightcolor). For `OnLeave` it is set to [`private.normalColor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatenormalcolor) or for backdrop types it is set to [`private.buttonColor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatebuttoncolor).

**Arguments**
 * `button` - button widget
 * `highlightType` - A string of value "color", "texture", or "backdrop"

**Notes**
 * When `highlightType` is other than "backdrop", it's assumed that the textures to be highlighted are collected in the table `button._auroraHighlight`.
 * `highlightType` is what determines what method is used to change the color for the widget. "color" will have it use `SetColorTexture`, "texture" will have it use `SetVertexColor`, and "backdrop" will have it use `SetBackdrop[Border]Color`

### Aurora.SetBackdrop(frame, r, g, b[, a]) ###
This will use HookScript to change the highlight texture. For `OnEnter` it is set to whatever is defined in [`private.highlightcolor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatehighlightcolor). For `OnLeave` it is set to [`private.buttonColor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatebuttoncolor).

**Arguments**
 * `frame` - frame widget
 * `r`, `g`, `b` - decimal numbers representing a color
 * `a` - decimal number representing the alpha value of the color (optional)

**Notes**
 * The r, g, b color channels will be reduced by 60% for the background portion to provide contrast against the border. 
 * The border will always use an alpha value of 1.
