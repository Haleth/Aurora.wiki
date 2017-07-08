The public API is housed in the global variable `Aurora`. It contains two tables, `Hook` and `Skin`, as well as a number of basic functions at the root level.

# [Aurora.Hook](https://github.com/Haleth/Aurora/wiki/Hook) #
This contains all of the functions that are securely hooked to a FrameXML function.

# [Aurora.Skin](https://github.com/Haleth/Aurora/wiki/Skin) #
This contains all of the functions used to skin a specific template.

# Aurora #
This contains the most basic skinning functions that all skins use.

### Aurora.SetHighlight(button) ###
This will use HookScript to change the highlight texture. For `OnEnter` it is set to whatever is defined in [`private.highlightcolor`](https://github.com/Haleth/Aurora/wiki/Private-API#privatehighlightcolor). For `OnLeave` it is set to black.

**Arguments**
 * `button` - button widget
