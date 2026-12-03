# Nest Alphabet

A nest of sticks that moves with birdsong. Type a letter: the nest freezes, the letter is found among the sticks, and those sticks are pulled out and filed on the specimen plate with the moment in the recording they came from.

## Use it
- **Sound:** *Play* (built-in birdsong until you load a recording), *Load audio* (or drag an mp3/wav onto the page), or *Live mic* for real birds.
- **Type A–Z** after clicking the page once. Backspace undoes; Space separates words.
- **Snap:** how far the found sticks are straightened toward the letter (100% = clean letter, low = raw nest).
- **Sticks:** how dense the nest is.
- **Save SVG / Save PNG:** exports the extracted letters (vector, or a transparent 3× PNG) for slides and print.

What the sound does: loudness → the sticks jitter; each chirp → a few sticks get re-woven somewhere new; rising or falling pitch → the nest twists.

## Run it on your computer
Double-click `index.html`. Play, audio files and export all work.
The live mic may be blocked on a double-clicked file. If so, run a tiny local server in this folder:

    python3 -m http.server 8000

then open http://localhost:8000

## Put it on GitHub Pages (no command line needed)
1. Go to https://github.com/new, name the repo (this one is `4053FinalB`), make it Public, and create it.
2. On the empty repo page, click **uploading an existing file**, drag in `index.html`, `README.md` and `.nojekyll`, and commit.
   (`.nojekyll` is hidden on some systems. It's optional; skip it if you can't see it.)
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. After a minute or two the site is live at `https://joshua-rc.github.io/4053FinalB/`.
   The live mic works there because Pages uses https.

To update it later, upload the new `index.html` to the repo again (it replaces the old one).

## Where to edit (all in index.html)
- `ALPHA`: the stick alphabet. Each letter is a list of `[x1, y1, x2, y2]` sticks in a box 1 wide by 1.4 tall (y points down).
- `moveNest`: how the birdsong moves the nest.
- `findLetter`: the search that finds a letter in the nest.
- `BARK`: the stick colors. `twigPoly` / `drawTwig`: how a twig is drawn.
- `T_FADE`, `T_MOVE`, `T_HOLD`, `T_FLY`: the extraction animation timing (milliseconds).

## Song Nest (prototype)
`song-nest/index.html` is a second version, live at https://joshua-rc.github.io/4053FinalB/song-nest/.
The nest starts empty and the bird builds it: each gesture of song (a note, a chip, one side of a warble) adds one stick.
- length = how long the gesture lasted, compared with this bird's other sounds
- angle = how fast the pitch slid, compared with this bird's other slides (steady notes always lie flat; its steepest sweeps stand up)
- thickness = loudness, colour = pitch (low notes dark, high notes pale), bend and side shoots = trill
Typing a letter uses up the sticks it's made from. A stick can be broken shorter to fit a stroke, and the offcut goes back in the nest.
Strokes the nest couldn't supply are drawn as dotted lines.

- **Whole song** reads an entire recording at once (or 40 s of demo song if no file is loaded) and builds its full nest in about a second.
- **Specimen sheet** saves a print-ready 11 × 17 in SVG: the nest, A–Z found in it, a sample line that uses the nest up, and the sonogram.
  Fill in the bracketed recording credit and names before printing (open the SVG in Illustrator, Inkscape or a browser).

### Plate (multi-nest print)
Build a nest (Whole song), press **+ Plate**, repeat for each recording, then open **Plate**:
a 17 × 11 in landscape layout with the nests side by side at one shared scale, white strokes on black,
each nest's letters found in place and picked out in red, an optional bird photo per nest (blurred, greyscale, fading into the black),
and a caption with the bird's name, the letters, stroke counts, a recording credit placeholder and a small sonogram.
Set each nest's letters and photo in the cards below the preview; **Letter snap** sets how far the red sticks straighten toward the letter.
Save as SVG (for Illustrator / printing) or PNG. The plate lasts until the page is reloaded.
Use photos you took or have the rights to, and credit them.

### Presentation mode (current default)
The page shows only the nest and the letter row: no toolbar, no labels. Snap is fixed at 20%.
- Click the page to play or pause (the demo birdsong if no recording is loaded).
- Drag an audio file onto the page to play it.
- Press 1 to fill the nest with the whole song at once (the loaded recording, or 40 s of demo birdsong).
- Press 2 for the eagle: a patriotic CAW, then the nest blows apart and starts over empty.
- Press 3 to play the demo birdsong.
- Type A–Z to pull letters out of the nest; Backspace removes one, Space adds a gap.
- Press ` (backtick, top-left of the keyboard) to show or hide the toolbar for Whole song, the Twig/Line look, exports and the plate.
