# SignalFunnelLabs rebuild: design plan

## Direction: "Optical lab"
A light, precise, instrument-grade look, taken from the reference image. The site should feel like a
measuring tool for revenue: glass, light, hairline guides, mono readouts. It should never feel
like a template.

## Decisions (from the brainstorm questions)
- Hero headline: **Prototype before you commit.** "The click is the cheap part..." moves down to open The Leaks.
- Hero art: Higgsfield glass-funnel render (AVIF 25 KB / WebP 35 KB) with a CSS light beam and signal particles over it.
- Pricing: Teardown is free. The Sprint and Revenue Partner cards say "Quoted after your teardown" and link to the form.
- Book Call: goes to the teardown form for now. The founder card uses a monogram badge until a photo arrives.

## System
| Token | Value | Use |
|---|---|---|
| `--bg` | `#E5E8EE` | Page / hero. Matches the render's backdrop exactly, so the image has no visible edge |
| `--paper` | `#F2F4F7` | Alternate bands |
| `--ink` | `#0A0C10` | Text, dark bands |
| `--blue` | `#0B4DFF` | The signal. CTAs, beams, active states only |
| `--leak` | `#F0441F` | Used only in The Leaks and on "Before" states, so the colour means "money lost" |
| `--ok` | `#0E9F6E` | "After" states |

- **Type:** Satoshi variable (display 800–900, -0.045em tracking; body 400/500), Instrument Serif *italic*
  for one emphasised word per headline, JetBrains Mono for labels, readouts and callouts. All three are self-hosted (96 KB total). No Inter or Roboto.
- **Background:** dashed blueprint guides in the hero, crosshair "+" marks on section corners, hairline rules.
- **Motion:** one staged page load (pill → headline words → copy → CTAs → funnel → callouts draw in),
  continuous light beam and particles converging through the funnel, scroll reveals from one
  IntersectionObserver, an animated ROI readout. Everything respects `prefers-reduced-motion`.

## Sections (see wireframe.png)
1. Nav: sticky; it turns to frosted glass on scroll.
2. Hero: pill, H1, sub, 2 CTAs, trust line, funnel stage with 4 callouts.
3. Channel strip: "Built for paid traffic from…" in mono wordmarks. No fake client logos.
4. The Leaks: sticky headline on the left, 4 leak rows on the right, each with a tiny live diagram.
5. The 4 Moves: a beam connects 4 nodes that light up in sequence; each move ends with "You get: …".
6. Before / After: interactive browser-frame demo with numbered pins (content kept from the current site).
7. Capabilities: a bento grid with mini visuals (chart, gauges, flow, AI answer).
8. ROI Calculator: sliders on the left, a dark "receipt" readout on the right. Same math as the current site.
9. How we work: founder badge and 3 principles.
10. Sprint and Pricing: a 4-week track and 3 cards.
11. FAQ: native `<details>`, so it needs no JS.
12. Final CTA: the URL field is the hero of the section. The form posts to the existing Formspree endpoint.
13. Footer.

## Performance budget
- 1 HTML file with inlined CSS and JS, no framework, no build step (still GitHub Pages).
- Preload the hero image (`fetchpriority=high`) and the one body font.
- Target: < 250 KB total transfer on first load, Lighthouse performance ≥ 95 on mobile.
