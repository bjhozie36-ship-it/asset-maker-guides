# Check card game art before you order a print proof

You have a folder of card fronts, one or two backs, and a list of which art goes on which card. A wrong file usually shows up only when the proof arrives. Here is how to find it first.

## Why it happens

A printer expects every image at one exact pixel size, with the art running past the cut line. Export at the finished card size and the file is too small, even though it looks fine on screen.

- **Resolution:** The Game Crafter's [templates page](https://help.thegamecrafter.com/article/39-templates) says "We print at 300 dots/pixels per inch". It accepts PNG or JPG, and only RGB images.
- **Bleed:** its [bleed page](https://help.thegamecrafter.com/article/391-bleed) says your artwork "must extend past the cut line by at least 3 millimeters" (1/8 inch).
- **Size:** its [product data for the poker deck](https://www.thegamecrafter.com/api/tgc/products/PokerDeck) lists a finished size of 2.5 x 3.5 in and an image size of 825x1125 pixels.

The other common mistakes are about names. A card in your list has no image, an image is in the folder but on no card, or a file was renamed and no longer matches the list.

## Fix 1, free: list every image size in one command

ImageMagick is an open-source image suite. Its [identify page](https://imagemagick.org/identify/) says the command "describes the format and characteristics of one or more image files".

1. Install ImageMagick and open a terminal in your art folder.
2. Run `magick identify *.png`.
3. Each line shows a file name and its size, such as `70x46` in the manual's example. Any line that does not match your printer's size needs a new export.

This catches size errors fast. It does not tell you whether a file is on the right card.

## Fix 2, free: compare the folder with your card list

1. Copy the list of file names from your folder into one spreadsheet column.
2. Put the file names from your card list in the next column.
3. Sort both. Mark every name that appears in only one column.
4. Lay one front and one back over your printer's template and check the art against the cut and safe lines.

For a small deck this is enough. For a large deck with many backs it gets slow, and one typo is easy to miss.

## Fix 3, paid: check art and list together

I make [Card Print Preflight](https://bhoz4.itch.io/card-print-preflight?utm_source=github&utm_medium=guide&utm_campaign=check-card-art-before-print-proof) ($12). It checks front and back PNG assignments against a CSV manifest. It flags missing, wrong-size, misnamed and unused artwork. It previews front and back trim guides and exports the findings. You unzip it and open index.html in desktop Chrome. The download includes a worked sample and a quick-start guide.

> It checks PNG files only. Its built-in size is The Game Crafter Poker, plus one custom size you set. It does not replace your printer's template or the proof: compare its guides with your printer's current template and inspect the final proof.

[Try the free demo in your browser](https://bhoz4-tools.pages.dev/try/card-print-preflight/). It runs on the built-in sample or your own files, and nothing is uploaded. It reads up to 5 of your own card images. Export is in the full version.

## Which one to use

- You only need to confirm pixel sizes: Fix 1.
- A small deck, or JPG files: Fixes 1 and 2.
- A large PNG deck with a CSV list of fronts and backs: Fix 3 does both checks in one pass.
- Whatever you choose: still check one card against the template, and still read the proof.

---

Written by the maker of Card Print Preflight. The tool was built with an AI coding assistant. This site is not affiliated with The Game Crafter or ImageMagick.
