# davbergm-splunk.github.io

Source for the public project portfolio at <https://davbergm-splunk.github.io>.

Hand-rolled HTML and CSS. No Jekyll, no JavaScript, no tracking. The portfolio
is the public index for my GitHub work — most repos linked from it are private.

## Local preview

```bash
cd ~/Documents/GitHub/davbergm-splunk.github.io
python3 -m http.server 8000
open http://localhost:8000
```

## Deployment

This is the `<account>.github.io` user-site repo, so GitHub Pages auto-builds
from the `main` branch root on every push. No workflow file required.

The empty `.nojekyll` tells Pages to skip Jekyll processing so the hand-rolled
`index.html` is served as-is.
