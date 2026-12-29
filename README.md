# Design system

A small, framework-agnostic design foundation for personal projects. The first
release provides CSS design tokens and reusable styles for common interface
elements. It has no runtime or framework dependencies.

## Use it in a project

Install this folder as a local npm package (replace the example path with its
location on your machine):

```sh
npm install "C:\path\to\design-system"
```

Load the stylesheet once from your app's global entry point:

```js
import 'design-system/styles.css';
```

For Angular, add `design-system/styles.css` to the `styles` array in
`angular.json`, or import it from the global stylesheet. In React and Vue,
import it from the app entry point (for example, `main.tsx` or `main.ts`). In
Next.js, import it from the root layout (`app/layout.tsx`) or `pages/_app.tsx`.
These options work with the Angular, Vite, and Next.js build pipelines.

For a plain JavaScript app without a bundler, serve the package's `src` folder
as static files and add
`<link rel="stylesheet" href="/design-system/index.css">` to the page. Keep the
CSS files together so the stylesheet's relative imports resolve.

To use only the tokens, import `design-system/tokens.css` instead. The main
stylesheet already includes the tokens.

## Tokens and themes

Use semantic CSS variables so components can respond to a theme:

```css
.my-panel {
  color: var(--ds-color-text);
  background: var(--ds-color-surface);
  padding: var(--ds-space-4);
  border-radius: var(--ds-radius-md);
}
```

The default theme is light. Add `data-theme="dark"` to the document root or an
element to apply the dark theme within that scope:

```html
<html data-theme="dark">
```

## Styled elements

The stylesheet provides optional classes for buttons, form controls, cards,
badges, and alerts. These are ordinary HTML elements with CSS classes, so they
can be used from any framework:

```html
<button class="ds-button ds-button--primary" type="button">Save</button>
<label class="ds-label" for="email">Email</label>
<input class="ds-input" id="email" type="email">
<section class="ds-card">...</section>
```

Use native semantic elements and their built-in accessibility behavior. The
styles do not add JavaScript behavior or replace framework components.

## Design principles

- Keep shared visual decisions in semantic tokens.
- Keep styles framework-independent and opt-in via `ds-` classes.
- Support project-specific branding by overriding CSS variables.
- Add framework-specific component packages only when repeated project needs
  justify them.
