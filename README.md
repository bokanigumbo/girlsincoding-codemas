# 🎄 CODEmas.exe

**12 Days of Christmas Coding | Girls in Tech Liverpool**

Welcome to CODEmas! Our little festive coding advent calendar, created for Girls in Tech Liverpool.

We've put together 12 days of coding challenges to help you practise your programming skills, learn something new and have a bit of festive fun along the way.

## How does it work?

- A new Christmas stocking unlocks each day.
- Click on an unlocked stocking to reveal your coding challenge.
- The challenges gradually increase in difficulty.
- Work through them at your own pace and keep track of your progress.

Don't worry if you're new to coding! The idea is to challenge yourself, not to get everything right on your first attempt.

## Play CODEmas

👉 [Open the CODEmas advent calendar](https://bokanigumbo.github.io/girlsincoding-codemas/)

## About the project

CODEmas combines Christmas, coding and a little bit of Girls in Tech sparkle.

The website features an interactive advent calendar, an animated Christmas tree made entirely from coding characters, festive animations and challenge progress tracking.

## Running the project locally

If you'd like to explore the code or contribute to the project:

1. Clone or download this repository.

   ```bash
   git clone https://github.com/bokanigumbo/girlsincoding-codemas.git
   ```

2. Open the project folder.

   ```bash
   cd girlsincoding-codemas
   ```

3. Start a simple local web server. CODEmas is plain HTML, CSS and JavaScript, so there's nothing to install and no build step. If you have Python installed:

   ```bash
   python3 -m http.server 8000
   ```

4. Open <http://localhost:8000> in your browser.

You can also just double-click `index.html`, but a local server is more reliable. You'll need an internet connection for the fonts.

### Handy testing tricks

The stockings unlock for real in December, but you can try things out early by adding these to the end of the address:

- `?preview=5` pretends it's 5 December, so days 1 to 5 are unlocked.
- `?done=1,2` shows days 1 and 2 as completed.
- You can combine them: `?preview=5&done=1,2`

### Where things live

- `index.html` holds the page, the styles and all of the scripts.
- `assets/` holds the pink and white stocking images.
- `vendor/three.min.js` is Three.js, which draws the animated code tree.

Each day unlocks at 05:00 UTC on its date in December, the same time Advent of Code releases its puzzle. Completed days are saved in your own browser, so no account is needed.

## Hosting

This project is designed to be hosted using GitHub Pages, so everyone can access it directly through their browser.

To publish it: in the repository go to **Settings → Pages**, set **Source** to **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then save. After a minute or two the site appears at the link above. There's no build step, so no GitHub Actions workflow is needed.

## Contributing

Have an idea for a coding challenge, spotted a bug or want to improve something? Feel free to open an issue or get in touch with the Girls in Tech committee.

## Credits

All 12 challenges are provided by [Advent of Code](https://adventofcode.com/2026). Please [support them](https://adventofcode.com/2026/support).

Happy coding and Merry Christmas! ♡

Made with love by Girls in Tech Liverpool.
