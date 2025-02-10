# shopify-footprint

![stack](https://img.shields.io/badge/stack-Shopify%20theme%20section-blue) ![license](https://img.shields.io/badge/license-MIT-green)

Part of a checklist that includes passwords, old accounts and photos.

## Recipe: run it

1. Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
2. Create a page and pick the `face-check` template.
3. Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## Recipe: set your referral code

The embed uses a `data-ref` attribute. The placeholder is `YOURCODE`:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Recipe: what is going on under the hood

A `faceseek-widget` section with settings for heading, referral code and which widget to show, plus a page template that uses it.

## Gotchas

- Shopify may block third-party scripts on checkout pages; keep this on a normal page.
- Theme app extensions are the long-term route; this is the quick theme-section way.

## More

A browser demo of face search from FaceOnLive: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).
