Lintel uses custom file types where useful.
# Terminal Sprites: `.spt`
Contains the sprite text, as well as colours.
## Example:
```
LINTEL-SPRITE
MONO: WHITE BLACK
SIZE: 2 2
ab
cd
```
Line-by-line breakdown:
+ `LINTEL-SPRITE` - Mandatory header
+ `MONO: WHITE BLACK` - 'Monochrome' colours: The whole sprite has the same foreground and background colours. Listed in the order FOREGROUND BACKGROUND. Uses the same format as the `TermColour` enum.
+ `SIZE: 2 2` - Specify the X Y size of the sprite
+ `ab` - First line of sprite data
+ `cd` - Second line of sprite data