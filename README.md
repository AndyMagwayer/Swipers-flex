# Swipers-flex

Source: [entry page](index.html).


## Check pagination state without relying on color

[main.css](main.css) assigns the same white background to `.swiper-pagination-bullet` and `.swiper-pagination-bullet-active`. In a future configured Swiper fixture, inspect which bullet is indicated by shape, opacity, or other text/accessible state; these custom declarations alone do not distinguish it by color. Add a distinct active marker if the library default does not communicate the selected slide.
