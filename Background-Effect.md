Within the header data of [level.json](level.json) is a parameter named `background_effect` (abbreviated "BGFX"). This parameter decides which background effect to use when the level is being played. Background effects are exactly what the name implies: visual effects that happen in the background. These effects are somewhat similar to visualizers in audo players, with the capability of reacting to both the player's actions and the progression of the level. 

Currently, all of the background effects are hard-coded into the engine and are (mostly) not user-customizable, although some of them do change appearance depending on other data defined in the header such as `bg_color`.

# List of background effects

| ID | Description |
|----|-------------|
| none | Solid black background. Used if `background_effect` isn't specified or the value it's set to doesn't correspond to an effect. |
| solid | Solid background, with the color of a darker version of whatever `bg_color` is set to. |
| tile | Plays a tiled animation sourced from a level's `tile.png` file. A `tile.json` file can also be added to specify frame order, sizes, and other behavior (see below). If `tile.json` isn't found, the game will try to generate its own frame data from the given `tile.png`. |
| fire | A wall of squares that change color and velocity to resemble a basic fire effect. Whenever completing a phase, the squares massively increase in size before falling back down to normal, creating a "burst". |
| checkerboard | A black-and-gray checkerboard that scrolls to the right. On every other beat, the gray squares alternately pulse between red and blue. |
| conway | A white-and-pink 32x32 grid of squares that covers the screen. This grid is randomly filled with squares on level start and runs one iteration of [Conway's Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life) on every beat. |
| hexagon | A six-segment starburst effect that alternates between rotating left and right as the level progresses. An homage to _Open Hexagon_, and in turn _Super Hexagon_. |
| munching | A ["munching squares"](https://en.wikipedia.org/wiki/Munching_square) effect running on a sine wave. Whenever completing a phase, each RGB channel is briefly set to run its own munching squares at slightly different rates, resulting in a very psychidelic effect. |
| monitor | A dim solid-color background with a scrolling scanline overlay. Uses `bg_color` to determine the background color. Whenever completing a phase, static noise will fill the screen. |
| starfield | A scrolling field of stars of varying colors that also occasionally blink on and off, modelled after a similar effect found in several early 1980s arcade games. |
| wave | A light solid-color background with two transparent waves that scroll and overlap each-other. Uses `bg_color` to determine the background color. |
| lasers | Three bright green lasers that move around the screen at slightly different rates, complete with a trailing effect. The speed of the lasers and the intensity of the trailing effect briefly speed up whenever completing a phase. |
| bigbang | A few hundred grayscale lines arranged in a circle shape that move around and create some interesting patterns, including a moire effect. |

# tile.json
`tile.json` is a file that can be included in levels that use the `tile` background effect. It specifies the frame data (frame order, X and Y coordinates, and frame size) for that level's tile image, as well as some options on how to handle the animation.

`tile.json` consists of a single array filled with objects; the first object is treated as a header, while every object after that is read top-to-bottom as frame data. The frame data format is identical to the format in [character.json](Characters#characterjson): one frame consists of an object with four integer values to specify coordinates and tile size:

```json
{"x":0, "y":0, "w":32, "h":32}
```

Below is an example of a valid `tile.json` file:

```json
[
    {"speed": 120, "scale_mode": "linear"},
    {"x":0,  "y":0,"w":16,"h":16},
    {"x":16,  "y":0,"w":16,"h":16},
    {"x":32,  "y":0,"w":16,"h":16},
    {"x":48,  "y":0,"w":16,"h":16},
    {"x":64,  "y":0,"w":16,"h":16},
    {"x":80,  "y":0,"w":16,"h":16},
    {"x":96,  "y":0,"w":16,"h":16},
    {"x":112,  "y":0,"w":16,"h":16}
]
```

## Header Parameters
## speed

**Description:** The speed that the tile animation plays at, measured in milliseconds.

**Accepted Value:** A positive number. "0" will be substituted for the length of one beat as defined by the current [level.json](level.json).

**Default Value:** 120

```json
"speed": 16
```

## scale_mode

**Description:** The scaling algorithim to use when displaying the tiles.

**Accepted Value:** A string containing either "linear" (for linear scaling) or "nearest" (for nearest-neighbor scaling).

**Default Value:** "nearest"

```json
"scale_mode": "linear"
```

## fill_screen

**Description:** When this is set to true, rather than tiling the animation, a single tile will be scaled up to fill the entire screen.

**Accepted Value:** A boolean, either `true` or `false`.

**Default Value:** `false`

```json
"fill_screen": true
```