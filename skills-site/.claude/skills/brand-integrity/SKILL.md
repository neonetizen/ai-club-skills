---
name: brand-integrity
description: Enforce brand consistency and logo/color integrity when building any website or UI for a client or organization that has defined brand assets. Use this skill whenever brand colors, a logo, or a visual identity are provided as part of the brief. Trigger any time the user mentions brand colors, provides a logo file, or specifies a color palette for a website.
---

# Brand Integrity

When a client provides brand assets — colors, a logo, a typeface — those assets carry meaning. The job is not to decorate with them but to build *from* them. A brand is a system, not a palette swap.

## Logo

The logo is the most loaded asset. Before placing it anywhere, understand it:
- What does it represent? What's the concept behind the shape?
- What are its proportions? Never stretch, skew, or crop it.
- What backgrounds can it live on? Test it against every surface it will touch.
- Does it have a minimum size below which detail is lost?
- Is it provided with transparency (PNG/SVG)? If not, plan for the background.

### Placement principles
- Give the logo breathing room — clear space equal to roughly the height of its smallest element on all sides
- Never place it over busy imagery or low-contrast backgrounds without a backing treatment
- In a nav bar: left-aligned is conventional and safe; centered works for single-page or landing contexts
- Use it consistently at the same relative size across breakpoints — don't let it shrink to illegibility on mobile or balloon on desktop

### The logo as a design anchor
A good logo tells you something about the visual language of the whole site. Lean into it:
- If it's geometric, echo geometry in dividers, card corners, or section shapes
- If it's organic, soften the layout — rounded corners, fluid curves, asymmetry
- If it has a strong silhouette, consider using it as a subtle texture, watermark, or oversized background element in one section
- Match the logo's weight: a delicate fine-line mark needs lighter typography and more negative space than a bold, filled mark

## Color

Brand colors are not suggestions. The provided hex values are exact — never approximate them with "close enough" defaults.

### Working with a defined palette
When colors are given:
- Assign roles immediately with CSS custom properties:
  ```css
  :root {
    --color-bg: #e9e8e6;
    --color-accent-red: #c02132;
    --color-accent-blue: #2596be;
    --color-text: /* derive from palette, ensure contrast */;
  }
  ```
- Never introduce colors outside the palette without explicit permission — no random purple shadows, no off-brand gradients, no grey that doesn't come from the background color
- Derive additional tones (hover states, borders, muted text) from the palette mathematically: lighten or darken the given values rather than inventing new hues

### Color roles and hierarchy
With a background + two accents:
- **Background** (`#e9e8e6`) is the canvas — most of the page lives here
- **Primary accent** — assign the stronger/warmer color (red `#c02132`) to the highest-priority interactive elements: primary CTAs, active states, the most important highlights
- **Secondary accent** — use the cooler color (blue `#2596be`) for secondary actions, links, informational elements, supporting highlights
- Never use both accents at equal weight in the same visual region — one leads, one supports
- Check that both accents meet contrast requirements against the background for text use (4.5:1 for body, 3:1 for large text)

### What not to do
- Don't use accent colors for large fills just because they're in the palette — a red hero background with white text might technically use the brand color but destroys the balance
- Don't add gradients between the two accents — gradient between red and blue makes purple, which is off-brand
- Don't use pure black (`#000000`) or pure white (`#ffffff`) if the brand has warm or tinted neutrals — pull text colors from darkened versions of the palette instead

## Typography

If no typeface is specified, choose one that is compatible with the logo's personality:
- A geometric, technical logo pairs with geometric sans-serifs (not humanist ones)
- An organic, flowing logo pairs with humanist or rounded typefaces
- A bold, confident mark can support more expressive display fonts
- Never default to Inter, Roboto, or Arial as the first choice — these are placeholders, not brand decisions

Once chosen, be consistent: same typeface, same weights, same scale throughout.

## Voice and Consistency

Brand isn't just visual. If the brief describes a tone (casual, approachable, technical, authoritative), carry it through:
- Button labels, nav items, section headings — all should sound like the same organization
- Avoid placeholder copy like "Lorem ipsum" or "Learn More" without context — write to the brand's actual audience
- Headlines should feel intentional, not generic

## Checklist

Before delivering any branded page:
- [ ] Logo placed with clear space, correct proportions, untouched
- [ ] All brand colors used exactly as specified (no approximations)
- [ ] Color roles assigned consistently throughout (primary accent leads, secondary supports)
- [ ] No colors introduced outside the defined palette
- [ ] Typography choice is compatible with the logo's personality
- [ ] Tone of copy matches the described brand voice
- [ ] Logo treatment reflects an understanding of what it represents, not just what it looks like
