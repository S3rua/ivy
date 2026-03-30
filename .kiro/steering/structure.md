# Project Structure

```
/
├── index.html          # Entire application — markup, CSS, and JS in one file
└── .kiro/
    └── steering/       # Kiro steering rules
```

## Code Organization within index.html

The file is divided into three sections in order:

1. `<head>` — meta, fonts, and all CSS in a `<style>` block
2. `<body>` — HTML structure: header, main (bag grid + form), modal overlay
3. `<script>` — all JavaScript at the bottom of body

## JavaScript Structure (inline script)

- `SHEET_URL` — config constant at the top, must be set before deploying
- `bags[]` — static product catalog array
- `selectedId`, `qty` — global state variables
- `renderBags()` — builds bag card HTML from the catalog
- `selectBag(id)` — handles card selection, shows qty controls
- `changeQty(d)` — increments/decrements quantity
- `updateSummary()` — recalculates and renders order summary box
- `validate()` — client-side form validation, returns boolean
- `submit` event handler — collects form data, POSTs to sheet, shows modal
- `closeModal()`, `resetForm()` — post-order cleanup

## CSS Conventions
- CSS custom properties (variables) defined on `:root` for the color palette
- BEM-like class naming: `.bag-card`, `.bag-name`, `.qty-btn`, etc.
- Animations via `@keyframes`: `slideDown`, `fadeIn`, `scaleIn`
- Responsive breakpoint at `560px` for the form grid

## Adding New Bags
Add an object to the `bags[]` array in the script with: `id`, `brand`, `name`, `desc`, `price` (integer, IDR), `emoji`.
