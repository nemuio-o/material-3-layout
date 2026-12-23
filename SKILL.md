---
name: material-3-layout
description: Design and audit responsive and adaptive layouts using Google Material Design 3 (M3). Use when implementing M3 Breakpoints (Compact, Medium, Expanded, Large, Extra-large), Canonical layouts (List-detail, Feed, Supporting pane), M3 Spacing tokens (Space 0 to Space 450), Density scales (0 to -3), 48dp touch targets, RTL mirroring, or Jetpack Compose Material 3 Adaptive scaffolds.
license: MIT
metadata:
  author: nemuio-o
  version: "1.0.0"
  source: "https://m3.material.io/foundations/layout/layout-overview"
---

# material-3-layout

Apply Google Material Design 3 (M3) adaptive layout, 5-tier width breakpoints, canonical pane structures, spacing tokens, and density rules.

## When to Use

- Structuring responsive or adaptive screens across phones, foldables, tablets, and desktops
- Mapping navigation components (Navigation bar vs. Navigation rail vs. Expanded rail) across breakpoints
- Implementing List-detail, Feed, or Supporting pane canonical layouts in Android, Compose, Flutter, or Web
- Applying M3 Spacing tokens (`Space 0` to `Space 450`) and Density scales (`0` to `-3`) while preserving `48 x 48 dp` targets

## Core Principles

1. **Adapt to window size, never physical device type**: Never branch on `isTablet` or screen hardware. Foldables, split-screen, and ChromeOS windows change window width independently of device form factor.
2. **Use M3's updated terminology**: M3 renamed "Window size classes" to **Breakpoints** and "Responsive layout" to **Adaptive design**.
3. **Transform layouts with 5 deliberate operations**: When crossing a breakpoint, apply **Reveal**, **Divide**, **Resize**, **Reposition**, or **Swap** (only between functionally equivalent components).
4. **Keep density opt-in**: Never auto-switch density when window size or orientation changes. High-density modes must be explicitly chosen by the user.

## Breakpoints Reference

### Width Breakpoints (All Platforms)

| Breakpoint | Width Range | Recommended Panes | Primary Navigation Swap |
| --- | --- | --- | --- |
| Compact | `0 - 599 dp` | 1 pane | Bottom navigation bar |
| Medium | `600 - 839 dp` | 1 pane (recommended) or 2 panes | Collapsed or modal navigation rail (or bottom nav bar) |
| Expanded | `840 - 1199 dp` | 2 panes | Navigation rail (expanded or collapsed) |
| Large | `1200 - 1599 dp` | 2 panes | Expanded navigation rail |
| Extra-large | `1600+ dp` | 1 to 3 panes (3 recommended) | Modal or standard expanded navigation rail |

### Height Breakpoints (Android Adaptive)

| Height Breakpoint | Height Range | Typical Context |
| --- | --- | --- |
| Compact height | `< 480 dp` | Landscape phones (avoid 2-pane split even if width is Medium) |
| Medium height | `480 - 899 dp` | Portrait phones and landscape tablets |
| Expanded height | `>= 900 dp` | Portrait tablets and desktop displays |

## Base Unit, Spacing Tokens, and Density

- **Base unit**: `1 dp = 1 px` at `160 dpi` (`dp = width_px * 160 / dpi`). Line length should remain **40-60 characters per line** across all breakpoints.
- **M3 Spacing Tokens** (`m3.material.io/styles/spacing/tokens`, 8dp = `Space 100`):

| Token | Value | Token | Value |
| --- | --- | --- | --- |
| `Space 0` | `0 dp` | `Space 175` | `14 dp` |
| `Space 25` | `2 dp` | `Space 200` | `16 dp` |
| `Space 50` | `4 dp` | `Space 250` | `20 dp` |
| `Space 75` | `6 dp` | `Space 300` | `24 dp` |
| `Space 100` | `8 dp` | `Space 400` | `32 dp` |
| `Space 125` | `10 dp` | `Space 450` | `36 dp` |
| `Space 150` | `12 dp` | - | - |

