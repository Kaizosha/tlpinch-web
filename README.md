# TL;Pinch website

Static site for tlpinch.kaizosha.org. There is no build: a push to `main`
publishes the repository root. The app links to `/terms` and `/privacy`.

```sh
python3 tools/dev-server.py 5173                # preview at http://127.0.0.1:5173
node ../kaizosha-web/tools/site.mjs fix tlpinch    # sync shared files, stamp asset hashes, check
```

Files listed as shared in `kaizosha-web/tools/site.mjs` are copies. Edit them
in `kaizosha-web` and sync; the check fails if a copy differs.
