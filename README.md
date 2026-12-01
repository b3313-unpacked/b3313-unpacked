# B3313 Unpacked

An interactive map, router and star checklist for **B3313 Unabandoned**.

- **Explore** the castle room by room. Every door, pipe, painting and hole is shown on a drawing of the room. Click one to go through it. Under each drawing you can make the icons smaller or fade them out to see the room better.
- **Star list:** every star and the four cap switches, with checkmarks saved in your browser. Search by name or course, or filter by color.
- **Room select:** every room as its drawing. Search by name, type how many ways out you can see, and add rooms or courses it connects to. The list narrows down until you recognize your room.
- **Route:** pick a room or course and get step-by-step directions, with each next exit highlighted. If you take a different exit, the route recalculates from wherever you end up.
- **Fast travel:** the button in the bottom-right corner. Tell it where you landed and the map jumps there, rerouting if you're following a route:
  - **A / E, B or C** for the Beta Lobby that fast travel dropped you in. Each one shows its door numbers, left to right as you face them. A and E look identical, and so do their courses apart from small details, so A / E asks which of the two you think you're in.
  - **Plexal Lobby (Died)** for where most deaths take you.
  - **Plexal Upstairs (Red Star)** for where most red stars take you.

The star counts match the game: 444 yellow, 13 red and 13 green, for 470 in total. Parallel Launcher shows 471, because it counts the star shared by Desert Maze and Sunken Castle twice. The Holy Yellow Switch Palace star is listed as a bonus and isn't counted in the totals.

Your checkmarks are saved in your own browser on your own device. To move them to another browser, use **Back up or restore progress** in the star list.

This is a fan-made guide. It is not affiliated with Nintendo or with the developers of B3313.

---

## For the map maker: logging

Logging happens in Chrome or Edge, which can save straight into your copy of this repo.

1. Open the site with `?log` at the end of the address, for example `https://b3313-unpacked.github.io/?log`.
2. Press **Open my repo folder** at the top and choose your local copy of this repo. Allow Chrome to edit files there. From now on every edit saves into `data/` automatically, and pictures you load go into `assets/`.
3. Press **Log this room**, then for each room:
   - Load its black outline drawing and pick a fill color.
   - Click **Add exit** and click the drawing where each way out is. Describe it, pick its type, and set where it leads. Leave **Leads to** as *Not set yet* for exits you haven't been through.
   - Tick **Two-way** when going back through it brings you right back. The return exit is created on the other side for you. If two exits lead back to the same door, pick that door under **You come out at**.
   - Use **Add stars from the star list** to place the stars that are in this room, and mark any cap switches that are here.
   - Press **Go through** to move on and keep logging.
4. To fix exits that lead into a room, open that room and use its **Ways in** card. It lists every exit elsewhere that leads there, and you can change where each one goes.
5. Made a room by mistake? Delete it from the top of its **This room** card, or from its card in **Room select**.
6. Check the **Data check** tab. It lists everything unfinished: exits with no destination, return exits that still need placing, unplaced stars, drawings with gaps, and so on.
7. Commit and push. The live site updates a minute or two later.

The next time you open `?log`, Chrome may ask you to reconnect to the folder. Click the button at the top. If something goes wrong before an edit is saved, the site keeps a backup in your browser and offers to restore it.

### Drawings

Draw each room as a **black outline** on a white or see-through background, in any paint program. The site fills the inside with the room's fill color, trims off empty space around the drawing, and fits every room into the same size of box. The outline must be fully closed, or the fill leaks out. Multi-floor rooms can be several closed shapes in one drawing; add labels like "1st floor" in the editor.

### Exit types

Every exit is one of these: **Door**, **Double door**, **Locked door**, **Pipe**, **Hole**, **Deadly dead end** or **Other** (anything else, like a painting or a warp).

- **Deadly dead end:** a way in that gets you killed. Routes never use it. You can note the room you die in and where you respawn.
- **Sometimes leads somewhere else:** any exit can have a usual destination plus other possible ones, each with a note on when, like "at night." Each one can be two-way too. Routes rely on the usual destination, and only use the others when there's no other way.

### Exit pictures

Put your exit pictures in `assets/art/`. You can drop them in with File Explorer: while logging, the site checks the folder whenever you switch back to the browser, adds new pictures to its list, and drops pictures whose files you deleted. The list lives in `data/map.json`, so commit that file along with the pictures.

Each exit type has a default picture. To change it, pick a picture on any exit of that type and press **Use this picture for every …**. To give one exit its own picture, just pick it on that exit.

### Stars

- A star that appears in two star-list groups can be placed once for each, like the one shared by Desert Maze and Sunken Castle. It's still one star with one checkmark.
- Tick **Bonus star** on a star to keep it in the list but leave it out of every total.

### Fast travel

In logging mode, the fast travel menu has an **Edit** button. Change each option's label, door numbers and room (give an option two rooms when they look identical), and edit the common warps and their notes. Your changes save into `data/map.json`.

---

## How the data is stored

- `data/map.json` holds the rooms and courses (`places`), their exits, the exit pictures (`art`, `typeArt`), and the fast travel menu (`fastTravel`, `warps`).
  - Every exit is written from the place you are standing in.
  - A two-way connection is two exits that name each other in `pair`. A "sometimes" destination (`alts`) can have its own `pair` too.
  - `x` and `y` are positions on the room's drawing, from 0 to 1.
- `data/stars.json` holds the four cap switches and every star, one per line. A switch can be in several `places`; routes go to the nearest.
  Each star has its group (`course`) as shown in Parallel Launcher, its `color`, a `name`, the `place` it's been logged in, and its location in the save file (`save`). The `id` is that save location, so ids never change, and nobody's checkmarks are lost when stars are renamed or moved.
- Your star checkmarks are not in this repo. They live in each visitor's browser, and the star list can back them up and restore them.

## Credits

- **Map data:** every room drawing, exit, connection and star placement was logged by hand from my own playthroughs. Clarifications and confirmations on this data were given via the [wiki](https://b3313.fandom.com/wiki/B3313_Wiki) and [Frostmitch's map](https://b3313.fandom.com/wiki/User_blog:Frostmitch/B3313_Unabandoned_A2:_The_Internal_Plexus_Diagram).
- **Site code:** written with help from Claude, an AI assistant made by Anthropic.
- **Testing:** thanks to SimpleFlips, whose B3313 streams got me into the hack. I followed his 100% run start to finish against the map and fixed everything it turned up. He isn't involved with this project.
- **Star list:** converted from the B3313 star layout for Parallel Launcher. Credit to its author.
- B3313 and B3313 Unabandoned belong to their developers.
- Super Mario 64 is a trademark of Nintendo.