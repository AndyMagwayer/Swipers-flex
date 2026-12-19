# Swipers-flex

## Keep card captions readable while replacing photos

The five destination cards in [index.html](index.html) get their photos from the `swiper-slide--one` through `swiper-slide--five` rules in [main.css](main.css). Each rule paints a bottom-up gradient above a centered, cover-sized background image. There is no separate image element to resize.

When swapping a photo, preserve the first background layer and check the crop in the 300 × 400 card. Preview the white heading and location text over the brightest part of the replacement: removing the gradient can make those bottom-aligned captions hard to read.
