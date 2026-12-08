# Watch Good Movies

The family TV app: good movies on your streaming services, all in one place.

- **Website:** https://movies.raviudeshi.com (works on a TV, computer, iPad and phone)
- **Android TV app:** on the TV, open Downloader and go to `movies.raviudeshi.com/app.apk`

## How it fits together

| Repo | What it does |
| --- | --- |
| **watch-good-movies** (this one) | The app: the page in `site/index.html` and the Android TV wrapper in `tv-app/`. |
| [oscars-watch](https://github.com/rkudeshi/oscars-watch) | The Oscars site and **all the movie data**. Every day it rebuilds `https://oscars.raviudeshi.com/tv/tv.json` (streaming links, scores, posters, trailers, Oscar history) with `builder/tv.py`. |

The page reads the films straight from that JSON file, so new data shows up here with no build in this repo.

- A push to `site/` republishes the website (`.github/workflows/pages.yml`).
- A push to `tv-app/` builds a new APK, publishes it as the `app` release and republishes the website (`.github/workflows/tv-app.yml`). Each build has a throwaway signing key unless the `TV_KEYSTORE_B64` and `TV_KEYSTORE_PASSWORD` secrets are set, so updating the app on the TV means uninstalling it first.
