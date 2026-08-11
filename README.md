# Color Picker & Converter

Pick, convert, compare, and export colors with synchronized HEX, RGB, HSL, HSV, opacity, contrast, harmony, and palette controls.

[Features](#features) · [Usage](#usage) · [Run locally](#run-locally) · [Contributing](./.github/CONTRIBUTING.md) · [Licence](./LICENSE)

## Features

- Interactive saturation-and-brightness surface with hue and opacity sliders
- System colour input, direct HEX entry, and optional screen eyedropper
- Synchronized HEX, RGB, RGBA, HSL, and HSV values with individual or combined copying
- Editable RGB and HSL channels for precise numeric adjustments
- WCAG contrast ratios for AA large text, AA normal text, and AAA normal text with colour swapping and adjustment suggestions
- Clickable tints, shades, and complementary, analogous, or triadic harmony palettes
- Locally saved colours plus CSS and JSON palette downloads

## Screenshot

![Color Picker & Converter screenshot](./public/tool-preview.webp)

## Usage

1. Choose a colour on the visual surface, open the system picker, enter a HEX value, or use the screen eyedropper when available.
2. Fine-tune hue, saturation, brightness, opacity, RGB, or HSL values; every output format updates together.
3. Copy one format or all values, and save frequently used colours for the current browser.
4. Set a comparison colour, choose a WCAG target, and review or apply the suggested accessible adjustment.
5. Explore tints, shades, and harmony modes, then download the palette as CSS or JSON.

## Browser support

Works with current versions of Chrome/Chromium, Firefox, and Safari.

- The screen eyedropper is available only in browsers that implement the EyeDropper API; manual entry and the colour picker remain available everywhere.
- Copying a colour may require a user gesture or clipboard permission.

## Run locally

You’ll need Git, Corepack, and Node.js 22.13.x or 24.x.

```bash
git clone https://github.com/mjibulu/color-converter.git
cd color-converter
corepack enable
pnpm install --frozen-lockfile
pnpm run dev
```

Open the local URL shown in the terminal.

## Checks

```bash
pnpm run check
pnpm run verify
```

## Build

```bash
pnpm run build
```

The production files are created in `dist/` and can be hosted on GitHub Pages, Netlify, Cloudflare Pages, Vercel, or any static host.

## Privacy

The app runs in your browser and does not include analytics, ads, or telemetry.

This tool may store the following tool-specific keys locally: `color-converter:saved-colors:v1`.

This tool uses: Clipboard API, EyeDropper API, Blob downloads. Availability may vary by browser.

## Contributing

Issues and pull requests are welcome. See the [contribution guide](./.github/CONTRIBUTING.md) before submitting changes.

## Credits

Created by Mujeeb for [eBURP](https://eburp.com/).

## Licence

Licensed under the [MIT Licence](./LICENSE). Third-party dependencies keep their respective licences.
