# Swipers-flex

Destination-card design mockup. [HTML](index.html) · [CSS](main.css).

## Pagination integration checkpoint

The `.swiper-pagination` container in `index.html` is empty. The page does not load Swiper's runtime or a Swiper stylesheet, and no initialization script is present. The custom CSS defines white bullet colors but cannot create pagination bullets or respond to gestures by itself. For a real gallery integration, attach the library and configure pagination with this specific container; verify a change of slide updates the active bullet. Keep the pagination checkpoint separate from the photograph styling.
