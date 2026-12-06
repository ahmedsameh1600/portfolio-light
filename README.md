# Ahmed Sameh Sobhy - portfolio (light)

Live: https://ahmedsamehsobhyali.vercel.app

Static portfolio for Ahmed Sameh Sobhy, senior network security engineer in Cairo.
The whole site is one file: `index.html` carries its own CSS and JavaScript inline,
so there is no build step and no framework. It opens in the light theme and has a
light/dark toggle in the header. The only outside request the page makes is Google
Fonts (Inter and JetBrains Mono).

## Files

| File | What it is |
| --- | --- |
| `index.html` | The site: markup, styles and script |
| `portrait.jpg` | The portrait used on the page |
| `Ahmed-Sameh-Sobhy-CV.pdf` | The CV served by the download button |

## Deploying

Hosted on Vercel as a static site: the folder goes up as-is, no build command,
no output directory. To view it locally, open `index.html` in a browser.

## Editing

Content lives in the markup of `index.html`; both themes are CSS custom properties
in the `:root` and `html[data-theme="dark"]` blocks at the top of the `<style>` element.
