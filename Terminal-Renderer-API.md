The terminal renderer draws ASCII characters directly to the system terminal. It has 16 colours, plus transparency to allow "seamless" sprite rendering over multiple backgrounds. The API is completely platform-independent.

# `TChar`
A struct containing the character and foreground/background colour.
Constructor: `TChar(char character='a', TermColour foregroundColour=WHITE, TermColour backgroundColour=BLACK)`
## Helper Types
### `enum TermColour`
The 16 (+transparent) colours that can be drawn in the terminal. Used throughout the Terminal Renderer for colours. See `Lintel/TermRender/TChar.h` for the full enum.

# `TSprite`
A sprite made up of `TChar`s.
## Methods
### `void SetSpriteFromString(const char* spriteData, uint16_t spriteWidth, uint16_t spriteHeight, TermColour foregroundColour, TermColour backgroundColour)`
Create a sprite directly from in-memory data:
+ A string containing the raw characters
+ The width and height of that sprite (the product of these must equal the length of the `spriteData` string)
+ The foreground and background colours of the sprite
### `void SetSpriteFromFile(const char* filePath)`
Create a sprite from a `.spt` file located at `filePath`.
### `void RecolourFullSprite(TermColour foregroundColour, TermColour backgroundColour)`
Change the foreground and background colours of the sprite.
### `TChar GetCharacterAtPosition(uint16_t x, uint16_t y, TChar underneath)`
Returns the character at location x,y in the sprite. Requires the underneath character in case there is a transparent colour.
### `uint16_t GetWidth()`, `uint16_t GetHeight()`
Getters for dimensions of the sprite.

# `TThing`
An abstract class of an 'entity' which has a location and is updated and rendered every frame.
While instances can be created with the public constructor, they shouldn't be. All lifetime management of `TThing`s is handled by a `TRen` through the  `createThing<TThingType>` method.
## Virtual Methods
These methods are designed to be overriden by a class inheriting from `TThing`.
### `void Setup()`
Called when a `TRen` renderer is registered to an `Application`. Used to initialise a default sprite, sprite center, position, and any custom member variables in a `TThing`.
### `void Update()`
Called each frame betewen drawing the background and just before being drawn. Used to collect input and move the `TThing`, for example.
## Methods
### One-time initialisers
+ `void InitPosition(TVec<float>)` - The screen-space position
+ `void InitSprite(const char*)` - Load and initialise the sprite from a filepath
+ `void InitSpriteCenter(TVec<int>)` - The center coordinate of the sprite
### `void SetVisibility(bool)`
Sets the visibility flag, i.e. whether the `TThing` is drawn.
### Getters
+ `std::string Name()` - The unique name
+ `std::unordered_set<std::string>* Tags()` - The set of tags describing how this `TThing` should behave
+ `TSprite* Sprite()` - The sprite
### Deletion
+ `void QueueDelete()` - Set this item to be deleted at the next convenience
+ `bool MarkedForDeletion()` - Getter for the deletion flag, used to check if this should be deleted
### Physics
+ `bool IsIntersecting(TThing* other)` - Checks for intersection against the `other` TThing
+ `bool MoveByAndCollideWith(float dx, float dy, std::string solidTag, bool collideWithScreenEdges=false)` - Moves this `TThing` by dx,dy, colliding with `TThing`s tagged with `solidTag`. Also won't move past the screen edges if `collideWithScreenEdges` is set. Returns whether the movement was interrupted by a collision.
## Members
### `TRen* Renderer`
The `TRen` which 'owns' this `TThing`.
### `TVec<float> Position`
The screen-space position of this `TThing`.

# `TVec`
A template for a 2d vector.
## Members
### `T x, y`
The coordinates the vector represents
## Methods
### `T DistanceTo(TVec<T> other)`
The pythagorean distance to the `other` position vector.
### `T HorizontalDistanceTo(TVec<T>)`, `T VerticalDistanceTo(TVec<T>)`
The respective distances in horizontal or vertical coordinates between this and the other vector.

# `TRen`
The core of the terminal renderer, handles draw calls, input gathering for this render pipeline, and the `TThing` entity system.
## Static Methods
### `void GetConsoleSize(int* x, int* y)`
Populates the values at x and y with the width and height of the terminal we are rendering to.
## Members
### `std::list<TThing*> Things`
A dynamic list of `TThings` that exist for this renderer.
## Methods
### `T* CreateThing(std::string name="", std::unordered_set<std::string> tags={})`
Creates and registers a `TThing` that will exist for this renderer.
### `TThing* GetThingByName(std::string name)`
Get a single thing by its unique name.
### `std::vector<TThing*> GetThingsWithTag(std::string tag)`
Get all things with a specific tag.
### `void QuitApp()`
Set the Application to quit/close on the next frame.
### `void SetTitle(const char*)`
Set the title of the terminal window/tab we're running in.
### `void SetBackgroundCharacter(TChar)`
Set a single character to clear the background to each frame.
### `void SetBackgroundSprite(std::string)`
Set a sprite to tile the background (by filepath).
### `int GetWidth()`, `int GetHeight()`
Getters for the width and height (in characters) of the terminal we're rendering to.
### Drawing Methods
+ `FillBufferWithCharacter(TChar)` - flush the entire screen to a single character
+ `DrawString(const char* message, TChar templateCharacter, int32_t x, int32_t y)` - draw a string using the formatting of a template character
+ `DrawString(const char* msg, TermColour foregroundColour, TermColour backgroundColour, int32_t x, int32_t y)` - draw a string using explicit foreground and background colours
+ `DrawSprite(TSprite sprite, int32_t x, int32_t y)` - Draw a sprite at coordinates
+ `DrawCharacter(TChar character, int32_t x, int32_t y)` - Draw a single character to the screen











