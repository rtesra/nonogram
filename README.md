# Puzzles for you

A small colour nonogram app. The puzzles are encrypted with a passphrase, so the site shows nothing without it.

## Files

- `index.html`: the app. It asks for the passphrase, lists the puzzles and lets you play them.
- `puzzles.js`: the puzzles, encrypted. This is the only file that changes when you add puzzles.
- `builder.html`: makes a new `puzzles.js`. It runs in your browser, and nothing is uploaded.

## Put it online with GitHub Pages

1. Create a repository and upload these files.
2. In the repository, open **Settings**, then **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute or two, the site address appears at the top of the Pages settings.

GitHub Pages sites are public unless you have GitHub Enterprise, even when the repository is private. Pages for a private repository also needs a paid plan. The passphrase is what protects the puzzles, because `puzzles.js` can only be read with it.

## Add puzzles or change the passphrase

1. Open `builder.html` (on the site, or by double-clicking the file on a computer).
2. Under step 1, pick your current `puzzles.js` and type its passphrase, then press **Load**.
3. Add PNG pictures up to 80 x 80 pixels with up to 12 colours. One pixel is one cell, and white or transparent pixels are blank.
4. Give each puzzle a name and, if you like, a message shown when it is solved.
5. Type a passphrase twice, press **Make puzzles.js**, and download it.
6. Replace `puzzles.js` in the repository with the new file.

Progress is saved on each device, so starting over on a new phone means starting the puzzles again. A puzzle keeps its progress when you rebuild the file, as long as you loaded the old file in step 2.
