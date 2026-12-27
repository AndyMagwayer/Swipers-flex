# Swipers-flex

Source: [entry page](index.html).

## Check short-window slide clipping

[main.css](main.css) sets each slide to 300 by 400 pixels and adds 50px of vertical padding above and below the swiper. The section hides overflow. In a properly initialized test fixture, inspect a viewport shorter than 500px and confirm the caption and pagination can be reached. Treat a clipped slide as a layout problem separately from Swiper initialization.