- **Density scale (`0`, `-1`, `-2`, `-3`)**: Each negative step reduces vertical padding and component height by `4 dp` increments without shrinking text size.
- **Minimum touch target**: **`48 x 48 dp`** (`48 x 48 CSS px` on Web). Even when visual icons are smaller or density is increased, keep interactive hit targets at least `48 x 48 dp`. The settings control that resets density must always remain at default `48 x 48` target size.

## Canonical Layouts

| Pattern | Compact (`0-599dp`) | Medium (`600-839dp`) | Expanded / Large / Extra-large (`840dp+`) | Key Behavioral Rules |
| --- | --- | --- | --- | --- |
| **List-detail** | 1 pane (List or Detail) | 1 pane (recommended) or 2 panes | 2 panes side-by-side | Show Back button only in 1-pane Detail; show Selected state on List only in 2-pane mode; preserve scroll and read state across transitions |
| **Feed** | Single vertical column (full-width cards) | Multi-column grid | More columns, then wider cards on Large/XL | Auto-reflow on rotation, fold/unfold, or window resize |
| **Supporting pane** | Below primary (flexible width) or Bottom sheet | Below primary (flexible width) | Leading or trailing side, fixed **`360 dp`** width | Use for contextual secondary info only; use List-detail for parent-child hierarchies |

All three canonical layouts must mirror horizontally in **RTL** locales.

## Implementation Notes (Jetpack Compose / Android)

- Use `ListDetailPaneScaffold` and `SupportingPaneScaffold` from `androidx.compose.material3.adaptive` (Compose Material 3 1.5.0 stable integrates Navigation 3 adaptive support).
- When computing window size classes on Compose, enable `supportLargeAndXLargeWidth = true` to unlock Large (`1200dp`) and Extra-large (`1600dp`). Note that older `currentWindowAdaptiveInfo()` signatures are transitioning to V2 APIs.
- For Android Views, use Jetpack WindowManager `WindowSizeClass#compute()`.

## Verification Checklist

- [ ] Breakpoint logic uses all 5 width tiers (and height tier on mobile landscape) with zero device-type checks
- [ ] All interactive elements keep `>= 48 x 48 dp` (`48 x 48 CSS px`) touch targets
- [ ] Navigation swaps cleanly between Navigation bar (Compact) and Navigation rail (Medium+)
- [ ] List-detail shows Back button only in 1-pane and Selected state only in 2-pane
- [ ] Supporting pane switches to `360 dp` side pane at `>= 840 dp` and mirrors cleanly in RTL
- [ ] Text line length stays within 40-60 characters across breakpoints

## Gotchas

- **Do not swap non-equivalent components**: Swapping a Button into a Chip or Menu across breakpoints violates M3 equivalence rules.
- **Do not leave Detail blank on fold/unfold**: When transitioning between 1-pane and 2-pane, display the selected Detail if an item is active; if none is selected, show List in 1-pane and an explicit empty/placeholder state in the 2-pane Detail region.
- **Do not confuse M2 and M3 specs**: M2 used legacy 4/8/12-column grids and older breakpoints. Ground new work in M3 Breakpoints (`m3.material.io/foundations/layout/breakpoints`) and M3 Spacing tokens (`m3.material.io/styles/spacing/tokens`).

## Primary Sources

- [Layout Overview - Material Design 3](https://m3.material.io/foundations/layout/layout-overview)
- [Breakpoints - Material Design 3](https://m3.material.io/foundations/layout/breakpoints)
- [Spacing Tokens - Material Design 3](https://m3.material.io/styles/spacing/tokens)
- [Density - Material Design 3](https://m3.material.io/foundations/layout/grids-spacing/density)
- [Canonical Layouts: List-detail, Feed, Supporting pane](https://m3.material.io/foundations/layout/canonical-examples/list-detail)
- [Use window size classes - Android Developers](https://developer.android.com/develop/adaptive-apps/guides/use-window-size-classes)
