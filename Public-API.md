The public API is housed in the global variable `Aurora`. It contains a few tables, `Base`, `Hook`, and `Skin`. Within each of these is a Pre and Post table that can be used to define a function to be called before or after a particular API function.

Pre and Post functions will be provided with the same arguments that are passed to the original function. Post functions though will be sent and additional argument holding the return value for the original function or nil if none.

# [Aurora.Base](https://github.com/Haleth/Aurora/wiki/Base) #
This contains the most basic skinning functions that any skin could use.

# [Aurora.Hook](https://github.com/Haleth/Aurora/wiki/Hook) #
This contains all of the functions that are securely hooked to a FrameXML function.

# [Aurora.Skin](https://github.com/Haleth/Aurora/wiki/Skin) #
This contains all of the functions used to skin a specific template.