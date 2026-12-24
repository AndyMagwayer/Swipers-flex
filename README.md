# Swipers-flex

Browser prototype. See [index.html](index.html) for the entry page.

## Check shadows when integrating a coverflow gallery

[`main.css`](main.css) adds a permanent `box-shadow` to each `.swiper-slide`, but explicitly removes the background images on `.swiper-3d .swiper-slide-shadow-left` and `.swiper-3d .swiper-slide-shadow-right`. When integrating a real Swiper coverflow, distinguish the base card shadow from those generated side-shadow elements. A missing side gradient is intentional in this CSS; inspect the generated elements before changing the photo background.
