# Phomemo Label Maker Tool

A label designer for the Phomemo D30 that runs in the browser and prints straight to the printer over Bluetooth.

The D30 is a solid little printer, but Phomemo's app puts a lot of the fonts, designs and features behind a subscription. I wanted to use the printer's full functionality without dealing with Phomemo's paywall, so I made my own software for it instead. No app, no account, no subscription.

---

## What it can do

- 80+ one tap styles (Christmas, holidays, cute, retro, adventure and a bunch more)
- 128 fonts from Google Fonts
- 53 borders and 20 background patterns
- 400+ black and white emoji, including holiday sets
- pictures (dithered so they print well on a thermal printer), invert, date stamps, outline and shadow text
- horizontal or vertical labels
- a preview that matches what actually prints, plus a toggle to see the real printer dots
- save your own styles and labels, with a backup code to move them to another browser
- works on laptop and phone, with a few themes (high contrast, dark, light and more)

---

## Running it

Open `index.html` in Chrome or Edge. Keep the three files in the same folder.

To use it on your phone, host it with GitHub Pages (Settings > Pages > deploy from `main`) and open the link.
- Android works in Chrome
- iPhone needs the free Bluefy browser, since Safari and Chrome on iOS don't support Web Bluetooth

Turn on the D30, hit **Connect** and pick the device that starts with "D30". Fonts need an internet connection.

---

## Where things are

- `index.html` has the layout, tabs and controls
- `styles.css` has the themes at the top and the laptop/phone layouts
- `app.js` has everything else, like drawing the labels, the lists of styles, fonts and borders, saving, and the Bluetooth printing

No frameworks or build step, just plain HTML, CSS and JavaScript.

---

## How the printing works

Labels are drawn at 8 dots per mm (so a 12 x 40 mm label is 320 x 96 dots). Each one gets drawn at 4x first and shrunk down to black and white so the edges stay clean. Then it's sent over Web Bluetooth (service `0xFF00`, characteristic `0xFF02`):

| Step | Bytes |
|-----|--------|
| Darkness | `1B 37 07 <heat> 02` |
| Label type | `1F 11 0A` (gaps) or `1F 11 0B` (continuous) |
| Image header | `1B 40 1D 76 30 00 <width> <rows>` |
| Image data | 128 byte chunks |
| Finish | `1B 64 00` |
| Keep alive | `1F 11 08` every 45 seconds |

---

## Credits

I figured out the D30's Bluetooth commands from the [Phomymo](https://github.com/transcriptionstream/phomymo) project. Fonts are from Google Fonts and the emoji are Noto Emoji.

Not affiliated with Phomemo in any way. Use at your own risk.
