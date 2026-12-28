# THE WITCH MAZE

A browser-playable survival horror game made with HTML Canvas and JavaScript. It uses the witch image at `assets/witch.webp` and the laugh recording at `assets/witch-laugh.mp3`.

## Play locally
1. Extract the ZIP.
2. Keep `index.html` and the `assets` folder together.
3. Double-click `index.html` to open it in a modern browser.

## Publish with GitHub Pages
1. Sign in to GitHub and create a new **public** repository, e.g. `the-witch-maze`.
2. Upload `index.html`, the `assets` folder, and this `README.md` to the repository root. Do not upload the ZIP itself as the only file.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then click **Save**.
6. Wait for the Pages deployment to finish. Your game URL will look like:
   `https://YOUR-USERNAME.github.io/the-witch-maze/`

## Controls
- W / A / S / D or arrow keys: move
- Shift: sprint (but she can still catch you)
- On touch screens: use the on-screen directional buttons

## Gameplay
- Find the glowing green exit at the far end of the randomly generated maze.
- The witch uses a grid pathfinder to hunt you.
- Her laugh plays when she gets close; use **Test the Witch's Laugh** on the title screen to check audio.
- If she catches you, you lose. Reach the exit to escape.
- Click **Enter the Maze** to start; the game needs a click to enable browser audio.

## Customising
- Replace `assets/witch.webp` with another image, keeping the same filename.
- Maze dimensions, player speed, witch speed, and laugh timing can be changed near the top of the JavaScript in `index.html` (search for `makeMaze`, `player.speed`, `witch.speed`, and `lastLaugh`).

No build tools, packages, API keys, or external libraries are required.
