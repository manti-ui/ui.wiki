# Repository documentation

Use the public [documentation site](https://manti.design) when building an app
with Mantı UI. The files in this folder describe the repository and its stable
design contracts.

| Document                                  | Use it for                                   |
| ----------------------------------------- | -------------------------------------------- |
| [Vision](#vision)                     | Product principles and current scope         |
| [Architecture](./architecture.md)         | Package ownership and component structure    |
| [Design system](./design-system.md)       | Visual foundations and public theme controls |
| [Styling](./styling.md)                   | CSS, tokens, variants, Tailwind, and motion  |
| [Component tokens](./component-tokens.md) | Generated per-component token reference      |
| [Zag.js coverage](./zag-coverage.md)      | Adapter status and backlog rules             |

For coding agents, start with the docs site's static
[`llms.txt`](../packages/docs/public/llms.txt).

## Vision

Mantı UI should feel simple, adaptable, and calm.

### Principles

- **Adaptable:** components compose without forcing a product style.
- **Content-friendly:** components accept varied content without brittle layout
  assumptions.
- **Smooth:** state changes are responsive, predictable, and quiet.
- **Distinct but familiar:** the system has a recognizable material without
  inventing unfamiliar interaction patterns.
- **Accessible by default:** public components target WCAG 2.2 AA and include
  keyboard, focus, and screen-reader behavior.

### Scope

Mantı UI currently ships a React renderer over framework-agnostic tokens, CSS,
and behavior. The component catalog covers common actions, forms, navigation,
overlays, feedback, data display, and layout.

Future framework renderers may reuse the same lower-level contracts.
Iconography remains application-owned.