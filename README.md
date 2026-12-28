# Swipers-flex

Source: [entry page](index.html).

## Inspect which slide owns the sharp-image state

Every `.swiper-slide` starts with `filter: blur(1px)` in [main.css](main.css); only `.swiper-slide-active` resets that filter. During integration, inspect whether the library moves its active class after a slide change. If all photos are equally blurry, check the active-class assignment before replacing the images or increasing their resolution.
