# onova.tech

Onova Tech's website: one page about the studio and its apps, served by GitHub Pages at https://onova.tech.

- `index.html` and `style.css`: the page, in English, Portuguese and Spanish (the visitor's browser picks; the buttons
  switch).
  It loads nothing from third parties: the font is served from `fonts/`.
  The page links `/style.css?v=<first 8 characters of its SHA-1>`: GitHub Pages lets browsers keep it for 10 minutes,
  so after changing the stylesheet, update that number (`sha1sum style.css`), or visitors see the new page with the old
  style.
- `app-ads.txt`: the AdMob sellers line, at the root of the developer website named on Google Play.
- `img/`: the apps' launcher icons, drawn from each app's adaptive icon. Offline Translator's already has the sky blue
  that the app itself takes later.
- `fonts/`: Bricolage Grotesque (latin subset, variable weight), under the SIL Open Font License (`fonts/OFL.txt`).
- The apps' privacy policies live at https://privacy.onova.tech (repository `onova-tech/privacy.onova.tech`).

## DNS

The apex `onova.tech` points at GitHub Pages with four A records (185.199.108.153, 185.199.109.153, 185.199.110.153,
185.199.111.153), and `www` is a CNAME to `onova-tech.github.io`. `CNAME` in this repository names the domain.

## Previewing

```bash
python3 -m http.server 8765 --bind 127.0.0.1   # then open http://127.0.0.1:8765/
```
