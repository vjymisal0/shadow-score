# Changelog

## 1.2.0

- Stricter check: `options` that is not an object now rejects with a `TypeError`. Before, `analyzeShadow(image, 0.9)` and `hasShadow(image, '0.9')` ignored the value and used the default threshold of 0.2. `hasShadow(image, 0.9)` with a number still works, and so do `undefined` and `null`.
- `hasShadow` now follows `score >= threshold` for evenly lit images too. Before, an image with no variation gave `false` at `threshold: 0`, while every other image gave `true`.
- README: corrected statements the code does not support. `sharp` is a regular dependency that you do not install separately, dense text can raise the score, and a strong gradual change in light can be flagged. The example output now comes from a real run, and there are new notes on errors, transparency and dark objects.
- Set the package homepage to https://shadow-score.vijaymisal.tech.

## 1.1.5

- Update sharp to 0.35.6.
- README follows the package standard: default badge style, then License and Support as the last sections.
- LICENSE names Vijay Misal as the copyright holder.

## 1.1.4

- Set the npm `author` field to Vijay Misal (https://github.com/vjymisal0).

## 1.1.1

- Fixed TypeScript types for CommonJS consumers: `require` now resolves `dist/index.d.cts` instead of the ESM declarations ("masquerading as ESM" under `node16`/`nodenext`).
- Exposed `./package.json` in the exports map.

## 1.1.0

- Upgraded Sharp to 0.35.5.
- Raised the minimum supported Node.js version to 20.9 (Node 18 is end-of-life).
- Upgraded dev tooling (Vitest 5, TypeScript 5.9, tsup 8.5) and resolved all audit advisories.
- CI now tests on Node 22 and 24 and smoke-tests the packed package on Node 20.

## 1.0.3

- Upgraded Sharp to include current security fixes.

## 1.0.2

- Expanded API documentation and documented limitations.

## 1.0.0

- Documented package metadata and release baseline.
