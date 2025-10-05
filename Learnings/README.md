# Collapsing List

A tiny, dependency‑free demo of a hierarchical “collapsing list” (tree) built with plain HTML and CSS. Child list items stay hidden until you hover or focus their parent. It supports keyboard navigation via `:focus-within`, and includes a small helper for touch devices.

## Features
- Pure HTML/CSS; no build tools
- Hover to reveal direct children
- Keyboard accessible via `tabindex` and `:focus-within`
- Optional caret indicator using modern `:has()` selector
- Small JS helper to keep branches open on touch devices

## Getting Started
1. Clone or download the repo locally.
2. Open `index.html` in any modern browser.

That’s it — you should see a tree. Hover a parent to reveal its children. Keyboard users can Tab to a parent (it has `tabindex="0"`) to expand it via focus.

## Accessibility
- Parents with children are focusable using `tabindex="0"`.
- `:focus-within` mirrors the hover behavior for keyboard users.
- Consider adding ARIA roles/attributes if you evolve this into a production widget (e.g., `role="tree"`, `role="treeitem"`).

## Browser Support
- Uses modern CSS, including `:has()` for the caret indicator. The tree interaction itself (hover/focus to reveal children) works without `:has()`; only the caret affordance depends on it.

## Project Structure
- `index.html` — Single‑file demo with styles and a tiny touch helper.
- `README.md` — You are here.

## Notes
- This is a minimal UI demo; extend as needed (ARIA, animations, theming).
- No additional tooling or frameworks required.

