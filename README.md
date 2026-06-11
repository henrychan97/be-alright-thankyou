# Be Alright Tutoring — Thank-You Page

The post-application thank-you / confirmation page for Be Alright Tutoring,
featuring a welcome video and parent interview videos.

## Structure

```
.
├── index.html            # The thank-you page
└── assets/
    └── img/              # Logo and Dr. Meg photo
```

## View locally

You can open `index.html` directly in a browser. The parent-interview videos
will open on YouTube in a new tab when clicked (see note below). For the full
inline experience, run a local server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy with GitHub Pages

1. Push this repo to GitHub.
2. Repo **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*,
   pick your branch (e.g. `main`) and the `/ (root)` folder, then **Save**.
4. The site goes live at `https://<username>.github.io/<repo>/`.

Because the file is named `index.html` and sits at the repo root, Pages serves
it automatically.

## Notes on the videos (YouTube error 153)

YouTube refuses to play embedded videos when a page is opened straight from a
local file (`file://`), because no web origin/referrer is sent — that's the
"error 153" you were seeing. The page now detects this: opened locally, the
parent-interview thumbnails open the video on YouTube in a new tab; served over
http/https (local server or GitHub Pages) they embed and play **inline** as
intended. No action needed once it's hosted.

The main welcome video uses a Vidalytics embed loaded from their CDN, so it
requires an internet connection to appear. YouTube thumbnails are also loaded
remotely from `img.youtube.com`.
