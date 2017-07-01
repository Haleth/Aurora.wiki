There are a number of functions and tables that are available to addons hosting Aurora. There are also a few functions and tables that the hosting addon can define to customize how Aurora skins the UI.

# Predefined Functions #
### private.classColorsUpdate(newColors) ###
This is used with the internal definition of `CUSTOM_CLASS_COLORS`. This accepts a table and applies its values to `CUSTOM_CLASS_COLORS`.

**Arguments**

    newColors: Table - Keys must be in the same format as RAID_CLASS_COLORS

**Returns**

    None

# Undefined Functions #

### private.classColorsHaveChanged() ###
This is used with the internal definition of `CUSTOM_CLASS_COLORS`. It is called from `CUSTOM_CLASS_COLORS:NotifyChanges()` to determine if any of the colors have changed. If this is not defined, callbacks will be dispatched in either case.

**Arguments**

    None

**Returns**

    colorsHaveChanged: Boolean - Whether or not a color has been changed.

### private.classColorsInit() ###
This is used with the internal definition of `CUSTOM_CLASS_COLORS`. It is called just after `CUSTOM_CLASS_COLORS` is defined in order to populate it with saved var data. If this is not defined, `CUSTOM_CLASS_COLORS` will be cloned from `RAID_CLASS_COLORS`.

**Arguments**

    None

**Returns**

    None

