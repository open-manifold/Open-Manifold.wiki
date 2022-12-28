Code contributions are very much welcome and appreciated! If you're looking for specific things that could need improvement or new features to implement, check [the issues page](https://github.com/open-manifold/Open-Manifold/issues).

# Style Guidelines

- Use **four spaces** instead of tabs. Most text editors have hotkeys or menu items to convert tabs to spaces.
- Function and variable names should be in **snake_case**, rather than hyphen-case or CamelCase. (exceptions can be made for certain situations, such as [supporting the legacy `bgColor` property](level.json#bg_color)).
- Writing in [OTBS/K&R style](https://en.wikipedia.org/wiki/Indentation_style) is preferred.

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