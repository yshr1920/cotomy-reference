---
title: Release Notes
description: Cotomy version history and architectural milestones.
---

# Release Notes

Cotomy version history and architectural milestones.

### v3.0.1 (2026-12-19)

Package: [npm](https://www.npmjs.com/package/cotomy/v/3.0.1)
Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v3.0.1.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v3.0.1.tar.gz)

- **Security fix:** Fixed a potential DOM XSS risk in the `mail`, `tel`, and `url` renderers when rendering untrusted values.
- The same potential risk has also been reported in v2.0.7. Users of v3.0.0 and v2.0.7 are encouraged to upgrade to v3.0.1 or later.
- Only the latest release is supported. The v2.x line is no longer maintained and will not receive a backported fix for this issue.
- When upgrading from v2.x, source builds require Node.js 22.12.0 or later, as introduced in v3.0.0.

### v3.0.0 (2026-12-19)

Package: [npm](https://www.npmjs.com/package/cotomy/v/3.0.0)
Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v3.0.0.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v3.0.0.tar.gz)

- Upgraded the build toolchain to TypeScript 7.1.2 and ts-loader 10.
- **Breaking change for source builds:** Node.js 22.12.0 or later is now required.
- No changes to the public API or runtime behavior compared with v2.0.7.

### v2.0.7 (2026-09-12 04:46 UTC)

Package: [npm](https://www.npmjs.com/package/cotomy/v/2.0.7)
Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v2.0.7.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v2.0.7.tar.gz)

**Security notice:** A potential DOM XSS risk has been reported in the `mail`, `tel`, and `url` renderers when rendering untrusted values. Upgrade to v3.0.1 or later. The v2.x line is no longer maintained and will not receive a fix for this issue.

- Fixed form cleanup when an ancestor element is removed, including removal through a plain DOM ancestor.
- Updated `CotomyWindow` to notify tracked descendants of removal, deduplicate notifications, and dispatch non-bubbling `removed` events so parent handlers are not invoked again for child removals.
- Updated `CotomyPageController` to unregister forms using their registration ID while preserving a replacement form registered with the same ID.
- Added regression coverage for direct and ancestor removal, duplicate notifications, reattached ancestors, moving descendants, and replacement forms.

### v2.0.6 (2026-08-23 12:17 UTC)

Package: [npm](https://www.npmjs.com/package/cotomy/v/2.0.6)
Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v2.0.6.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v2.0.6.tar.gz)

- Added an explicit `rootDir: "./src"` to the base `tsconfig.json` for TypeScript 6 compatibility.

### v2.0.5 (2026-06-02 14:22 UTC)

Package: [npm](https://www.npmjs.com/package/cotomy/v/2.0.5)
Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v2.0.5.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v2.0.5.tar.gz)

- Updated `CotomyViewRenderer.applyAsync` to accept either a `CotomyApiResponse` or a plain object payload.
- Kept `CotomyApiResponse` availability checks for API responses while allowing direct object rendering for manually loaded data.
- Improved `CotomyPageController` page restoration so `restoreAsync()` also runs when the navigation entry type is `back_forward`, not only when `pageshow.persisted` is true.
- Added regression coverage for BFCache/page restoration detection.

### v2.0.4 (2026-05-06 13:32 UTC)

Package: [npm](https://www.npmjs.com/package/cotomy/v/2.0.4)
Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v2.0.4.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v2.0.4.tar.gz)

- Improved scoped CSS handling in `CotomyElement`.
- Automatically prefixes every selector with the element scope when `[root]` is omitted, instead of only prefixing the first rule.
- Preserves explicit `[root]` selectors and scopes nested style rules inside `@media`, `@supports`, `@container`, `@layer`, and `@document` while leaving non-style at-rules such as `@keyframes` unchanged.
- Added regression coverage for multi-selector scoped CSS, nested rules, and non-style at-rule preservation.

### v2.0.3 (2026-04-30 03:49 UTC)

Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v2.0.3.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v2.0.3.tar.gz)

- Completed bind type renderer lookup fixes for overridden renderer maps.
- Kept custom `data-cotomy-bindtype` matching case-insensitive during primitive binding.
- Supersedes v2.0.2, which briefly covered only part of this lookup path. v2.0.3 is the recommended v2 patch target.

### v2.0.1 (2026-04-04 12:48 UTC)

Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v2.0.1.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v2.0.1.tar.gz)

- Updated README with Node.js 20.19.0+ requirements and v2 release notes.

### v2.0.0 (2026-04-04 12:43 UTC)

Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v2.0.0.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v2.0.0.tar.gz)

- Updated core development dependencies, including TypeScript 6, Vitest 4, jsdom 29, and webpack-cli 7.
- Switched internal DOM identity generation from `cuid` to `@paralleldrive/cuid2`.
- Added explicit `rootDir` settings for TypeScript 6 build compatibility.

### v1.0.5 (2026-02-21 14:54 UTC)

Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v1.0.5.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v1.0.5.tar.gz)

- Added timezone-aware `utc` and `date` rendering in `CotomyViewRenderer`, including explicit `Z` offset handling and ancestor `data-cotomy-timezone` lookup.

### v1.0.4 (2026-02-21 06:43 UTC)

Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v1.0.4.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v1.0.4.tar.gz)

- Added page-level default bind-name-generator support for `CotomyEntityFillApiForm` and `CotomyViewRenderer`.

### v1.0.3 (2026-02-20 15:37 UTC)

Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v1.0.3.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v1.0.3.tar.gz)

- Restored attached-state semantics and added `isConnected` handling.

### v1.0.2 (2026-02-20 13:24 UTC)

Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v1.0.2.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v1.0.2.tar.gz)

- Updated attached-state detection to use `Node.isConnected`.
- Expanded and refined reference-site docs (overview/release notes, class index, navigation, SEO, and policy pages).

### v1.0.1 (2026-02-09 13:03 UTC)

Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v1.0.1.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v1.0.1.tar.gz)

- Fixed keepalive option handling.
- Updated reference-site docs and build configuration (TypeScript 5.8.x, sitemap, overview/comparison, and support info).

### v1.0.0 (2026-02-07 15:30 UTC)

Downloads: [ZIP](https://github.com/yshr1920/cotomy/archive/refs/tags/v1.0.0.zip) | [TAR.GZ](https://github.com/yshr1920/cotomy/archive/refs/tags/v1.0.0.tar.gz)

- Released 1.0.0.
- Updated README and reference URL guidance for the stable line.
