# Review queue

A one-page sign-up list and timer for in-class storyboard and sketch reviews.

- Students type their name to join the list.
- Press **Start** when a student sits down and **Done** when they finish.
- The clock turns yellow at the session time and red 2 minutes later. The default is 5 minutes, then red at 7.

Names are saved only in the browser on the computer running the page. Nothing is sent anywhere, and the list clears itself the next day.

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
