# Aurora.Base #
The most basic skinning functions that are the foundation of every skin an Aurora.

### Base.AddSkin(addonName, func) ###
Allows an external addon to add a skinning function for the specified AddOn. `func` will run when the `ADDON_LOADED` event is triggered for `addonName`. 

**Arguments**
 * `addonName` - String: the name of the AddOn to be skinned
 * `func` - Function: used to skin the AddOn

### Base.CreateColor(r, g, b[, a]) ###
Creates a new [ColorTable] using the provided color values. `a` will default to `1` if not defined.

**Arguments**
 * `r`, `g`, `b` - Number: 0 - 1 to represent a color
 * `a` - Number: 0 - 1 to represent the alpha value of the color (optional)

**Returns**
 * `color` - [ColorTable]


### Base.CropIcon(texture[, parent]) ###
This will crop an icon to remove the built in border. If `parent` is supplied, a new texture will be created to act as a new black border for the icon.

**Arguments**
 * `texture` - UI Widget: a Texture
 * `parent` - UI Widget: a widget capable of creating textures

**Returns**
 * `iconBorder` - the created icon border, if any


### Base.CreateBackdrop(frame, options) ###
Applies a [backdrop] to `frame` using the given options table.

**Arguments**
 * `frame` - UI Widget: a Frame
 * `options` - Table: [backdrop options](https://wow.gamepedia.com/API_Frame_SetBackdrop)


### Base.SetBackdrop(frame[, r, g, b[, a]]) ###
Applies a basic single color [backdrop] to `frame`. If a color is not supplied, [`Aurora.frameColor`](https://github.com/Haleth/Aurora/wiki/Public-API#auroraframecolor---colortable) will be used. `a` will default to `1` if not defined.

**Arguments**
 * `frame` - UI Widget: a Frame
 * `r`, `g`, `b` - Number: 0 - 1 to represent a color
 * `a` - Number: 0 - 1 to represent the alpha value of the color (optional)

**Notes**
 * The r, g, b color channels will be reduced by 60% for the background portion to provide contrast against the border. 
 * The border will always use an alpha value of 1.


### Base.SetBackdropColor(frame[, r, g, b[, a]]) ###
Sets the background and border color for `frame`. If a color is not supplied, [`Aurora.frameColor`](https://github.com/Haleth/Aurora/wiki/Public-API#auroraframecolor---colortable) will be used. `a` will default to `1` if not defined.

**Arguments**
 * `frame` - UI Widget: a Frame
 * `r`, `g`, `b` - Number: 0 - 1 to represent a color
 * `a` - Number: 0 - 1 to represent the alpha value of the color (optional)

**Notes**
 * The r, g, b color channels will be reduced by 60% for the background portion to provide contrast against the border. 
 * The border will always use an alpha value of 1.


### Base.SetFont(fontObj, fontPath, fontSize, fontStyle[, fontColor[, shadowColor[, shadowX, shadowY]]]) ###
This provides all-in-one font settings adjustment for the specified font.

**Arguments**
 * `fontObj` - UI Widget: a Font Object OR String: the global name of a Font Object
 * `fontPath` - String: the path to the font file
 * `fontSize` - Number: the size of the font
 * `fontStyle` - String: comma-delimited combination of "OUTLINE", "THICKOUTLINE", and "MONOCHROME"
 * `fontColor` - [ColorTable]: the color for the font
 * `shadowColor` - [ColorTable]: the color for the font's shadow
 * `shadowX`, `shadowY` - Number: offsets for the shadow relative to the main text


### Base.SetHighlight(button, highlightType[, enter[, leave]]) ###
Provides color highlighting to the given button using [`Aurora.highlightcolor`](https://github.com/Haleth/Aurora/wiki/Public-API#aurorahighlightcolor---colortable).

**Arguments**
 * `button` - UI Widget: a Button
 * `highlightType` - String: a value of "color", "texture", or "backdrop"
 * `enter` - Function: override the default OnEnter handler (optional)
 * `leave` - Function: override the default OnLeave handler (optional)

**Notes**
 * When `highlightType` is "color" or "texture, it's assumed that the textures to be highlighted are collected in the table `button._auroraHighlight`.
 * When `highlightType` is "backdrop", an optional `button._auroraBDFrame` may be defined to be used as the highlight frame instead of the button itself.
 * `highlightType` is what determines what method is used to change the color for the widget. "color" will have it use `SetColorTexture`, "texture" will have it use `SetVertexColor`, and "backdrop" will have it use `Base.SetBackdropColor`


### Base.SetTexture(texture, textureName, useTextureSize) ###
Sets a predetermined composite texture the one given.

**Arguments**
 * `texture` - UI Widget: a Texture
 * `textureName` - String: the name of a registered composite texture
 * `useTextureSize` - Boolean: if `texture` should be resized based on the original dimensions of the composite texture

**Notes**
 * This uses an [OffScreenFrame widget](https://wow.gamepedia.com/Widget_API#OffScreenFrame) to make composite textures made up of multiple textures.
 * Composite textures are not created until called for in this function.

### Base.RegisterTexture(textureName, createFunc) ###
Register a new composite texture wit the given name

**Arguments**
 * `textureName` - String: the name of the composite texture to be registered 
 * `createFunc` - Function: used to generate the composite texture

### Base.IsTextureRegistered(textureName) ###
Check if there is already a composite texture with the given name.

**Arguments**
 * `textureName` - String: the name of a possibly registered composite texture

**Returns**
 * `isRegistered` - Boolean: if the given name is registered


[Backdrop]: https://github.com/Haleth/Aurora/wiki/Definitions#backdrop
[ColorTable]: https://github.com/Haleth/Aurora/wiki/Definitions#color-table