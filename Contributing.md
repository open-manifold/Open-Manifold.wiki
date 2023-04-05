Code contributions are very much welcome and appreciated! If you're looking for specific things that could need improvement or new features to implement, check [the issues page](https://github.com/open-manifold/Open-Manifold/issues).

# Style Guidelines

- Use Unix-style LF line endings, not Windows-style CRLF or Mac-style CR. This is usually the case by default with most code editors.
- Use **four spaces** instead of tabs. Most text editors have hotkeys or menu items to convert tabs to spaces.
- Function and variable names should be in **snake_case**, rather than hyphen-case or CamelCase. (exceptions can be made for certain situations, such as [supporting the legacy `bgColor` property](level.json#bg_color) or substituting underscores with hyphens if they cannot be used for whatever reason).
- [OTBS/K&R indentation style](https://en.wikipedia.org/wiki/Indentation_style) is generally preferred.

A dummy example of this formatting in action has been provided below:

```cpp
// include order should be: standard libs, external libs, headers
// separated by linebreaks for clarity
#include <cstdlib>
#include <string>

#include <SDL2/SDL.h>
#include <nlohmann/json.hpp>

#include "graphics.h"

int example(bool foo) {
    // brief explanation of what function does, if not self-evident
    // ----------------------------------------------------------
    // foo: if needed, list parameter details

    while (x == y) {
        do_something();

        if (!foo) {
            int bar;
            bar = call(0x08675309, "Jenny");

            switch(bar) {
                case 0:
                    printf("Truth!");
                    break;

                case 1:
                    printf("Dare!");
                    break;

                default:
                    break;
            }
        } else {
            do_something_else(x, y);
        }
    }

    return 0;
}
```

# Naming Commits
Open Manifold's commit naming convention is not particularly rigid at the moment due to the project's small size. Some conventions have arisen, though:

- Changes made to background effects are labelled with the prefix `[BGFX]`
- Changes made to test files are labelled with the prefix `[Test]`; some previous commits tried to give each test file their own label such as `[BG-TEST]` and `[CHAR-TEST]`
- Changes made to release assets (included level data, music, sounds, etc.) are labelled with the prefix `[Release]`
- Changes made to code that is *only* active with the debug flag (`-d`) are labelled with the prefix `[Debug]`
- Changes made to Github services such as Actions are labelled with the prefix `[GH-Actions]`
  - For changes that only affect a specific platform, `[GH-Actions-platform]` should be used instead; for example, changes to how Windows builds are made are labelled `[GH-Actions-win64]`
- When bumping version numbers, the commit should be named `Bump version to #.#.#`. Commits of this nature should also include a freshly-built `icon.res` with this version number, not just an edit of `version.h`.

# Other Notes
This section contains various notes about Open Manifold's code as it stands as of April 2023. These notes may be useful to newcomers to the project.

- The codebase is *technically* C++, but is overwhelmingly written using C-style conventions rather than C++-style ones; the C++ portions are mostly used for convenience with handling things like strings, certain data structures, and filesystems. This means C++ features are kept to a bare minimum; for example, there are no classes, templates or objects of any kind, and for the most part C-style `printf`s are used rather than `cout <<` unless absolutely necessary (such as when outputting JSON data).
- Open Manifold is currently single-threaded - the function `main()` calls reading inputs, running logic, rendering a frame, and then pausing until it's time to do the next one, in that order.
- Many portions of code are not very granularly split off into their own files right now due to lack of foresight. `graphics.cpp` contains just about every function that render things to the screen (including every background effect), `character.cpp` specifically contains logic for handling characters and their states, `options.cpp` contains code related to the options menu, and `main.cpp` contains pretty much everything else from timing to string manipulation to file reading and writing.
- Some calls in the code are related to debug mode (`-d`). These calls and functions are not explicitly documented on the wiki or in code comments as they may change at any time for any reason, but this isn't a hard rule! (hence the above-mentioned `[Debug]` prefix for commits that only modify things related to it)
- File paths assume Unix-style directory paths (forward slashes and case-sensitivity, e.g. `C:/Open-Manifold/assets/levels/Example/level.json`). Windows builds generally accept mixed slashes just fine, though.