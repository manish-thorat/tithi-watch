# Tithi Watch

A live **panchanga clock** for the browser: Sun and Moon hands over fixed
rings of the 27 nakshatras (with padas), the 12 rashis and the 12 lunar
months, a sky ring that turns with the Lagna, and a tithi wheel aligned to
the Sun. Below the dial it shows samvatsara, ritu, masa and paksha, and a
table of nakshatra, rashi, tithi, sankranti, lagna, sunrise, moonrise, vara,
yoga, karana and Rahu Kaal, each with its end time.

It is plain HTML and JavaScript: no server, no build step, and no internet
needed once loaded. A **How to read this clock** button explains every ring
and term.

- Open [`watch/index.html`](watch/index.html) in a browser, or host the
  `watch/` folder on any static host (GitHub Pages, Netlify, Cloudflare
  Pages). The `index.html` at the top level just opens `watch/`.
- Details, glossary and accuracy notes: [watch/README.md](watch/README.md).

Positions come from the analytic Sun and Moon theories in Jean Meeus,
*Astronomical Algorithms*, with the Lahiri ayanamsa, checked against the
Swiss Ephemeris to about a minute.

Licensed under the GNU Affero GPL v3 (see [LICENSE](LICENSE)).
