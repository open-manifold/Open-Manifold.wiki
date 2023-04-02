**level.json** is the main component of an Open Manifold level. The file is written using standard [JSON syntax](https://www.json.org/) and defines the level's name and authors, timing information, and all of the shape and sequence data. The formatting of level.json was adapted from a web tool named [Sato Shapes](https://superfromnd.gitlab.io/satoshapes/), albeit with several additions.

A level.json consists of two main parts: a **header** and **shapes**. Both parts are represented as objects in an array, with different key/value pairs to define the data within. The first object in the array is assumed to be a header, while any object afterwars is treated as a shape. Below is an example of a properly-formatted level.json file:

```json
[
    {"name": "Example", "bpm": 120, "bg_color": 15, "background_effect": "none"},
    {"shape": 0,"color": 0, "x": 7, "y": 7, "scale": 7, "sequence": "Z.SSS.S.A.S.S.S."},
    {"shape": 0,"color": 15,"x": 3, "y": 6, "scale": 2, "sequence": "Z...S.U.L.L.L.L."},
    {"shape": 0,"color": 15,"x": 11,"y": 6, "scale": 2, "sequence": "Z...S.U.R.R.R.R."},
    {"shape": 0,"color": 15,"x": 7, "y": 10,"scale": 3, "sequence": "Z...S...S.D.D.D."},
    {"shape": 0,"color": 0, "x": 7, "y": 9, "scale": 3, "sequence": "Z...S.S.SSAAD.D."}
]
```

Note that all parameters listed on this page are **case-sensitive**, i.e. `background_effect` is accepted, but `Background_Effect` is not.

# Header

The header defines information about the level, including authors, timing information, and certain visual effects. The first object in the JSON file is always assumed to be a header.

## name

**Description:** The name of the level.

**Accepted Value:** Any text string.

**Default Value:** "Untitled"

```json
"name": "Lightworks"
```

## genre

**Description:** The music genre of the level's song.

**Accepted Value:** Any text string.

**Default Value:** "Unknown"

```json
"genre": "Bossa Nova"
```

## level_author

**Description:** The creator of the level.

**Accepted Value:** Any text string.

**Default Value:** "Anonymous"

```json
"level_author": "Jez S."
```

## song_author

**Description:** The composer of the level's song.

**Accepted Value:** Any text string.

**Default Value:** "Anonymous"

```json
"song_author": "Tim F."
```

## bpm

**Description:** The beats-per-minute (BPM) of the level's song.

**Accepted Value:** A positive non-zero number.

**Default Value:** 120

```json
"bpm": 95
```

## offset

**Description:** The number of beats to wait in the intro of a level before starting gameplay.

**Accepted Value:** A positive non-zero number.

**Default Value:** (`time_signature_top` x `time_signature_bottom`) x 2. (32)

```json
"offset": 16
```

## time_signature_top

**Description:** <span dir="">The number of bars a sequence lasts; this should be the top-half of the time signature for the level’s song.</span>

**Accepted Value:** A positive non-zero number.

**Default Value:** 4

```json
"time_signature_top": 4
```

## time_signature_bottom

**Description:** <span dir="">The number of beats in one bar as defined by `time_signature_top`; this should be the bottom-half of the time signature for the level’s song. In-game, beats get divided into two sub-beats, effectively doubling this number.</span>

**Accepted Value:** A positive non-zero number.

**Default Value:** 4

```json
"time_signature_bottom": 4
```

## bg_color

**Description:** The color used by the background of the grid, as specified by `color_table` (see below). This parameter also applies to the appearance of some background effects.

**Note:** `bgColor` is also accepted as a name for this parameter, but this has been deprecated. Use `bg_color` instead.

**Accepted Value:** A positive number between 0 and 15. Values above 15 are rolled over.

**Default Value:** 15

```json
"bg_color": 8
```

## background_effect

**Description:** The background effect that a level uses. See [Background Effect](Background%20Effect) for more info.

**Accepted Value:** A text string containing one of the background effect IDs; see the above page.

**Default Value:** "none" (no background effect)

```json
"background_effect": "monitor"
```

## color_table

**Description:** <span dir="">A color palette to be used by both shapes and the background. This is an array that can contain up to sixteen colors, represented in hex-code format in either three-digit or six-digit form (such as “#123456” and “#abc”).</span>

**Accepted Value:** An array containing up to 16 text strings, which themselves contain hex-colors. Invalid strings are replaced with a magenta color (#F0F). Arrays with less than 16 strings are padded with the default values.

**Default Value:** A version of the <span dir="">the </span>[CGA 16-color palette](https://en.wikipedia.org/wiki/Color_Graphics_Adapter#Color_palette).

```json
"color_table": [
    "#FFF",
    "#00F",
    "#0F0",
    "#0FF",
    "#F00",
    "#F0F",
    "#F60",
    "#AAA",
    "#666",
    "#66F",
    "#6F6",
    "#6FF",
    "#F66",
    "#F6F",
    "#FF2",
    "#000"
]
```

## comment

**Description:** A comment or note from the level author. This parameter is explicitly ignored by the game and has zero effect on level behavior. This is useful for those editing level files manually, being provided as a standard way of marking specific shapes with notes.

**Accepted Value:** A string.

**Default Value:** N/A

```json
"comment": "Hello, World!"
```

# Shapes

After the header, every following object is interpreted as being a **shape**. A shape contains the type of shape, its properties such as position and size, and some data that tells the game what to do with the shape during gameplay.

## shape

**Description:** The type of shape to draw. Can be either a circle (0), a square (1), or a triangle (2).

**Accepted Value:** A positive number that is either 0, 1, or 2.

**Default Value:** 0

```json
"shape": 1
```

## x, y

**Description:** Two parameters that define the X and Y coordinates of the shape. Coordinates start in the top-left (0, 0) and make their way downwards to (14, 14).

**Accepted Value:** A positive number between 0 and 14. Other values may technically be accepted, but make the level impossible to complete.

**Default Value:** 7 for both; in other words, the center of the grid.

```json
"x": 7,
"y": 2
```

## scale

**Description:** The size of the shape. The shape's size will always grow and shrink from its center point and stretch in all directions to the edges of the squares in the grid; in other words, a value of <span dir="">1 means a shape fills 1 grid square, a 2 means a shape fills a 3x3 area of grid squares, a 3 fills a 5x5 area of grid squares, and so on.</span>

Note that Open Manifold does not necessarily require a scale value to be such that the entire shape is visible when taking its `x, y` values into account; e.g. a (14, 14) shape can _also_ have a high scale value; the portions of the shape that go beyond the grid's borders are cut off.

**Accepted Value:** A positive number between 1 and 8. Other values may technically be accepted, but make the level impossible to complete.

**Default Value:** 1

```json
"scale": 3
```

## color

**Description:** <span dir="">The color of the shape; more specifically, an index of the color as specified by the </span>`color_table`<span dir=""> parameter in the header. </span>If the value is set to 16, the color is instead treated as an eraser, deleting anything within the shape's region.

**Accepted Value:** A positive number between 0 and 16. Values above 16 get displayed as white, ignoring `color_table` altogether.

**Default Value:** 0

```json
"color": 5
```

## sequence

**Description:** <span dir="">The sequence that the CPU inputs to manipulate the shape. This is a string that must be the length of (</span>`time_signature_top`<span dir=""> \* </span>`time_signature_bottom`<span dir="">) as defined in the header, and contains a series of characters that represent inputs. </span>These characters are read on every individual beat, almost like a bytecode.

The valid characters that can be in a sequence are: **UDLR**<span dir=""> for Up, Down, Left and Right, </span>**Z**<span dir=""> for circle, </span>**X**<span dir=""> for Square, </span>**C**<span dir=""> for Triangle, </span>**V**<span dir=""> for an X-plode, </span>**S**<span dir=""> for increasing scale, </span>**A**<span dir=""> for decreasing scale, and </span>**.**<span dir=""> (a period) for a blank/“do nothing”.</span>

**Accepted Value:** A text string that contains <span dir="">(</span>`time_signature_top`<span dir=""> \* </span>`time_signature_bottom`<span dir="">)</span>-number of characters. The string must consist of a combination of the characters `UDLRZXCVSA.`.

**Default Value:** The engine will generate a direct-path sequence of inputs depending on the shape's other data, and then pad the remainder with periods.

```json
"sequence": "X.V.C.V.UUU.UVU."
```

## song_step

**Description:** How far the song should progress when a shape is successfully placed by the player, represented in beats. This value gets added (or subtracted) to the _loop start point_ of the song. This is intended to be used to make a level's soundtrack "grow" as the level progresses, similar to games like _Lumines_.

**Accepted Value:** An integer number. Positive to move forwards in the song, negative to move backwards, and 0 to keep it in place.

**Default Value:** (`time_signature_top` x `time_signature_bottom`) x 2. (32; effectively constant playback)

```json
"song_step": 32
```

## auto_shapes

**Description:** Additional shapes to place whenever a shape is successfully placed by the player. This is an array that contains extra shapes, with the limitation that they can only contain `scale`, `x, y`, `scale`, and `color` properties (you cannot nest `auto_shapes` within another `auto_shapes`, for example.)

This parameter is intended to replicate the functionality of "auto" sequences in _Rhythm 'n' Face_ that duplicate and place large numbers of similar or repetitive shapes. This is useful for making a level with a detailed face without it becoming unreasonably long.

**Accepted Value:** An array containing shape objects, with `scale`, `x, y`, `scale`, and `color` properties.

**Default Value:** None.

```json
"auto_shapes": [
    {
        "shape": 2,
        "color": 3,
        "x": 0,
        "y": 7,
        "scale": 1
    },
    {
        "shape": 2,
        "color": 5,
        "x": 14,
        "y": 7,
        "scale": 1
    }
]
```

# Samples

Along with the included levels and the sample at the top of this page, the repository includes a few more example level.json files to test and demonstrate the format. These files can be found in the directory `res/test/shapetest`. The samples include:

* **alignment.json**: Contains all three shapes that span the entire 15x15 grid. Used for testing graphic renders, namely alignment to the grid.
* **circles.json, squares.json, triangles.json**: Three files that test scaling all three types of shapes.
* **colors.json**: A file that uses all 16 colors. Useful for testing color tables, or as a catch-all test file.
* **erase.json**: Contains a figure made using extensive use of the erase color.
* **autoshapes.json**: Contains an example of `auto_shapes`.