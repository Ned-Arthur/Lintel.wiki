Lintel exposes an API through `Lintel.h`, which allows an application to use the engine. Many features are shared irrespective of the renderer:

# `Application`
Manages the lifetime of the app and all other engine features.
## Methods
### `void Run()`
Begins the game loop, updating core features and the renderers which are currently in use. This takes control of the thread it is called from, so should often be the last thing called in `main()` (unless specific cleanup is required after quitting the game).
### `void RegisterTRen(TRen*)`
Registers the Terminal Renderer argument as the Application's renderer. This should be called before `Run`ning the app.

# `Time`
Static/singleton class managing time information.
## Members
### `float DeltaTime`
The time, in seconds, the previous frame took to render.
### `float ClockTime`
The time, in seconds, since the program began running.

# `Input`
Static/singleton class managing input handling
## Methods
### `KeyState GetKeyState(Key)`
Fetches the state of a key described by the enum value (e.g. escape, arrow keys, enter).
### `KeyState GetKeyState(char)`
Fetches the state of a key described by a character (e.g. a letter, number, symbol).
## Helper Types
### `enum Key`
Contains keys which aren't represented as characters, such as escape. See `Lintel/Input.h` for the full enum.
### `struct KeyState`
Flags for the current state of a specific key
+ `bool IsHeld` - Is currently pressed down
+ `bool JustPressed` - Transitioned from open to pressed on the last frame

# `Random`
Static/singleton class managing randomness.
## Methods
### `int32_t IntRange(int32_t lowerBound, int32_t upperBound)`
Returns a random integer between the two bounds. Bounds are inclusive.
### `T PickItem(std::vector<T>)`
Returns a random item from the vector.









