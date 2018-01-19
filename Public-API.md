The public API is housed in the global variable `Aurora`. The tables listed here each have a Pre and Post table that can be used to define a function to be called before or after a particular API function.

`Pre` and `Post` functions will be provided with the same arguments that are passed to the original function. `Post` functions will also be sent the return value for the original function as the first argument.

# Predefined Values #

### Aurora.highlightColor - _[ColorTable]_ ###
The color definition for highlights across the UI. `highlightColor` is used in hover events for buttons, as well as an accent color in other contexts. By default, this will be set to the player's class color.

### Aurora.buttonColor - _[ColorTable]_ ###
The color definition used for buttons. By default, this is set to an opaque dark grey color (20%).

### Aurora.frameColor - _[ColorTable]_ ###
The color definition used for the frame background. By default, this will be a black with an alpha value of 20%.

### [Aurora.Base](https://github.com/Haleth/Aurora/wiki/Base) - _table_ ###
The most basic skinning functions that are the foundation of every skin an Aurora.

### [Aurora.Hook](https://github.com/Haleth/Aurora/wiki/Hook) - _table_ ###
Functions that are securely hooked to a FrameXML function.

### [Aurora.Scale](https://github.com/Haleth/Aurora/wiki/Scale) - _table_ ###
An experimental API that provides alternative position and size functions to allow a frame to scale based on screen size.

### [Aurora.Skin](https://github.com/Haleth/Aurora/wiki/Skin) - _table_ ###
A collection of functions used to skin a specific template.

[ColorTable]: https://github.com/Haleth/Aurora/wiki/Definitions#color-table