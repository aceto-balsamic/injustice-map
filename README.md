# By Law

A globe showing where the law treats women and men differently. Every claim links to its sources.

Live site: https://aceto-balsamic.github.io/injustice-map

## Rules

1. The written law decides the color, whichever sex it hurts.
2. Uneven results go on a card, never on the map.
3. A rule that applies equally to everyone is not colored.
4. If the facts don't fit the point, the facts win.

## How it works

- `index.html` is the whole site: page, styles and code. There is no build step. Pushing to `main` updates the site.
- Voting places are written by hand in `places`, near the top of the script. Each source row is type, title, date, what it proves, and link.
- `laws.json` holds the World Bank answers for 190 economies. Each row lists the questions answered "no". The page turns those into the work, divorce, inheritance, obedience and retirement topics.
- `#tonga`, `#divorce` or `#work-irn` at the end of the address opens that place or topic.

## Data

- Laws: World Bank, Women, Business and the Law 2026 (1.0 scores), current to October 2025. CC BY 4.0. Changed here: the Philippines is not marked for divorce, because its ban applies to women and men.
- Countries: Natural Earth, through the world-atlas package
- Vatican City and Chakwal district: geoBoundaries (public domain)
- Mount Athos: cut from the Natural Earth coastline, with an approximate land border
