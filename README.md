# Axiom Construction website

One-page site for PT. Axiom Construction Co, Bali. Plain HTML, CSS and JavaScript: no build step.

## Files
- `index.html`: the whole site (English and Russian text, dark and light mode, the Lyma Sol drawings)
- `media/`: the on-site video (`site-1080.mp4` for computers, `site-720.mp4` for phones) and its still frame
- `favicon.svg`: the browser tab icon

## Changing the contact links
Near the top of the script in `index.html`:

```js
const CONTACT = { telegram: 'nathasjja', instagram: 'misha_axiom' };
```

`telegram` is used for English and Bahasa Indonesia visitors, `instagram` (opens a direct message) for Russian visitors. Usernames go without the @.

## Language links
Add `#ru` or `#en` to the address to open the site in that language, e.g. `…/#ru`.

## Publishing with GitHub Pages
Settings → Pages → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save. The site appears at `https://<username>.github.io/<repo>/` after a minute or two.
