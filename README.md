# Travel Card Swiper

A travel-card layout with destination slides and a separate pagination element.

**Open the demo.** Open [`index.html`](index.html) in a browser. Keep the sibling styles, scripts and assets with the page.

**What to try.** Try moving between the destination cards and watch the pagination state.

**Project files.** [`main.css`](main.css).

## Add a travel slide and check pagination

Keep every `.swiper-slide` inside `.swiper-wrapper` in [`index.html`](index.html). The `.swiper-pagination` element belongs to the surrounding swiper, not inside a destination card. Add a new slide, then confirm it appears at both narrow and wide widths and inspect the pagination.
