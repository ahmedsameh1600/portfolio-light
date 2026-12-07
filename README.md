# ahmedsamehsobhyali.vercel.app

Live: https://ahmedsamehsobhyali.vercel.app

Portfolio site for Ahmed Sameh Sobhy, senior network security engineer in Cairo. Light
theme with a dark toggle, the AS mark in the header, AS tab icons, the glossy nav, the chip
and tag treatment, and the sheen on cards and buttons that only runs on hover (on a tap on
touch) - nothing animates at rest. The About facts are glossy pill buttons. The page is
`index.html`, with its CSS and JavaScript inline and the university and certification logos
embedded in it as data URIs, so it renders on its own.

| Path | What it is |
| --- | --- |
| `index.html` | The page: markup, styles and script |
| `assets/` | The two AS mark SVGs the header loads, plus the loose PNG and SVG copies of the marks and logos that the page embeds inline (shipped with the build; the page itself does not request them) |
| `portrait.jpg` | The portrait used on the page |
| `favicon-16/32/180/512.png` | Tab icons and the iOS home-screen icon |
| `Ahmed-Sameh-Sobhy-CV.pdf` | The CV the Download CV button serves |

Deployed on Vercel as a static site: the folder goes up as-is, no build step. To view it
locally, open `index.html` in a browser, or run `python3 -m http.server 8080` in this
folder and open http://localhost:8080.
