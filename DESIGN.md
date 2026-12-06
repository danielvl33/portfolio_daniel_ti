---
name: NEXUS TECH
description: Portfólio profissional de redes e infraestrutura apresentado como caderno técnico de campo.
colors:
  paper: "#f2efe4"
  paper-light: "#fbf9f1"
  paper-shade: "#e7e3d7"
  paper-blue: "#e2ebef"
  paper-sage: "#dce4e4"
  paper-soft: "#e0e7e4"
  paper-contact: "#dce5e4"
  paper-diagram: "#f4f2e9"
  paper-warning: "#f1c291"
  ink: "#172a36"
  ink-soft: "#354a56"
  muted: "#52646e"
  muted-strong: "#657681"
  blue: "#1b5a9b"
  blue-dark: "#144779"
  blue-wash: "rgba(27, 90, 155, .08)"
  blue-grid: "rgba(27, 90, 155, .07)"
  orange: "#e46f3d"
  orange-dark: "#a64c27"
  orange-light: "#f1a36f"
  mint: "#91d6d1"
  dark-panel: "#213946"
  dark-text: "#d6e0e1"
  white: "#fff"
  rule: "rgba(23, 42, 54, .2)"
  rule-soft: "rgba(23, 42, 54, .1)"
  rule-dark: "rgba(242, 239, 228, .28)"
  shadow-low: "rgba(23, 42, 54, .1)"
  shadow-card: "rgba(23, 42, 54, .12)"
  backdrop: "rgba(23, 42, 54, .62)"
  overlay-ink: "rgba(23, 42, 54, .9)"
  focus-soft: "rgba(27, 90, 155, .08)"
  scrollbar: "#9aa8a6"
typography:
  display:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(4.5rem, 8vw, 7.6rem)"
    fontWeight: 700
    lineHeight: 0.82
    letterSpacing: "-0.045em"
  headline:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(2.8rem, 5vw, 4.5rem)"
    fontWeight: 700
    lineHeight: 0.92
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "1.45rem"
    fontWeight: 700
    lineHeight: 1.1
  body:
    fontFamily: "Source Sans 3, Segoe UI, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Source Sans 3, Segoe UI, sans-serif"
    fontSize: "0.68rem"
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: "0.12em"
rounded:
  button: "2px"
  dot: "50%"
components:
  button-primary:
    backgroundColor: "{colors.blue}"
    textColor: "{colors.white}"
    rounded: "{rounded.button}"
    padding: "0.65rem 1rem"
    height: "46px"
  button-primary-hover:
    backgroundColor: "{colors.blue-dark}"
    textColor: "{colors.white}"
  button-secondary:
    backgroundColor: "{colors.paper-light}"
    textColor: "{colors.ink}"
    rounded: "{rounded.button}"
    padding: "0.65rem 1rem"
  content-card:
    backgroundColor: "{colors.paper-light}"
    textColor: "{colors.ink}"
  terminal-demo:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.dark-text}"
---

# Design System: NEXUS TECH

## Overview

**Creative North Star: “Caderno Técnico de Campo”**

NEXUS TECH presents Daniel's confirmed network and IT-support experience as a clear field notebook: annotated diagrams, concise technical notes, and evidence kept distinct from study topics and demonstrations. Visitors should understand the professional role quickly, explore references and academic themes without mistaking them for work history, then reach verified contact links.

Warm paper, graphite ink, cobalt-blue routing marks, and signal-orange annotations replace the former dark operations-console aesthetic. The interface is editorial and tactile, but remains a practical portfolio rather than a fictional monitoring system.

**Key Characteristics:**
- An annotated network diagram anchors the first viewport.
- Warm paper surfaces carry professional content; dark panels are reserved for code and simulated monitoring.
- Cobalt-blue marks navigation and technical relationships; orange marks emphasis and status.
- Facts, reference imagery, learning topics, and simulated output are labeled according to their evidence.

## Colors

The CSS custom properties in `style.css` are the source of truth. Paper and graphite provide the reading surfaces; blue and orange organize attention rather than decorate every component.

### Primary
- **Cobalt blue** (`blue`, `#1b5a9b`): links, controls, diagram connections, and selected states.
- **Deep blue** (`blue-dark`, `#144779`): hover state for primary actions.

### Secondary
- **Signal orange** (`orange`, `#e46f3d`): small emphasis, markers, and progress.
- **Burnt orange** (`orange-dark`, `#a64c27`): readable orange text on light paper.
- **Soft orange** (`orange-light`, `#f1a36f`): accents on dark panels.
- **Mint** (`mint`, `#91d6d1`): simulated output and status details on dark panels.

