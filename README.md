# Onboarding Fraud Blog

![stack](https://img.shields.io/badge/stack-static%20HTML%20page-blue) ![license](https://img.shields.io/badge/license-MIT-green)

A blog post series about fake sign-ups, with a detector demo.

## Recipe: run it

1. Open `index.html` in a browser, or serve the folder with `python -m http.server`.
2. Set your code: `node tools/set-ref.mjs YOURREFCODE`.

```bash
python -m http.server 8080
```

## Recipe: set your referral code

The embed uses a `data-ref` attribute. The placeholder is `YOURCODE`:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Recipe: what is going on under the hood

One `index.html` and a stylesheet. The widget snippets are pasted as-is. `tools/set-ref.mjs` swaps your referral code into every file in one go.

## Gotchas

- The widget scripts load from faceseek.online, so the page needs internet access.
- A strict Content-Security-Policy has to allow `script-src https://www.faceseek.online`.

## More

Everything here runs locally; if you want a hosted search API instead, start at https://www.faceseek.online/resources#api.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).
