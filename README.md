# The Impostor's Diary

A 2D top-down psychological horror and mystery game. Explore the abandoned Ashbourne mansion, question a diary that writes back, and work out what has been pretending to be Clara Ashbourne for thirty-five years.

> Find the diary. Do not believe everything it tells you.

![Title screen](screenshots/title.png)

## Play

**Play online:** `https://YOUR-USERNAME.github.io/the-impostors-diary/`
(this link works once GitHub Pages is switched on; see below)

**Play offline:** download the repository and double-click `index.html`. It runs in any modern browser. Without internet the handwriting fonts fall back to system fonts, but everything else works.

Best with headphones, in the dark.

## Controls

| Key | Action |
|---|---|
| W A S D / arrow keys | Walk |
| Mouse | Aim the torch |
| Shift | Hurry (louder footsteps) |
| E / Space / click | Examine things and open doors |
| Q / Tab | Open or close the diary |
| Esc | Pause and settings |

## How it plays

- **5 chapters**, about 20–30 minutes each, and **4 endings**.
- **The diary talks back.** Ask it questions and it answers in ink that writes itself. It remembers everything you ask.
- **Watch the handwriting.** It changes between Clara, Edward, Eleanor, Adrian and something else entirely.
- **Catch its lies.** When the diary says something you can check, it goes in *Its claims*. Pair a claim with the evidence that disproves it and **Confront** it. Expose all 5 lies to reach the true ending.
- **Composure** falls when you're frightened or wrong. At zero you black out and wake in the foyer. There is no combat and no death.
- **Adaptive difficulty.** Struggle and the house grows gentler, and the diary's hints become honest. Play well and it grows darker, and the hints start to lie.
- **Reduce jumpscares** is in Settings if you'd prefer a flicker to a face.

![The foyer by torchlight](screenshots/foyer.png)
![Confronting the diary](screenshots/diary.png)

## Host it on GitHub Pages

1. Create a new public repository on GitHub named `the-impostors-diary`.
2. Upload every file in this folder, keeping `screenshots/` as a folder. Either drag them onto the repository page (**Add file → Upload files**) or use git:
   ```bash
   git init
   git add .
   git commit -m "The Impostor's Diary"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/the-impostors-diary.git
   git push -u origin main
   ```
3. On GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then click **Save**.
5. Wait a minute or two, then refresh the Pages settings. Your link appears at the top: `https://YOUR-USERNAME.github.io/the-impostors-diary/`.
6. Replace `YOUR-USERNAME` in this README with your GitHub username so the link works.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire game: graphics, lighting, audio, story, puzzles and saving, in one self-contained file |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without processing them through Jekyll |
| `README.md` | This page |
| `screenshots/` | Images shown in this README (not needed to run the game) |

## Technical notes

- Plain HTML5 Canvas and JavaScript. There are no frameworks, no build step and no dependencies.
- All art is drawn by code, and all sound is synthesised live with the Web Audio API. The game uses no image or audio files.
- The only outside resource is Google Fonts, used for the handwriting.
- Progress saves automatically to the browser's `localStorage`. Saves are per browser and per device.
- The tested target is a desktop browser with a keyboard and mouse.

## Credits

Game design based on *The Impostor's Diary* project specification.
Fonts: Cinzel, IM Fell English, Homemade Apple, Reenie Beanie, Special Elite, Pinyon Script and Libre Baskerville, all from Google Fonts under the SIL Open Font License.
