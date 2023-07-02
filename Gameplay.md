# How to Play

Open Manifold is a two-dimensional rhythm game where the objective is to manipulate geometric shapes to the beat of a song in order to create a drawing or "face". These shapes come in three types (circle, square, and triangle) and can be moved and scaled on a 15x15 grid. There is also a fourth "shape", known as an **X-Plode**, that acts as a stalling or no-op move.

![Screenshot of gameplay with annotation for game elements](https://github.com/open-manifold/Open-Manifold/assets/22881403/6c8c67a4-7a1a-4e2b-9a8b-7abbae3efa56)
- ①: The grid.
- ②: The face; your currently placed shapes.
- ③: The current shape being controlled.
- ④: The health bar.
- ⑤: The score.

The game alternates between two main "phases". In the first phase, the computer player will place a shape and move it into position. Once the shape has reached its place and the song changes into the second measure, the second phase begins and the player is given control. The player must place their own shape and move it into the correct position in order to progress. How exactly they do this is up to them; they can choose to copy the CPU player's movements verbatim, expand upon the CPU's movements and fill in blank gaps, or simply take their own route altogether.

The player also has a life meter; this meter starts at 100%, and if a shape isn't moved to the right spot in time, a 25% life penalty is given. When the life meter drops to 0%, the level will be failed and the game will end. Life can be replenished by correctly placing shapes; each shape rewards you with 5%.

## Scoring

Once a shape is successfully placed, the player will receive points based on their movements relative to the CPU. For every move that maches the CPU (aside from standing still), they will be awarded 100 points; for every _additional_ move done by the player, they will be awarded 50 points (25 if said new move is an X-plode). 

This value also gets multiplied by a combo amount that increases by 1 for each successive shape placed. Missing a shape drops the combo count back to zero.

# Sandbox Mode

Sandbox Mode is a mode that removes the rhythm aspects and allows a player to freely design their own faces at their leisure. Pressing the X-plode button in this mode will place a shape on the grid.

By pressing the Start button, you can access a toolbar that can be used to further edit your creations. The toolbar can be used to do things such as change the color of the current shape, shuffle the colors and types of every shape that's already been placed, and export your creations as a JSON file.