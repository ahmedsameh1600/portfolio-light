# https://ahmedsamehsobhyali.vercel.app

Live: https://ahmedsamehsobhyali.vercel.app

Static portfolio site for Ahmed Sameh Sobhy, senior network security engineer in Cairo.
One page: `index.html` carries its CSS and JavaScript inline, and the only outside
request it makes is Google Fonts. The logos are embedded in the page as base64 data
URIs, so it is self-contained apart from the portrait and the icons.

| File | What it is |
| --- | --- |
| `index.html` | The page: markup, styles and script, logos inlined |
| `portrait.jpg` | The portrait used on the page |
| `favicon-16/32/180/512.png` | Icons and the iOS home-screen icon |
| `Ahmed-Sameh-Sobhy-CV.pdf` | The CV the Download CV button serves |

Deployed on Vercel as a static site: the folder goes up as-is, no build step. To view
it locally, open `index.html` in a browser.
