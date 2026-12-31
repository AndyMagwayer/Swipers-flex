# Swipers-flex

Source: [entry page](index.html).

## Keep the photo-independent card text visible

Each destination class in [`main.css`](main.css) uses a `background` shorthand containing two images but no solid color. If a remote photograph fails, the mostly transparent upper gradient can reveal the section color behind it. In a local test preview block the image request, check title and badge visibility, and add a deliberate solid fallback after the shorthand or inside it when adapting. This is independent of slider initialization.
