There are a number of functions and tables that are available to addons hosting Aurora. There are also a few functions and tables that the hosting addon can define to customize how Aurora skins the UI.

# Predefined Tables #

### private.highlightColor ###
This is a [ColorMixin](https://github.com/Gethe/wow-ui-source/blob/live/SharedXML/Util.lua#L565) and contains the color definition for highlights across the UI. `highlightColor` is used in hover events for buttons, as well as an accent color in other contexts. By default, this will be set to the player's class color.

### private.normalColor ###
This is a [ColorMixin](https://github.com/Gethe/wow-ui-source/blob/live/SharedXML/Util.lua#L565) and contains the color definition for highlight elements when they are not being hovered. By default, this is set to an opaque white.

### private.buttonColor ###
This is a [ColorMixin](https://github.com/Gethe/wow-ui-source/blob/live/SharedXML/Util.lua#L565) and contains the color definition used for buttons. By default, this is set to an opaque dark grey color (20%).

### private.frameColor ###
This is a [ColorMixin](https://github.com/Gethe/wow-ui-source/blob/live/SharedXML/Util.lua#L565) and contains the color definition the primary frame background. By default, this will be a black with an alpha value of 60%.


# Predefined Functions #

### private.classColorsReset(colors) ###
This is used to reset a color table to the default `RAID_CLASS_COLORS` values. An optional `colors` argument can be used to reset a local table, overwise `CUSTOM_CLASS_COLORS` will be used.

**Arguments**
 * `colors` - table?

# Undefined Functions #

### private.classColorsHaveChanged() ###
This is called from `CUSTOM_CLASS_COLORS:NotifyChanges()` to determine if any of the colors have changed. If this is not defined, callbacks will be dispatched in either case.

**Returns**
 * `colorsHaveChanged` - boolean

### private.classColorsInit() ###
This is called when the FrameXML is about to be skinned in order to populate `CUSTOM_CLASS_COLORS` with color data. If this is not defined, `CUSTOM_CLASS_COLORS` will be cloned from `RAID_CLASS_COLORS`.