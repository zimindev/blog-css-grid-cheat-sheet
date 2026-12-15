# CSS Grid Cheat Sheet: All Properties with Examples 🗂️

![CSS Grid Cheat Sheet: All Properties with Examples](cover.png)

> Columns, rows, areas, spans and alignment in CSS Grid: a short reference with a ready page layout you can copy.

📖 Read on the blog: [blog.zimin.dev/css-grid-cheat-sheet-all-properties-with-examples](https://blog.zimin.dev/css-grid-cheat-sheet-all-properties-with-examples/)

▶️ Live demo: [zimindev.github.io/blog-css-grid-cheat-sheet](https://zimindev.github.io/blog-css-grid-cheat-sheet/)

Hi, friends! Here is a companion to the Flexbox cheat sheet: the main Grid properties with short examples.

## Columns and rows

```css
.grid {
  display: grid;
  grid-template-columns: 200px 1fr 2fr; /* fixed, 1 share, 2 shares */
  grid-template-rows: auto 1fr auto;
  gap: 20px 12px;                       /* rows, columns */
}

.equal { grid-template-columns: repeat(3, minmax(0, 1fr)); }
```

`minmax(0, 1fr)` makes the columns truly equal. With plain `1fr` long content can stretch its column.

## Placing items

```css
.item {
  grid-column: 1 / 3;     /* from line 1 to line 3 */
  grid-row: span 2;       /* two rows high */
}

.full { grid-column: 1 / -1; } /* the whole width */
```

## Named areas: a page layout

```html
<div class="page">
  <header>Header</header>
  <nav>Menu</nav>
  <main>Main</main>
  <aside>Sidebar</aside>
  <footer>Footer</footer>
</div>
```

```css
.page {
  display: grid;
  grid-template:
    "header header header" auto
    "menu   main   aside"  220px
    "footer footer footer" auto
    / 140px 1fr 140px;
  gap: 12px;
}

.page header { grid-area: header; }
.page nav    { grid-area: menu; }
.page main   { grid-area: main; }
.page aside  { grid-area: aside; }
.page footer { grid-area: footer; }

@media (max-width: 600px) {
  .page {
    grid-template:
      "header"
      "menu"
      "main"
      "aside"
      "footer"
      / 1fr;
  }
}
```

You can see the layout right in the code. For a phone, we just draw it again.

## Alignment

```css
.grid {
  justify-items: stretch;  /* items in cells, horizontally */
  align-items: stretch;    /* items in cells, vertically */
  place-items: center;     /* both at once */

  justify-content: center; /* the whole grid in the container */
  align-content: start;
}

.item { place-self: end; } /* one item */
```

## Automatic rows

```css
.grid {
  grid-auto-rows: minmax(120px, auto); /* height of rows you did not describe */
  grid-auto-flow: dense;               /* fills the holes */
}
```

`dense` changes the visual order, so use it for galleries and not for text.

Practice in a game: [Grid Garden](https://cssgridgarden.com/). Reference: [CSS grid layout on MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout).

## Code examples

The demo is in `index.html` and `style.css`. All snippets from the article as separate files:

- [01-columns-and-rows.css](examples/01-columns-and-rows.css)
- [02-placing-items.css](examples/02-placing-items.css)
- [03-named-areas-a-page-layout.html](examples/03-named-areas-a-page-layout.html)
- [04-named-areas-a-page-layout.css](examples/04-named-areas-a-page-layout.css)
- [05-alignment.css](examples/05-alignment.css)
- [06-automatic-rows.css](examples/06-automatic-rows.css)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
