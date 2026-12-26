# Guide for coding agents

This repository only redirects the old address, https://drahmetk.github.io/, to https://ahmetkara.phd/. The website itself is in `DrAhmetK/ahmetkara.phd`. **Make content and design changes there, not here.**

- `index.html` redirects the home page. `404.html` redirects every other path to the same path on the new site. GitHub Pages cannot send a real 301, so both use JavaScript, with a meta refresh to the new home page as the fallback.
- `ahmet-kara.jpg` stays because previews of links shared earlier still use it.
- `.nojekyll` stops GitHub Pages from processing the files.
- GitHub Pages publishes every push to `main`. This repository is public, so keep private information out of it.

Keep this repository and its Pages site running, because old links depend on them. Change it only if the new address changes. Then test `/`, a deep path, and a path with a query and a fragment, with JavaScript on and off.
