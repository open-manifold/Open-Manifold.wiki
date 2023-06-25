**Playlists** are a way of organizing levels in an arbitrary order. This can be useful if you have several levels you want to distribute in a pack, but don't want to use non-intuitive folder names to "force" a certain order.

A playlist file consists of a single JSON file, located in the `assets/levels` directory. You can have multiple playlist JSON files, each of which corresponds to a single playlist.

The content of the file must consist of an array with two objects. The first object is a header and must contain `name`, which is the name of the playlist. The second object must contain an array named `levels`, and then within that array, strings that correspond to the folder names of your levels.

The levels listed in this playlist file get indexed in the order as specified by the file. Levels can only belong to a single playlist on a first-come-first-serve basis; in other words, if `playlist_A.json` and `playlist_B.json` both index the same level, then `playlist_A.json` will take precedence and that level will be skipped in `playlist_B` when scrolling through the level select screen.

A complete example of a playlist file is below:
```json
[
    {"name": "My Mixtape"},
    {"levels": [
        "One More Time",
        "Blue Monday",
        "Rainbow Tylenol",
        "Invaders Must Die",
        "Under Attack"
    ]}
]
```