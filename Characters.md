**Characters** are the accompanying "dancers" that appear to the left and right of the grid during gameplay. Characters are entirely optional and serve no gameplay purpose aside from aesthetics and visual feedback. However, if you're creating a level, it's recommended to create a character to add personality and flair to your level.

# File Structure

Characters come in two files: character.png, a sprite sheet file, and character.json, which defines the animation frame data of the character. Both of these files are stored in the level folder alongside [level.json](level.json). If neither file is found, the level will simply not display a character.

## character.png

character.png is an image file that contains a sprite sheet for your character. Although there are no direct color restrictions enforced by the engine, it is recommended to stick to a grayscale palette using as few distinct shades as possible for stylistic consistency.

The total resolution of the file and each pose is entirely up to the creator, but it's recommended for any given pose to not exceed 256x256 for a good balance between resolution and performance.

## character.json

character.json is a text file that contains animation frame data for the character. It consists of a single JSON array which contains a header, one nested array and ten objects:
```json
[
    {"scale_mode": "nearest"},
    {"frames":[
        {"x":0,  "y":0,"w":128,"h":128},
        {"x":128,"y":0,"w":128,"h":128},
        {"x":256,"y":0,"w":128,"h":128},
        {"x":384,"y":0,"w":128,"h":128}
    ]},
    {"x":0,  "y":128,"w":128,"h":128},
    {"x":128,"y":128,"w":128,"h":128},
    {"x":256,"y":128,"w":128,"h":128},
    {"x":384,"y":128,"w":128,"h":128},
    {"x":0,  "y":256,"w":128,"h":128},
    {"x":128,"y":256,"w":128,"h":128},
    {"x":256,"y":256,"w":128,"h":128},
    {"x":384,"y":256,"w":128,"h":128},
    {"x":0,  "y":384,"w":128,"h":128},
    {"x":128,"y":384,"w":128,"h":128}
]
```

character.json must be laid out in a fixed order. Each object (and the array) corresponds to a given pose the character can take. The order is:

- Header
- Idle
- Move Up
- Move Left
- Move Down
- Move Right
- Circle
- Square
- Triangle
- X-Plode
- Scale Up
- Scale Down

# Header
The first entry in the array is treated as a header rather than frame data. Currently, the header only contains one parameter.

## scale_mode

**Description:** The scaling algorithim to use when displaying the character.

**Accepted Value:** A string containing either "linear" (for linear scaling) or "nearest" (for nearest-neighbor scaling).

**Default Value:** "linear"

```json
"scale_mode": "linear"
```

# Frame Entry
All eleven frame entries use the same format for their frame data: an object that contains four values that define a bounding box for a given frame. The four values are the box's X and Y coordinates for the top-left corner, and the width and height of that box in pixels:

```json
{"x":0, "y":0, "w":128, "h":128}
```

The idle animation is handled slightly different than the other animation frames; rather than a single object, it is instead defined as an array named `frames` with a value containing multiple frames, even if there's only one defined:

```json
{"frames":[
    {"x":0,  "y":0,"w":128,"h":128},
    {"x":128,"y":0,"w":128,"h":128},
    {"x":256,"y":0,"w":128,"h":128},
    {"x":384,"y":0,"w":128,"h":128}
]}
```

These idle frames are cycled through on every beat, starting at the first frame entry and continuing to the last, then looping back to the top.

# Samples
Along with the included levels and the samples throughout this page, the Open Manifold repository includes an example character, located in `res/test/chartest`.