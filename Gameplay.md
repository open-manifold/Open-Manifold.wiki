# Controls

Both keyboards and game controllers are supported. Keyboard controls can be remapped by editing `config.json`; valid key values can be found [here](https://wiki.libsdl.org/SDL2/SDL_Keycode) under the "Key Name" table. Most game controllers should work right out of the box, and gamepad remapping is supported via SDL2's [gamecontrollerdb.txt](https://raw.githubusercontent.com/gabomdq/SDL_GameControllerDB/master/gamecontrollerdb.txt); place it in the same directory as the game's executable if you want to use it.

Below is a chart showing what each key and/or button is mapped to. Note that the button(s) column assumes an Xbox 360-style controller layout.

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

# How to Play

Open Manifold is a two-dimensional rhythm game where the objective is to manipulate geometric shapes to the beat of a song in order to create a drawing or "face". These shapes come in three types (circle, square, and triangle) and can be moved and scaled on a 15x15 grid. There is also a fourth "shape", known as an **X-Plode**, that acts as a stalling or no-op move.

The game alternates between two main "phases", referred to as the "**call**" and "**response**" phases respectively. In the call phase, the computer player will place a shape and move it into position. Once the shape has reached its place and the song changes into the second measure, the response phase begins and the player is given control. The player must place their own shape and move it into the correct position in order to progress. How exactly they do this is up to them; they can choose to copy the CPU player's movements verbatim, expand upon the CPU's movements and fill in blank gaps, or simply take their own route altogether.

The player also has a life meter; this meter starts at 100%, and if a shape isn't moved to the right spot in time, a 25% life penalty is given. When the life meter drops to 0%, the level will be failed and the game will end. Life can be replenished by correctly positioning shapes; each matched shape gives 5% life.

## Scoring

Once a shape is successfully place, the player will receive points based on their movements relative to the CPU. For every move that maches the CPU (aside from standing still), they will be awarded 100 points; for every _additional_ move done by the player, they will be awarded 50 points (25 if said new move is an X-plode). This value also gets multiplied by a combo amount that increases by 1 for each successive shape placed. Missing a shape drops the combo count back to zero.

# Sandbox Mode

Sandbox Mode is a mode that removes the rhythm aspects and allows a player to freely design their own faces at their leisure. Pressing the X-plode button in this mode will place a shape on the grid.

By pressing the Start button, you can access a toolbar that can be used to further edit your creations. The toolbar can be used to do things such as change the color of the current shape, shuffle the colors and types of every shape that's already been placed, and export your creations as a JSON file.