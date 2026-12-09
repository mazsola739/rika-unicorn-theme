# Rika Unicorn Theme 🦄

Four color themes and a cute file icon theme for VS Code, colored from a unicorn, flowers and butterflies.

**[VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=mazsola739.rika-unicorn-theme)** · **[Showcase page](https://mazsola739.github.io/rika-unicorn-theme/)** · **[Download the .vsix](https://github.com/mazsola739/rika-unicorn-theme/releases/latest)**

![All four themes](images/themes.gif)

## Themes

- **Rika Unicorn Dark**: midnight blue with pink and gold
- **Rika Unicorn Light**: soft pink
- **Rika Butterfly Sky**: light blue
- **Rika Sweet Teal**: teal with pink accents

Plus **Rika Unicorn Icons**: 71 file and folder icons (flowers, butterflies, stars, and a unicorn for README files).

Every theme has rainbow bracket pairs, matching terminal colors, and code colors checked for WCAG contrast.

## Install

In VS Code, open Extensions (`Ctrl+Shift+X`), search for **Rika Unicorn** and click **Install**. Or run:

```bash
code --install-extension mazsola739.rika-unicorn-theme
```

Then:

1. `Ctrl+K Ctrl+T` → pick a Rika theme
2. `Ctrl+Shift+P` → *File Icon Theme* → *Rika Unicorn Icons*

## Screenshots

| Dark | Light |
|---|---|
| ![Rika Unicorn Dark](images/preview-dark.png) | ![Rika Unicorn Light](images/preview-light.png) |
| **Butterfly Sky** | **Sweet Teal** |
| ![Rika Butterfly Sky](images/preview-sky.png) | ![Rika Sweet Teal](images/preview-teal.png) |

![Rika Unicorn Icons](images/preview-icons.png)

## Tip: follow the system light/dark mode

```jsonc
"window.autoDetectColorScheme": true,
"workbench.preferredDarkColorTheme": "Rika Unicorn Dark",
"workbench.preferredLightColorTheme": "Rika Unicorn Light"
```

## Development

No dependencies to install: the build is plain Node.js (ES modules). Colors live in
`src/themes.mjs`, icons in `src/icons.mjs`.

```bash
npm run build
```

```bash
npm run package
```

- `npm run build` writes the themes, the icons, `preview/` and `site/`, then prints a contrast
  check (WCAG ratio of every code color against its background).
- `npm run package` builds, then zips everything into `rika-unicorn-theme-<version>.vsix` with a
  small dependency-free packager.
- `npm run publish:marketplace` publishes to the VS Code Marketplace with the official `vsce` tool.

To try a change right away, open the folder in VS Code and press `F5`
(*Try the theme (Extension Development Host)*).

## Showcase page

The page at <https://mazsola739.github.io/rika-unicorn-theme/> is `site/index.html`, written by
`npm run build` from `src/site.mjs`: the theme previews, palette, contrast table, icons and install
steps, all generated from the same code as the extension. Every push to `main` that changes
`site/` deploys it to GitHub Pages (`.github/workflows/pages.yml`).

## Structure

| Path | What it is |
|---|---|
| `src/themes.mjs` | The palette sampled from the artwork, and the four color themes built from it |
| `src/icons.mjs` | The SVG motifs (flower, daisy, tulip, butterfly, star, sparkle, heart, leaf, unicorn) and the icon theme |
| `src/preview.mjs` | A VS Code-like window for each theme, used by `preview/` and the showcase page |
| `src/site.mjs` | The showcase page, with its footer and Contact me window |
| `scripts/build.mjs` | `npm run build`: writes everything below and runs the contrast check |
| `scripts/pack.mjs` | `npm run package`: the `.vsix` packager |
| `scripts/make-icon.py` | Makes the extension icon `images/icon.png` from `art/unicorn.png` (needs Pillow) |
| `themes/`, `icons/` | Generated: the color themes and the icon theme VS Code loads |
| `preview/index.html` | Generated: a local preview of all themes and icons |
| `site/` | Generated `index.html` plus its self-hosted fonts: the showcase page |
| `images/` | The extension icon, the README screenshots and the showcase page pictures |

## Support

If the unicorn brightens your editor, you can [sponsor me](https://mazsola739.github.io/mazsola739/support/) 🦄 (GitHub Sponsors).

## License

The themes, the icons and the code are under the [MIT License](LICENSE). The unicorn picture
(`art/unicorn.png`, the extension icon `images/icon.png` and `images/hero.webp`) was made with AI and is not
covered by it.

---

Made by [mazsola739](https://mazsola739.github.io/mazsola739/).
