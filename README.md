# Yousef Khames — Portfolio

Personal portfolio site for **Yousef Khames** (Computer & AI student, FCAI Sadat City;
full-stack developer in Alexandria, Egypt).

Live: <https://yousefkhames.github.io/>

## What it is

A single static page (`index.html`) that presents Yousef's free, bilingual
(Arabic/English) web apps for Egyptian daily life — mostly plain HTML, CSS and
JavaScript, no framework, data stays on the user's device, many work offline
as PWAs.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole portfolio page (inline CSS, no build step) |
| `assets/yk-logo.svg` | Logo |
| `assets/favicon.svg` | Favicon |
| `og.png` / `live.png` | Open Graph / preview images |

## How to add a project

1. Add the project card to `index.html` (copy an existing `.card` block).
2. Make sure the live link points to `https://yousefkhames.github.io/<repo>/`
   and the code link to `https://github.com/yousefkhames/<repo>`.
3. Update the project count in the Open Graph description if it changed.
4. Push — GitHub Pages serves the site automatically, and CI checks that
   every local link/image in `index.html` resolves to a real file.

## Local preview

No build step — open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8080
```

## License

MIT — see [LICENSE](LICENSE).
