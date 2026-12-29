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
| `config.js` | Your class list and Firebase web settings (public) |
| `firestore.rules` | Access rules to paste into Firebase |
| `vendor/` | Firebase 13.5.1 (Apache 2.0) and qrcode-generator 2.0.4 (MIT), bundled |

## Classes

Each class has its own list, timer, QR code and link, so several can run at once.

| Class | Address ending |
|---|---|
| GRD 401 | `?class=grd401` |
| GRD 401, 10-minute sessions | `?class=grd401&time=10` |
| Choose from a list | (nothing) |

Add or remove classes in `config.js`. Each class can have its own usual session length there.

## Change the title

- **For one session:** add `&title=` to the address, with `+` for spaces: `?class=grd401&title=Logo+review`
- **For one class, every time:** add `title: "Logo review"` to its line in `config.js`.
- **For every class:** change `defaultTitle` in `config.js`.

## Set the session length

Add `?time=` and a number of minutes (1 to 60) to the address. Every session stops 2 minutes after the time you set.

| Address ending | Yellow | Red |
|---|---|---|
| (no time) | 5:00 | 7:00 |
| `?time=3` | 3:00 | 5:00 |
| `?time=10` | 10:00 | 12:00 |

To change the default or the 2 extra minutes, edit `time` in `config.js` for the session length, or `EXTRA` in `index.html` for the 2 minutes.

## Put it online

In this repository's **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
