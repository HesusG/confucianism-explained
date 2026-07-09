# Confucianism, Easily Explained

A small static website that explains **Confucianism** and its relationship with **education**
in the friendly, illustrated style of *"The Big Ideas Simply Explained"* (DK) and the
*"For Dummies"* series: plain language, key-idea cards, one-sentence "big ideas",
callout boxes, and simple infographic diagrams.

It then follows the idea into two regions the reader asked about:

- **ASEAN (Southeast Asia)** — a deep, lived-in link through Confucian-heritage classrooms.
- **Latin America** — a newer, thinner link built on academic exchange and soft power.

## Pages

| File | Chapter |
|------|---------|
| `index.html` | Cover, the one-sentence idea, contents |
| `01-what-is-confucianism.html` | Who Confucius was and the core ideas (benevolence, ritual, filial piety, the "gentleman") |
| `02-confucianism-and-education.html` | Why it is really a teaching philosophy; the eight classroom principles; modern China; honest criticisms |
| `03-asean.html` | Confucian education across Southeast Asia |
| `04-latam.html` | Confucian thought reaching Latin America (with an explicit scope note) |
| `05-sources.html` | The three papers, plus what is sourced vs. general context |

## Run it

It is plain HTML and CSS with a few lines of JavaScript for the mobile menu.
No build step. Either open `index.html` directly, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Sources

Built from three peer-reviewed papers:

1. Xu, Y. & Chen, C. (2024). *Educational Philosophy and Educational Practice in Confucianism.*
   Trans/Form/Ação (UNESP, Brazil), 47(5).
2. Bahtilla, M. & Xu, H. (2021). *The Influence of Confucius's Educational Thoughts on China's
   Educational System.* Open Access Library Journal, 8, e7370.
3. Mustafa, A. N. (2024). *The Influence of Confucian Principles on Modern Chinese Educational
   Practices.* IJRPR, 5(6), 1580–1584.

A handful of widely-agreed historical facts (Confucius's dates, the five relationships, the
imperial examination, the "Confucian-heritage cultures" concept, Confucius Institutes) are
included as general background. The Latin America chapter is deliberately kept modest, because
the regional link there is genuinely recent and thin.

## Design notes

- Type: Poppins (headings), Inter (body), Fraunces (pull quotes), Noto Serif SC (Chinese terms), via Google Fonts.
- Palette echoes the DK bold-flat-colour look, with per-region accents.
- No external JS libraries; one small `script.js` for the responsive nav.
