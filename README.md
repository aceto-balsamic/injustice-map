# Injustice map

A globe showing where the law treats women and men differently, starting with the right to vote. Every claim links to its sources, with the law itself first.

Live site: https://aceto-balsamic.github.io/injustice-map

## How it works

- `index.html` is the whole site: page, styles, code and data.
- To add a place, add an entry to `places` near the top of the script. Each source row is type, title, date, what it proves, and link.
- `#tonga` at the end of the address opens Tonga's card. Any place id works.
- The `.json` files hold the borders.

There is no build step. Pushing to `main` updates the site.

## Border data

- Countries: Natural Earth, through the world-atlas package
- Vatican City and Chakwal district: geoBoundaries (public domain)
- Mount Athos: cut from the Natural Earth coastline, with an approximate land border
