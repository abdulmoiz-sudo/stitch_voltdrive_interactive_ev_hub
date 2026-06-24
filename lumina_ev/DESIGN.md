---
name: Lumina EV
colors:
  surface: '#0d1515'
  surface-dim: '#0d1515'
  surface-bright: '#333b3b'
  surface-container-lowest: '#080f10'
  surface-container-low: '#151d1e'
  surface-container: '#192122'
  surface-container-high: '#232b2c'
  surface-container-highest: '#2e3637'
  on-surface: '#dce4e4'
  on-surface-variant: '#b9cacb'
  inverse-surface: '#dce4e4'
  inverse-on-surface: '#2a3232'
  outline: '#849495'
  outline-variant: '#3a494b'
  surface-tint: '#00dbe7'
  primary: '#e1fdff'
  on-primary: '#00363a'
  primary-container: '#00f2ff'
  on-primary-container: '#006a71'
  inverse-primary: '#00696f'
  secondary: '#c3c6cf'
  on-secondary: '#2d3137'
  secondary-container: '#454950'
  on-secondary-container: '#b5b8c1'
  tertiary: '#f5f7ff'
  on-tertiary: '#213145'
  tertiary-container: '#ccdcf6'
  on-tertiary-container: '#516177'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#74f5ff'
  primary-fixed-dim: '#00dbe7'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f54'
  secondary-fixed: '#dfe2eb'
  secondary-fixed-dim: '#c3c6cf'
  on-secondary-fixed: '#181c22'
  on-secondary-fixed-variant: '#43474e'
  tertiary-fixed: '#d3e4fe'
  tertiary-fixed-dim: '#b7c8e1'
  on-tertiary-fixed: '#0b1c30'
  on-tertiary-fixed-variant: '#38485d'
  background: '#0d1515'
  on-background: '#dce4e4'
  surface-variant: '#2e3637'
typography:
  display-lg:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Sora
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.2'
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style
The design system is engineered to evoke the feeling of a premium, high-performance electric vehicle cockpit. The brand personality is **Advanced, Sustainable, and Precise**, targeting a demographic that values technological edge and environmental stewardship. 

The visual style is a sophisticated blend of **Glassmorphism** and **Futuristic Minimalism**. It utilizes deep layers of transparency and "frosted" surfaces to create a sense of lightness and aerodynamics. To reflect the "Electric" nature of the brand, the UI employs subtle glowing accents and high-fidelity gradients that simulate light passing through ionized gas or polished glass. Every interaction should feel instantaneous and fluid, mirroring the torque and silence of an EV drivetrain.

## Colors
This design system operates on a **Primary Dark Mode** architecture. The palette is anchored by **Deep Midnight Blue (#0A0E14)** to provide a canvas that absorbs light, allowing interactive elements to stand out.

- **Primary (Electric Cyan):** Used for critical actions, active states, and "energy" indicators. It should have a subtle outer glow (0px 0px 8px) in high-priority contexts.
- **Secondary (Midnight):** The core background and container color.
- **Neutral (Slate Gray):** Used for non-interactive text and structural borders.
- **Surface Strategy:** Backgrounds utilize a semi-transparent blur (Backdrop Filter: 20px) to maintain the glassmorphic aesthetic without sacrificing legibility.

## Typography
The typography is split into three functional roles:
1. **Headlines (Sora):** A bold, geometric sans-serif with a wide stance that conveys industrial strength and modern precision.
2. **Body (Hanken Grotesk):** A clean, contemporary sans-serif optimized for high readability against dark backgrounds.
3. **Data/Labels (JetBrains Mono):** A technical, monospaced font used for vehicle telemetrics, charging percentages, and technical specifications to reinforce the high-tech, developer-grade engineering behind the platform.

All headings should favor a tight letter-spacing for a more aggressive, high-end look, while labels should be tracked out for clarity.

## Layout & Spacing
The design system employs a **Fluid-Fixed Hybrid Grid**. Content is housed in a 12-column grid on desktop with generous 64px margins to create an "expansive" and "premium" feel. 

Spacing follows a strict **8px base unit**. Layouts should favor asymmetrical compositions and large negative spaces to avoid visual clutter, reflecting the minimalist interior of a luxury EV. On mobile, margins shrink to 20px, and complex data tables should reflow into card-based layouts using vertical stacking. Elements should utilize "Safe Zones"—internal padding of at least 24px—to ensure the glassmorphic background blurs do not interfere with content edge clarity.

## Elevation & Depth
Elevation is expressed through **Backdrop Blurs and Inner Glows** rather than traditional drop shadows.

- **Level 1 (Base):** Solid Midnight Blue background.
- **Level 2 (Panels):** 60% opacity Midnight Blue with a 20px backdrop blur and a 1px border at 10% white.
- **Level 3 (Modals/Popovers):** 80% opacity Midnight Blue with a 40px backdrop blur and a "Subtle Glow" border (1px solid #00F2FF at 30% opacity).

Depth is further enhanced by using **Ambient Occlusion**: extremely soft, large-radius shadows (60px blur, 0.4 alpha) that are tinted with the primary Cyan color to simulate light reflecting off a dark surface.

## Shapes
The shape language uses **Medium Roundedness (8px - 24px)** to strike a balance between friendly sustainability and sharp technical precision. 

- **Standard Elements:** 8px radius (Buttons, Input Fields).
- **Large Containers:** 16px radius (Cards, Dashboard widgets).
- **Floating Actions:** 24px or Pill-shaped (Status indicators, secondary chips).

Avoid sharp 0px corners, as they feel too aggressive; avoid full pill shapes for primary structural containers, as they can feel too casual for a premium brand.

## Components
### Buttons
Primary buttons use the **Electric Cyan Gradient** with white text for maximum contrast. They should feature a "Corona Glow" on hover—a subtle outer shadow of the same color. Secondary buttons use a "Ghost" style: a 1px cyan border with a transparent, blurred background.

### Input Fields
Inputs are dark with a 1px Slate Gray border. Upon focus, the border transitions to Electric Cyan, and the background blur intensity increases. Labels are rendered in **JetBrains Mono** above the field.

### Cards
Cards are the primary vehicle for information. They must use the **Glassmorphism** stack: Semi-transparent background, backdrop-filter: blur, and a subtle top-to-bottom stroke gradient (White 20% to Transparent) to simulate a light source from above.

### Telemetry Chips
Small, data-dense indicators used for range (km), battery level (%), and speed. These use monospaced typography and high-contrast colors (e.g., Green for charging, Cyan for active) to ensure they are glanceable at high speeds.

### Gauges & Progress
Use circular, high-fidelity stroke animations for charging and power usage. Gradients should flow along the path of the stroke to simulate movement.