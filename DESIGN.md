---
name: Warm Reliability
colors:
  surface: '#fbf9f8'
  surface-dim: '#dbdad9'
  surface-bright: '#fbf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f3'
  surface-container: '#efeded'
  surface-container-high: '#e9e8e7'
  surface-container-highest: '#e4e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#554336'
  inverse-surface: '#303031'
  inverse-on-surface: '#f2f0f0'
  outline: '#887364'
  outline-variant: '#dbc2b0'
  surface-tint: '#914d00'
  primary: '#914d00'
  on-primary: '#ffffff'
  primary-container: '#f28c28'
  on-primary-container: '#5d2f00'
  inverse-primary: '#ffb77d'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e4e2e1'
  on-secondary-container: '#656464'
  tertiary: '#5d5f5f'
  on-tertiary: '#ffffff'
  tertiary-container: '#a5a6a6'
  on-tertiary-container: '#3a3c3c'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdcc3'
  primary-fixed-dim: '#ffb77d'
  on-primary-fixed: '#2f1500'
  on-primary-fixed-variant: '#6e3900'
  secondary-fixed: '#e4e2e1'
  secondary-fixed-dim: '#c8c6c6'
  on-secondary-fixed: '#1b1c1c'
  on-secondary-fixed-variant: '#474747'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#fbf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e2'
typography:
  h1:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  h3:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: '0'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 64px
  container-margin: 20px
  gutter: 16px
---

## Brand & Style

This design system centers on the concept of "Human Logistics." It balances the high-energy urgency of courier services with the calm reliability of professional doorstep delivery. The aesthetic is rooted in **Modern Corporate** principles—clean, functional, and efficient—but softened by warm accents and generous whitespace to avoid feeling institutional.

The target audience ranges from tech-savvy consumers to small business owners. The UI must evoke a sense of movement and speed while maintaining a grounded, trustworthy presence. Visual elements are intentional and uncluttered, prioritizing ease of use for users who are often on the move.

## Colors

The palette is led by a vibrant, warm orange that signifies energy and visibility—essential for a service involving physical delivery. 

- **Primary (#F28C28):** Used for key actions, progress indicators, and active states. It provides the "pulse" of the interface.
- **Secondary (#333333):** The primary color for typography and high-contrast UI elements like headers and navigation bars.
- **Backgrounds:** A crisp white (#FFFFFF) is the default for all surfaces to ensure a "clean" feel. A light grey tertiary (#F9F9F9) is used for subtle sectioning and input backgrounds.
- **Support Colors:** Success (Emerald), Error (Crimson), and Informational (Deep Blue) should be used sparingly for status updates on delivery tracking.

## Typography

This design system utilizes **Inter** for its systematic clarity and excellent legibility on mobile screens. 

The type hierarchy is designed for quick scanning. Headlines use tight letter spacing and bold weights to command attention, while body text maintains a generous line height to ensure readability in varying lighting conditions (common for outdoor use). Labels are used for metadata like tracking numbers and timestamps, often utilizing a medium weight to distinguish them from standard body copy.

## Layout & Spacing

This design system follows a **mobile-first, fluid grid** philosophy. The core rhythm is based on an 8px square grid, ensuring all elements align to a consistent mathematical scale.

- **Mobile:** Uses a 4-column grid with 20px side margins. Elements are typically stacked vertically to optimize for one-handed thumb interaction.
- **Desktop:** Expands to a 12-column grid with a maximum container width of 1200px.
- **Spaciousness:** Generous padding (24px+) is applied within cards and sections to create a premium, unhurried atmosphere. Lists and line items use a minimum height of 56px to ensure "fat-finger" accessibility for users on the go.

## Elevation & Depth

To maintain a modern and trustworthy feel, this design system uses **Ambient Shadows** and **Tonal Layers** rather than heavy borders.

- **Level 1 (Base):** White background surfaces.
- **Level 2 (Cards/Inputs):** Subtle 1px borders (#E0E0E0) or very soft, diffused shadows (0px 4px 12px rgba(0,0,0,0.05)).
- **Level 3 (Modals/Floating Actions):** High-diffusion shadows with a slight vertical offset to simulate "lift" from the page (0px 12px 24px rgba(0,0,0,0.1)).

Depth is used functionally to indicate interactivity; as a user interacts with a card, its shadow may deepen slightly to provide tactile feedback.

## Shapes

The shape language is **Rounded**, using a 0.5rem (8px) base radius. This softens the charcoal typography and large blocks of orange, making the interface feel approachable and "friendly."

- **Standard Elements:** Buttons, input fields, and cards use 8px corners.
- **Large Elements:** Promotional banners or main container cards use 16px (rounded-lg).
- **Search Bars/Chips:** These may utilize a fully rounded (pill-shaped) style to distinguish them as high-interaction search or filter elements.

## Components

- **Buttons:** Primary buttons are solid orange with white text. They should have a minimum height of 48px on mobile. Secondary buttons use a charcoal outline or a light grey fill.
- **Input Fields:** Clean, white backgrounds with a subtle grey border. On focus, the border transitions to orange with a soft outer glow.
- **Tracking Cards:** The signature component. These use a vertical "stepper" line on the left to indicate delivery progress. Status chips (e.g., "In Transit") use high-contrast backgrounds with bold label-sm typography.
- **Lists:** Delivery addresses and history items use generous vertical padding (16px) and subtle dividers.
- **Bottom Sheets:** For mobile, use bottom-anchored modal sheets for address selection or service tiering to keep actions within the natural reach of the thumb.
- **Real-time Map:** Maps should use a "Silver" or "Light" style to ensure the orange delivery icons and charcoal route lines remain the focal point.