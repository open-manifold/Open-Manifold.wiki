# Controls

Both keyboards and game controllers are natively supported by Open Manifold. Most common game controllers should work right out of the gate, and further support can be added via SDL's [gamecontrollerdb.txt](https://raw.githubusercontent.com/gabomdq/SDL_GameControllerDB/master/gamecontrollerdb.txt); place this file in the same directory as the game's executable if you want to use it.

Below is a chart showing what each key and/or button is mapped to by default. Note that the button(s) column assumes an Xbox 360-style controller layout.
<table>
<tr>
<th>Button(s)</th>
<th>Keyboard Key(s)</th>
<th>Action</th>
</tr>
<tr>
<td>D-Pad</td>
<td>Arrow Keys</td>
<td>

Navigate Menu

Move Shape
</td>
</tr>
<tr>
<td>Start</td>
<td>Return/Enter</td>
<td>

Confirm Menu Selection

Open Toolbar (in Sandbox)
</td>
</tr>
<tr>
<td>Back</td>
<td>Backspace</td>
<td>Return to Previous Menu</td>
</tr>
<tr>
<td>B</td>
<td>Z</td>
<td>

Circle

Return to Previous Menu
</td>
</tr>
<tr>
<td>X</td>
<td>X</td>
<td>

Square

Confirm Menu Selection
</td>
</tr>
<tr>
<td>Y</td>
<td>C</td>
<td>Triangle</td>
</tr>
<tr>
<td>A</td>
<td>V</td>
<td>

X-plode

Place Shape (in Sandbox)
</td>
</tr>
<tr>
<td>LB</td>
<td>A</td>
<td>Shrink Shape</td>
</tr>
<tr>
<td>RB</td>
<td>S</td>
<td>Grow Shape</td>
</tr>
</table>

# Remapping
If you find the default button layout uncomfortable, you can rebind them by going to the Options menu, then to Controller Settings. Select either **Rebind Keyboard** or **Rebind Controller** depending on your device of choice, and then Open Manifold will prompt you to remap for all 12 of the game's required inputs. You can press the Escape key if you want to skip binding or rebinding a particular input.

![Screenshot of button remapping](https://github.com/open-manifold/Open-Manifold/assets/22881403/22e7a3c0-4d0f-4d10-a64a-29366e562a64)

If you accidentally corrupt your input bindings, you can reset them in the Options menu as well with the **Reset Keyboard Binds** and **Reset Controller Binds** options. If for whatever reason you can't access either of those, as a last resort you can either delete or modify `config.json` to remove the faulty bindings, or replace them with these defaults:

```json
    "key_map": [
        "Up",
        "Down",
        "Left",
        "Right",
        "Z",
        "X",
        "C",
        "V",
        "A",
        "S",
        "Return",
        "Backspace"
    ],
    "button_map": [
        "dpup",
        "dpdown",
        "dpleft",
        "dpright",
        "b",
        "x",
        "y",
        "a",
        "leftshoulder",
        "rightshoulder",
        "start",
        "back"
    ]
```