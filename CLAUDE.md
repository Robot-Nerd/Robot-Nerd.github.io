# Wedding site (Robot-Nerd.github.io)

Static GitHub Pages site for Maria & Daniel's wedding (May 22, 2027). Custom domain is in `CNAME`. The repo is **public**.

## Layout

Public (committed, served by GitHub Pages):
- `index.html`: the whole site (markup, CSS, JS). It shows a title splash, asks for the guest password, decrypts `site.enc.js`, and renders everything else.
- `site-public.js`: the only content visible before login (names, date, hashtag). Keep it minimal.
- `site.enc.js`: AES-GCM encrypted bundle (PBKDF2-SHA256, 600k iterations) holding `private/private-config.js` plus its photos as data URLs. It is generated, so never hand-edit it.
- `images/proposal.jpg`: the only public photo (splash).

Private (`private/`, gitignored, never commit):
- `private-config.js`: all real content (events, wedding party, travel, FAQs, registry, RSVP settings, photo slots).
- `images/`: photos referenced by `images:` slots in the config.
- `lock.html`: browser tool that encrypts config + photos into `site.enc.js`.
- `RSVP-SETUP/`: Google Apps Script (`Code.gs`), guest CSV template, and setup guide.
- `INFO-NEEDED.md`, `README-LOCK.md`: notes.

## Rules
- Never commit anything from `private/`, and never copy private details (phone numbers, addresses, guest names, the RSVP endpoint URL, the password) into `index.html`, `site-public.js`, commit messages or PR text. Before committing, run `git status` and confirm nothing under `private/` is listed.
- Content changes go in `private/private-config.js`. Layout and wording changes that aren't data go in `index.html`.
- After any change to the private config or photos, `site.enc.js` must be regenerated. Right now that means the user opens `private/lock.html` in a browser, picks the `private` folder, enters the password, and copies the downloaded `site.enc.js` into the repo root. Remind the user when this is needed.
- Versioning: `index.html` loads `site-public.js?v=N` and `site.enc.js?v=N`. Open pages compare N with the live `index.html` and show a "Tap to refresh" banner when the live number is higher. Whenever a push changes `index.html`, `site.enc.js` or `site-public.js` (check `git status`), raise N by one in both tags, once per push. If `images/proposal.jpg` is replaced, add or raise a `?v=N` on its reference too.
- RSVP: the endpoint lives in `rsvp.endpoint` in the private config. `rsvp.requireCode` must match the setting in `Code.gs`.
- Test layout at 390px (phone) and 1440px (desktop) widths.
