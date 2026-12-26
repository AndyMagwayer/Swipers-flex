# Destination-card design

## Keep location text usable at larger font sizes

The location line in [main.css](main.css) is a flex container, and its SVG pin has a declared 22px width and a 7px margin. It has no explicit flex-shrink restriction. With a long replacement city name or enlarged text, test whether the icon compresses and whether the location wraps legibly; reserve the icon width in a future adaptation rather than shrinking the font.
