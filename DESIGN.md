---
name: Gyeongnam Iljogak
colors:
  surface: '#faf8ff'
  surface-dim: '#d2d9f4'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f3ff'
  surface-container: '#eaedff'
  surface-container-high: '#e2e7ff'
  surface-container-highest: '#dae2fd'
  on-surface: '#131b2e'
  on-surface-variant: '#3d4947'
  inverse-surface: '#283044'
  inverse-on-surface: '#eef0ff'
  outline: '#6d7a77'
  outline-variant: '#bcc9c6'
  surface-tint: '#006a61'
  primary: '#00685f'
  on-primary: '#ffffff'
  primary-container: '#008378'
  on-primary-container: '#f4fffc'
  inverse-primary: '#6bd8cb'
  secondary: '#855300'
  on-secondary: '#ffffff'
  secondary-container: '#fea619'
  on-secondary-container: '#684000'
  tertiary: '#006194'
  on-tertiary: '#ffffff'
  tertiary-container: '#007bb9'
  on-tertiary-container: '#fdfcff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#89f5e7'
  primary-fixed-dim: '#6bd8cb'
  on-primary-fixed: '#00201d'
  on-primary-fixed-variant: '#005049'
  secondary-fixed: '#ffddb8'
  secondary-fixed-dim: '#ffb95f'
  on-secondary-fixed: '#2a1700'
  on-secondary-fixed-variant: '#653e00'
  tertiary-fixed: '#cce5ff'
  tertiary-fixed-dim: '#93ccff'
  on-tertiary-fixed: '#001d31'
  on-tertiary-fixed-variant: '#004b73'
  background: '#faf8ff'
  on-background: '#131b2e'
  surface-variant: '#dae2fd'
typography:
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 30px
    fontWeight: '700'
    lineHeight: 38px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.02em
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: -0.015em
  title-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 17px
    fontWeight: '600'
    lineHeight: 24px
    letterSpacing: -0.01em
  title-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 15px
    fontWeight: '600'
    lineHeight: 22px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: -0.005em
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: 0em
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
    letterSpacing: 0em
  label-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 18px
    letterSpacing: 0em
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
    letterSpacing: 0.02em
  numeric-currency:
    fontFamily: Plus Jakarta Sans
    fontSize: 22px
    fontWeight: '800'
    lineHeight: 28px
    letterSpacing: -0.03em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 0.75rem
  margin: 1rem
  gutter-desktop: 1.5rem
  margin-desktop: 2rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 0.75rem
  space-lg: 1rem
  space-xl: 1.5rem
---

## Brand & Style

This design system serves a regional hyper-local micro-work matching ecosystem connecting micro-retail merchants and skilled women seeking flexible workforce re-entry in Gyeongnam. 

### Brand Character & Values
- **Local Reliability & Institutional Trust:** Evokes the institutional safety of public-backed initiatives coupled with the friction-free efficiency of modern financial apps.
- **Empathetic Warmth & Inclusivity:** Welcoming, non-intimidating, and respectful of fragmented time availability.
- **Micro-Precision:** Clear visual representation of 1-hour unit modular tasks ("work shards"), costs, and time slots.

### Design Movement: Modern Civic-Fintech (Toss & Karrot Business Influence)
The aesthetic combines warm, clean utility with high-contrast readability and physical visual metaphors (chunky time blocks, distinct ticket-style job cards, and clear metric counters). It strips out decorative clutter in favor of scannable, high-density transactional clarity built mobile-first around a standard 390px viewport.

## Colors

The palette balances public trustworthiness, civic vitality, and instant operational feedback.

### Functional Roles
- **Primary Deep Teal (`#0D9488`, Dark accent `#0F766E`):** Represents verified stability, matching security, and primary actions (e.g., matching acceptance, main CTA buttons).
- **Secondary Amber/Warm Orange (`#F59E0B`):** Denotes micro-work tags, urgency cues, active session badges, and hourly highlight callouts.
- **Tertiary Sky Blue (`#0284C7`):** Reserved for time-slot selectors, informational notices, and secondary system prompts.
- **Neutral Slate Tier:**
  - Ink Base: `#0F172A` (Headlines, crucial financial sums)
  - Slate Body: `#334155` (Body descriptions, sub-labels)
  - Slate Muted: `#64748B` (Inactive states, placeholders, timestamp metadata)
  - Surface Neutral: `#F8FAFC` (Canvas background)
  - Container Neutral: `#F1F5F9` (Card tracks, unselected time-slots, masked blocks)
- **Status Colors:**
  - Success / Matched: `#10B981` (Approval tags, completed hour validation)
  - Error / Revision Needed: `#EF4444` (Disputes, schedule clash, missed deadline)

## Typography

