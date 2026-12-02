# Ariviti Web Component Library

Framework-agnostic UI components for Ariviti's site, app, and internal tools. React and Vue versions render identical output because both use the same `tokens/components.css`.

## Structure

```
Web_Component_Library/
├── tokens/
│   ├── tokens.css        # Design tokens: color, type, spacing, radius, motion
│   └── components.css    # Component styles — consumed by both React and Vue
├── react/
│   ├── Button.jsx
│   ├── Card.jsx
│   ├── Badge.jsx
│   ├── TextField.jsx
│   ├── Nav.jsx
│   └── Alert.jsx
├── vue/
│   ├── Button.vue
│   ├── Card.vue
│   ├── Badge.vue
│   ├── TextField.vue
│   ├── Nav.vue
│   └── Alert.vue
└── demo/
    └── index.html         # Static proof page — open directly in a browser
```

## Usage

**React**
```jsx
import Button from "./react/Button.jsx";
import Card from "./react/Card.jsx";

<Card eyebrow="Case Study" title="40% faster claims triage">
  A regional insurer cut manual review time using Ariviti's governed AI model.
</Card>
<Button variant="primary" onClick={handleClick}>Book a demo</Button>
```

**Vue**
```vue
<script setup>
import Button from "./vue/Button.vue";
import Card from "./vue/Card.vue";
</script>

<template>
  <Card eyebrow="Case Study" title="40% faster claims triage">
    A regional insurer cut manual review time using Ariviti's governed AI model.
  </Card>
  <Button variant="primary" @click="handleClick">Book a demo</Button>
</template>
```

Each component file imports `tokens/components.css` itself. If a page uses many components, import it once globally (for example, in the root layout) to avoid duplicate `<style>` injection.

## Components in this release

| Component | Variants / states |
|---|---|
| **Button** | primary, secondary, ghost · sm/md/lg · disabled |
| **Card** | static or interactive (hover-lift), optional eyebrow/title |
| **Badge** | neutral, brand, info, success, warning, danger |
| **TextField** | label, helper text, error state, required marker, full ARIA wiring |
| **Nav** | brand mark, link list with active state, action slot |
| **Alert** | info, success, warning, danger · icon + title + body |

## Design tokens

`tokens.css` defines primitives (`--ariviti-orange-500`, `--ariviti-indigo-700`, etc.) and the semantic aliases components use (`--color-brand-primary`, `--color-text-secondary`, etc.). To extend the palette or retheme, edit token values only. Never edit component CSS.

Fonts (Space Grotesk / Plus Jakarta Sans) are referenced by name, with a system-font fallback. Load the webfonts in your app's `<head>` (for example, Google Fonts or self-hosted `@font-face`). The library does not load fonts, so it works with any framework or build tool.

## Known limitation in this QA pass

The static demo screenshot shows the nav links with no gaps. It was rendered with wkhtmltoimage, a legacy WebKit engine without CSS flexbox `gap` support (browsers added it around 2020). Current browsers (Chrome, Firefox, Safari, Edge) render `.ar-nav__links` correctly. This is a QA-tool issue, not a code defect.
