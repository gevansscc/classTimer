# Review queue

A one-page sign-up list and timer for in-class storyboard and sketch reviews.

- Students scan the QR code on the class screen and add a first name or nickname. They don't need an account.
- Their phone shows their place in line, and tells them when they're up. It never shows a result.
- Phone colours: slate grey while waiting, yellow when next, green when called up.
- Android phones buzz once when a student is next, and again when it's their turn. iPhones can't buzz from a web page, so students there can turn on a sound instead. The page must stay open on the screen.
- Press **Call up**. The student gets 1 minute to reach the front, then the timer starts by itself. Press **Start now** if they're ready sooner, or **Not here, move to end** if they don't come.
- Press **Approved** or **Reviewed** when they finish. That saves the sign-off.
- The clock turns yellow at the session time and red 2 minutes later. The default is 5 minutes, then red at 7.
- Press **Clear everyone** twice at the end of class. This empties the line and makes a new code. Anyone still waiting is recorded as "Not seen".

## The three views

| View | Address ending | Who sees it |
|---|---|---|
| Yours: timer, versions, sign-off | `?class=grd401` | Only you, on your laptop or tablet |
| Class screen: QR code, who's up, who's next | `?class=grd401&view=screen` | Everyone, on the projector |
| Sign-off record: time stamps, versions, download | `?class=grd401&view=record` | Only you |

Your page has links to the other two. The class screen has no clock, so no one sees a student run over time. Add `&clock=1` to show it.

## Versions and the record

The first review under a name is v1, the next is v2, and so on. Names must match, so ask students to use the same one each time. Use **+** and **-** to correct a version before you finish, or fix it later in the record.

Each entry holds the name, version, status, sign-up time, start, finish and length. The record stays in your Firebase project until you delete it. Download it as a CSV, then delete it when you no longer need it. Never add a downloaded record to this repository.

Phone sign-up needs a free Firebase project: see [SETUP.md](SETUP.md). Until then, names can be typed on the timer page and stay in that browser.

| File | Use |
|---|---|
| `index.html` | Your timer, the class screen and the record |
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