The type scale emphasizes crisp numerical and tabular scannability, critical for wage figures, matching ratios, and hour intervals. 

- Use `Plus Jakarta Sans` for Latin letters and system metrics, falling back to system Korean glyphs (`Pretendard`, Apple SD Gothic Neo, or Malgun Gothic) with matching weight metrics.
- Enforce strict tabular figures (`tnum`) across time displays, hourly rates, and matching metrics.
- Keep `numeric-currency` distinct from general body text to guarantee instantaneous visual scanning of wage guarantees.

## Layout & Spacing

The platform is designed mobile-first targeting a 390px screen canvas with a 4-column fluid layout. On tablet and desktop displays, the canvas restricts to a centered mobile container or dual-pane workspace (matching feed on the left, timetable inspector on the right).

- **Mobile (Base 390px):** 4 columns, `margin`: 16px (`1rem`), `gutter`: 12px (`0.75rem`).
- **Desktop/Tablet Reflow:** Max container width 480px for consumer flows; 960px 12-column layout with 24px margins for the administrative and merchant dashboards.
- **Rhythm Rules:** Vertical stacks strictly abide by 4px baseline increments. Interactive touch targets maintain a minimum vertical hit footprint of 48px.

## Elevation & Depth

This design system uses subtle surface contrast combined with diffuse, low-saturation ambient shadows rather than heavy drop shadows.

- **Level 0 (Flat Surface):** `#F8FAFC` base screen canvas.
- **Level 1 (Card & Block Tier):** `#FFFFFF` background with a crisp border (`1px solid #E2E8F0`) and an ambient shadow: `box-shadow: 0 2px 8px -2px rgba(15, 23, 42, 0.05)`.
- **Level 2 (Interactive Floating Modules / Time Blocks):** `box-shadow: 0 4px 14px -3px rgba(13, 148, 136, 0.12)`, paired with a tinted rim (`1px solid rgba(13, 148, 136, 0.15)`).
- **Level 3 (Modals, Bottom Sheets & Sticky Floating Bars):** `box-shadow: 0 12px 32px -4px rgba(15, 23, 42, 0.14)`.

## Shapes

The roundedness strategy uses friendly, approachable curves without sliding into playful childishness. 

- **Level 2 (Rounded):** Standard interactive surfaces, task cards, and schedule segments feature an 8px (`0.5rem`) corner radius.
- **Large Surfaces (`rounded-lg`):** Main listing cards, dialog overlays, and timetable sheets use 16px (`1rem`).
- **Status Pills & Shard Chips:** Completely rounded pill shapes (`9999px`) are reserved for filter criteria, status badges, and 1-hour unit tags.

## Components

### Buttons
- **Primary Action (Instant Match / Accept Shard):** Full-width or inline-flex, 48px height, `#0D9488` background, `#FFFFFF` text, `rounded-lg` (16px), font `label-lg`. Active tap state dims to `#0F766E`.
- **Secondary (Direct Inquire / Save):** `#F1F5F9` surface with `#334155` text, zero shadow, borderless.
- **Urgent / Counter-Offer:** Outlined button with 1.5px solid `#F59E0B` and matching text color.

### 1-Hour Shard Badges (일조각 태그)
- Compact pill-shaped chip (`height: 28px`, `padding: 0 10px`).
- Inactive state: `#F1F5F9` background, `#64748B` label.
- Available/Active state: Pale teal background (`#CCFBF1`), deep teal text (`#0F766E`), featuring a mini clock or calendar glyph preceding the time range (e.g., `10:00 - 11:00`).

### Interactive Timetable Grid
- An hourly matrix display divided into 60-minute interactive columns/cells.
- Selected shards toggle between empty slate tracks and active `#0D9488` blocks with crisp white tick marks.
- Unavailable blocks use a cross-hatch or muted `#E2E8F0` pattern with lock icon.

### De-identified Masking Viewer (비식별화 마스킹)
- Displays candidate profile details with protective masking applied (e.g., `김*희 · 창원 성산구`).
- Uses a frosted badge styling (`background: #F8FAFC`, border: `1px dashed #CBD5E1`) paired with a tooltip indicating verification through regional civic authentications.

### Real-Time Cost Comparison Bar
- Split progress bar contrasting standard minimum wage burdens vs. exact AI micro-work efficiency.
- Top bar uses `#0D9488` (Shard total) over a `#E2E8F0` track (traditional full-day cost), with numerical variance rendered using `numeric-currency` in `#0F766E`.

### Demo Preset Bar
- Fixed top or bottom floating bar with segmented pill controls enabling single-tap persona switches (e.g., "스토어 대표 모드", "경남 인재 모드").
- Styled in dark semi-translucent slate (`rgba(15, 23, 42, 0.9)`) with white micro-labels and `#F59E0B` accent dots.