### Neutral
- **Field paper** (`paper`, `#f2efe4`): page background.
- **Light paper** (`paper-light`, `#fbf9f1`): cards and raised reading surfaces.
- **Paper shade** (`paper-shade`, `#e7e3d7`): catalog and document section backgrounds.
- **Graphite ink** (`ink`, `#172a36`): primary text and dark terminal background.
- **Soft ink** (`ink-soft`, `#354a56`): secondary body copy.
- **Muted ink** (`muted`, `#52646e`): metadata and supporting copy on light surfaces.
- **Dark panel** (`dark-panel`, `#213946`): terminal and monitoring headers.
- **Dark text** (`dark-text`, `#d6e0e1`): readable text on dark panels.
- **Rules, washes, and shadows** use the alpha values recorded in the frontmatter and CSS variables. Do not use translucent rules as text colors.

## Typography

**Display Font:** Barlow Condensed, with Arial Narrow and sans-serif fallbacks<br>
**Body Font:** Source Sans 3, with Segoe UI and sans-serif fallbacks

**Character:** The condensed display face gives the portfolio an editorial, field-notebook voice; the body face keeps dense technical descriptions readable.

### Hierarchy
- **Display** (700, `clamp(4.5rem, 8vw, 7.6rem)`, line-height 0.82): the name in the hero.
- **Headline** (700, `clamp(2.8rem, 5vw, 4.5rem)`, line-height 0.92): section headings.
- **Title** (700, approximately 1.45rem): cards and technical content.
- **Body** (400, 1rem, line-height 1.6): primary reading.
- **Label** (700, 0.68rem, line-height 1.4, letter-spacing 0.12em): section metadata and status labels.

Use the condensed display face for hierarchy and the body face for sustained reading, labels, and controls. Code uses a system monospace stack only in the terminal demonstration.

## Layout

The page uses a centered content axis capped at 1320px, with fluid side padding. The hero pairs the professional introduction with an annotated network diagram; below it, broad sections separate experience, competencies, equipment references, academic themes, projects, simulated monitoring, documents, and contact.

The navigation is sticky and collapses into an explicitly controlled mobile menu. The main grids reduce columns at 1160px, 900px, 760px, and 520px; at narrow widths, dense content becomes a single column and equipment filters remain horizontally scrollable. Academic cards and diagrams retain their dedicated search, filter, expand, and selection controls.

## Elevation & Depth

Depth comes primarily from paper-tone changes and fine borders. Hard offset shadows are used sparingly to make the hero monitor and contact card feel like notes placed on a work surface; keep them attached to those components rather than applying a generic shadow to every card. Dark surfaces distinguish the terminal and simulated observability panel.

### Shadow Vocabulary
- **Inset monitor:** `.hero-monitor` uses `4px 4px 0 var(--shadow-low)`.
- **Contact card:** `.contact-card` uses `7px 7px 0 var(--shadow-card)`.

## Shapes

Content panels and filters are predominantly square-cornered. Buttons use a restrained 2px radius; tiny status dots are circular. Prefer thin rules and clear rectangular groupings over pills, glass effects, or decorative rounded containers.

## Components

### Buttons
- Primary actions use cobalt with white text; hover uses deep blue.
- Secondary actions use light paper and graphite text with a fine border.
- Focus uses the shared high-visibility orange outline.

### Chips
- Filters use rectangular controls with visible borders and `aria-pressed` or an equivalent selected state.
- Equipment filters can scroll horizontally on narrow screens.

### Cards / Containers
- Content cards use light paper, a fine graphite rule, and compact technical metadata.
- Academic cards are expandable and searchable; their topics are not presented as official syllabi or verified course history.

### Inputs / Fields
The academic search field uses a light-paper background, graphite text, a fine border, and the shared visible focus outline.

### Navigation
The sticky navigation becomes a button-controlled menu on mobile; links close it after selection. The menu button exposes its expanded state and controls its menu.

### Diagrams
The hero topology and selectable network diagrams are responsive SVGs. They communicate illustrative architectures only; never imply that they depict a specific installation or live network.

### Terminal Demonstration
The terminal cycles through illustrative Python, C, and Java examples. It does not execute commands, query equipment, or show real measurements. The pause control stops the animation; reduced-motion mode presents a static example.

### Observability Panels
The dashboard is a visual simulation. Keep its demonstration labeling visible and do not imply that changing values come from a real network.

### Digital Contact Card
The card exposes the confirmed WhatsApp, email, and GitHub links and a locally generated QR code for the supplied WhatsApp URL. Do not add contact details or provide a download link to a file that is not present.

## Do's and Don'ts

### Do:
- Preserve the distinction between confirmed experience, academic themes, reference equipment, studies, and simulated content.
- Keep diagrams and terminal output responsive, keyboard-accessible, and understandable without animation.
- Use the established paper, graphite, cobalt, and orange palette with semantic restraint.
- Keep verified contact links actionable and the missing résumé or certificate PDFs clearly unavailable.

### Don't:
- Present simulated metrics or terminal output as live telemetry, execution, or professional results.
- Claim ownership or hands-on use of equipment from reference images.
- Turn academic topics into official course descriptions or claims of completed coursework.
- Reintroduce the superseded dark console aesthetic, decorative glow, or unsupported professional claims.
