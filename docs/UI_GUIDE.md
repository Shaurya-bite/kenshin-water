# UI guide

## Design direction

The public site uses a minimal, premium visual language: generous white space,
restrained blue gradients, subtle glass surfaces, high-contrast typography, and
purposeful motion. Accessibility and clarity take priority over decoration.

## Phase 1 rules

- Build mobile-first and verify mobile, tablet, laptop, and desktop layouts.
- Every interactive element needs visible keyboard focus and an accessible name.
- Respect `prefers-reduced-motion`; animation must never block reading or form
  submission.
- Use semantic HTML before ARIA and provide clear loading, error, and empty
  states.
- Do not display unverified prices, product capacities, certifications,
  specifications, company addresses, or health claims.

## Assets

Generated concept imagery belongs in `frontend/src/assets/generated/`. It is
visual direction only, not evidence of a real Kenshin Water product. Each chosen
asset will be documented with its prompt and use case, then replaced by approved
company photography without changing page components.

## Empty catalog state

Until verified catalog data exists, the products page must use a graceful,
non-promotional empty state that explains product information is pending. It
must not create fictional product cards to fill the layout.
