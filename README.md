# CODEmas.exe

A Christmas coding advent calendar for the University of Liverpool Girls in Tech society. Twelve stockings hang around an animated tree made of code characters. Each stocking unlocks one daily challenge from Advent of Code.

## Run it locally

The site is plain HTML, CSS and JavaScript, so there is nothing to install or build.

Open `index.html` in a browser to try it. A local server is a little more reliable, so from this folder run:

```
python3 -m http.server 8000
```

Then go to http://localhost:8000.

You need an internet connection for the Google Fonts. Three.js is included in `vendor/`, so the 3D tree works without any CDN.

## How it works

- Day N unlocks on N December 2026 at 05:00 UTC, the same time Advent of Code releases puzzles.
- A locked stocking shows a "not unlocked yet" message. An unlocked one opens that day's puzzle at adventofcode.com in a new tab.
- Completed days are saved in the browser's localStorage under `codemas.done`, and the counter at the bottom updates.

## Testing without waiting for December

Add these to the address:

- `?preview=5` pretends it is 5 December, so days 1 to 5 are unlocked.
- `?done=1,2` marks days 1 and 2 as completed.
- They combine, for example `index.html?preview=5&done=1,2`.

## Adding the Discord link

Open `index.html` and find `DISCORD_URL`. Paste the invite link between the quotes. The "Join on Discord" button stays hidden until it is set.

## Files

- `index.html` holds the page, styles and all of the scripts.
- `assets/` holds the pink and white stocking images, which are transparent WebP files.
- `vendor/three.min.js` is Three.js r128, used for the animated tree.

## Deploying on GitHub Pages

Push the folder to a repository, then turn on Pages in the repository settings and choose the main branch. All paths are relative, so it works from a project subpath.

## Credits

All 12 challenges are provided by [Advent of Code](https://adventofcode.com/2026). Please [support them](https://adventofcode.com/2026/support).
