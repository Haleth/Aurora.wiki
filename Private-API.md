There are a number of functions and tables that are available to addons hosting Aurora. There are also a few functions and tables that the hosting addon can define to customize how Aurora skins the UI.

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