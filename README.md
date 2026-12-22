# homevoice.howapped.com

The public website for Homevoice, an Android app for recording yourself reading books aloud, chapter by chapter. Plain HTML, served by GitHub Pages.

| Page | Path |
| --- | --- |
| Home | `/` |
| Privacy policy (linked from the Play Store listing) | `/privacy/` |
| Contact | `/contact/` |

To preview locally: `python3 -m http.server 8000`, then open http://localhost:8000.

The domain is set by `CNAME`; DNS has `homevoice` as a CNAME to `jonwhittlestone.github.io`. `.nojekyll` makes Pages serve the files as they are.
