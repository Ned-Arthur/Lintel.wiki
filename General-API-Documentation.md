Lintel exposes an API through `Lintel.h`, which allows an application to use the engine. Many features are shared irrespective of the renderer:

# `Application`
Manages the lifetime of the app and all other engine features.
## Methods
### `Run()`
Begins the game loop, updating core features and the renderers which are currently in use. This takes control of the thread it is called from, so should often be the last thing called in `main()` (unless specific cleanup is required after quitting the game).
### `RegisterTRen(TRen*)`
Registers the Terminal Renderer argument as the Application's renderer. This should be called before `Run`ning the app.

# `Time`
Static/singleton class managing time information.
## Members
### `DeltaTime`
The time, in seconds, the previous frame took to render.
### `ClockTime`
The time, in seconds, since the program began running.
