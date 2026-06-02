---
name: Coastal Drift
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#41484c'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#71787d'
  outline-variant: '#c0c7cd'
  surface-tint: '#2f647d'
  primary: '#2f647d'
  on-primary: '#ffffff'
  primary-container: '#aee2ff'
  on-primary-container: '#30667e'
  inverse-primary: '#9acdea'
  secondary: '#615e58'
  on-secondary: '#ffffff'
  secondary-container: '#e7e2da'
  on-secondary-container: '#67645e'
  tertiary: '#4d616e'
  on-tertiary: '#ffffff'
  tertiary-container: '#c8deed'
  on-tertiary-container: '#4e626f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c1e8ff'
  primary-fixed-dim: '#9acdea'
  on-primary-fixed: '#001e2b'
  on-primary-fixed-variant: '#0f4c64'
  secondary-fixed: '#e7e2da'
  secondary-fixed-dim: '#cbc6be'
  on-secondary-fixed: '#1d1b17'
  on-secondary-fixed-variant: '#494641'
  tertiary-fixed: '#d0e6f4'
  tertiary-fixed-dim: '#b4cad8'
  on-tertiary-fixed: '#081e29'
  on-tertiary-fixed-variant: '#354955'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  headline-xl:
    fontFamily: Raleway
    fontSize: 64px
    fontWeight: '300'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Raleway
    fontSize: 48px
    fontWeight: '400'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Raleway
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Raleway
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  headline-lg-mobile:
    fontFamily: Raleway
    fontSize: 36px
    fontWeight: '400'
    lineHeight: '1.2'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  margin-desktop: 80px
  margin-tablet: 40px
  margin-mobile: 24px
  gutter: 24px
  section-gap: 120px
---

## Brand & Style

The brand personality of this design system is serene, unhurried, and lighthearted. It is designed to evoke the sensation of a slow summer afternoon where the sky meets the sea. The target audience includes individuals seeking a "digital escape"—people looking for comfort, relaxation, and a sense of fresh air.

The design style is a blend of **Minimalism** and **Soft Glassmorphism**. It prioritizes massive amounts of whitespace (breathability) and uses translucent, frosted layers to mimic the quality of mist, clouds, and shallow water. The goal is to move away from rigid, corporate structures toward a fluid, organic aesthetic that feels as natural as a coastal breeze.

## Colors

The palette is anchored in the transition between the atmosphere and the shoreline. 
- **Primary (Sky Blue):** A bright yet soft blue used for key actions and focal points.
- **Secondary (Pale Beige):** A warm, sandy neutral that grounds the cooler tones and provides a tactile, "paper-like" warmth.
- **Tertiary (Sea Foam):** A very light, desaturated aqua used for subtle backgrounds and soft gradients.
- **Neutral (Cloud White):** An off-white base that prevents the high-contrast harshness of pure white, maintaining a soft visual "squint."

Gradients should be used sparingly but effectively, transitioning from the Tertiary blue into the Neutral white to simulate a horizon line.

## Typography

This design system utilizes a high-contrast typographic pairing to balance elegance with approachability. 
- **Headlines:** Use **Raleway**. Its light weights and slightly oversized tracking create an "airy" and sophisticated feel. Headings should never feel heavy; lean into the thinner weights (300-400) for large display text.
- **Body & Labels:** Use **Plus Jakarta Sans**. Its soft, rounded terminals provide a friendly and modern reading experience that feels informal yet professional. 

For mobile devices, headline sizes scale down significantly to ensure the "airy" feel doesn't become overwhelming on smaller viewports.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** model for content containers to ensure maximum whitespace on large screens, reinforcing the "lazy" and "relaxing" vibe. 

- **Desktop:** 12-column grid with an ultra-wide 80px margin. Section gaps are intentionally large (120px+) to allow the eye to rest between pieces of information.
- **Mobile:** 4-column grid with 24px margins. 
- **Rhythm:** Use an 8px base unit. Component internal padding should be generous (typically 24px or 32px) to prevent elements from feeling cramped. Elements should "float" within their containers rather than touching edges.

## Elevation & Depth

Depth is communicated through **Ambient Shadows** and **Tonal Layers** rather than physical stacking. 

1. **Shadows:** Use extremely diffused shadows with high blur radii (20px-40px) and low opacity (5-10%). Tint the shadow color with a hint of the Primary Blue (#AEE2FF) instead of using pure grey to keep the atmosphere "fresh."
2. **Glassmorphism:** Navigation bars and modal overlays should use a backdrop-blur (12px-20px) with a semi-transparent white fill (opacity 70%). This creates a "misty" effect that feels light and premium.
3. **Flat Depth:** For secondary cards, use a simple tonal shift—placing a white card on a Pale Beige background—to create depth without needing shadows.

## Shapes

The shape language of this design system is defined by **Softness**. Harsh angles are avoided to maintain a comfortable, "summer-like" atmosphere. 

- **General Components:** Use a 0.5rem (8px) radius as the standard.
- **Containers & Large Cards:** Use `rounded-xl` (1.5rem / 24px) to give them a pillow-like, soft appearance.
- **Interactive Elements:** Buttons and tags may occasionally use pill-shapes (full rounding) to emphasize a friendly, casual interaction style.

## Components

### Buttons
Primary buttons should feature a soft gradient from Primary Blue to a lighter tint, with a subtle glow-style shadow. Use `label-md` for text, all-caps with light tracking. Secondary buttons should be "Ghost" style with a 1px soft blue border.

### Cards
Cards are the primary vehicle for content. They should have a white background, `rounded-xl` corners, and a very soft blue-tinted ambient shadow. Padding inside cards should be at least 32px to maintain the breezy feel.

### Input Fields
Inputs should use the Secondary Beige for their background with no border, or a very thin 1px white border. When focused, they should transition to a soft Primary Blue glow.

### Chips & Tags
Use fully rounded (pill-shaped) chips with Tertiary Blue backgrounds and Primary Blue text. These are perfect for event categories or "Cafe Features."

### Special Component: The "Breeze" Divider
Instead of horizontal lines, use wide vertical whitespace or very subtle, slow-moving SVG wave patterns to separate sections, reinforcing the ocean inspiration.