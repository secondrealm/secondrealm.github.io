# secondrealm.github.io

Eric Rhodes's [personal website](https://secondrealm.github.io/) is a single static page. `index.html` contains the project copy, social metadata, styles, and theme toggle. The site needs no dependencies or build step.

The page uses the Order design system from [Second Realm](https://secondrealm.net/). The original AlphaRealm Handrawn webfont and the Latin webfont builds of Roboto and Rokkitt are served from `fonts/`. The Lucide symbols in `icons.svg` are shared by the utility chips and project links. Font and icon licenses are in `licenses/`.

## Preview and edit

Edit `index.html`, then preview it from the repository root.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000/). The theme follows the operating system until you choose one manually. To test the system default again, clear the `secondrealm-theme` key from the preview site's local storage.

## Publish

GitHub Pages deploys from the root of `main`. Push the reviewed changes to `main`, then check the Pages deployment in the repository's Actions tab and verify the live URL.
