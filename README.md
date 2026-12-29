# Review queue

A one-page sign-up list and timer for in-class storyboard and sketch reviews.

- Students scan the QR code and add a first name or nickname from their phone or computer. They don't need an account.
- Their phone shows their place in line, and tells them when they're up.
- Press **Start** when a student sits down and **Done** when they finish.
- The clock turns yellow at the session time and red 2 minutes later. The default is 5 minutes, then red at 7.
- Press **Clear everyone** twice at the end of class. This deletes the names and makes a new code.

Phone sign-up needs a free Firebase project: see [SETUP.md](SETUP.md). Until then, names can be typed on the timer page and stay in that browser.

| File | Use |
|---|---|
| `index.html` | Timer, list and QR code, for the class screen |
| `join.html` | Sign-up page students open |
| `config.js` | Your Firebase web settings (public) |
| `firestore.rules` | Access rules to paste into Firebase |
| `vendor/` | Firebase 13.5.1 (Apache 2.0) and qrcode-generator 2.0.4 (MIT), bundled |

## Set the session length

Add `?time=` and a number of minutes (1 to 60) to the address. Every session stops 2 minutes after the time you set.

| Address ending | Yellow | Red |
|---|---|---|
| (nothing) | 5:00 | 7:00 |
| `?time=3` | 3:00 | 5:00 |
| `?time=10` | 10:00 | 12:00 |

To change the default or the 2 extra minutes, edit `DEFAULT` and `EXTRA` near the top of the script in `index.html`.

## Put it online

In this repository's **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
