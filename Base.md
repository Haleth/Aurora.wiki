# Aurora.Base #
This contains the most basic skinning functions that any skin could use.

### Base.CropIcon(texture[, parent]) ###
This will crop an icon via `SetTexCoord` to remove the built in border. If `parent` is supplied, a new texture will be created to act as a new black border for the icon.

**Arguments**
 * `texture` - texture widget
 * `parent` - widget capable of creating textures


### Base.SetHighlight(button, highlightType) ###
This will use HookScript to change the highlight texture. For `OnEnter` it is set to whatever is defined in [`private.highlightcolor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatehighlightcolor). For `OnLeave` it is set to [`private.normalColor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatenormalcolor) or for backdrop types it is set to [`private.buttonColor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatebuttoncolor).

**Arguments**
 * `button` - button widget
 * `highlightType` - A string of value "color", "texture", or "backdrop"

**Notes**
 * When `highlightType` is other than "backdrop", it's assumed that the textures to be highlighted are collected in the table `button._auroraHighlight`.
 * `highlightType` is what determines what method is used to change the color for the widget. "color" will have it use `SetColorTexture`, "texture" will have it use `SetVertexColor`, and "backdrop" will have it use `SetBackdrop[Border]Color`


### Base.SetBackdrop(frame, r, g, b[, a]) ###
This will use HookScript to change the highlight texture. For `OnEnter` it is set to whatever is defined in [`private.highlightcolor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatehighlightcolor). For `OnLeave` it is set to [`private.buttonColor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatebuttoncolor).

**Arguments**
 * `frame` - frame widget
 * `r`, `g`, `b` - decimal numbers representing a color
 * `a` - decimal number representing the alpha value of the color (optional)

**Notes**
 * The r, g, b color channels will be reduced by 60% for the background portion to provide contrast against the border. 
 * The border will always use an alpha value of 1.
