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









