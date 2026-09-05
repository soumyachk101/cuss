# Archify — Premium Architectural SVG Generation

Archify is a skill for generating production-quality SVG diagrams for technical documentation. It produces dark-themed, glassmorphic diagrams with gradient accents, precise typography, and clean visual hierarchy.

## What It Does

Archify creates premium SVG architectural diagrams including:
- **System Architecture** — layered component diagrams
- **Data Flow** — sequential request/response flows
- **State Machines** — workflow and state transition diagrams
- **Security Layers** — threat model visualizations
- **Database Schema** — ER diagrams
- **API Flows** — endpoint interaction diagrams
- **Deployment Pipelines** — CI/CD and infrastructure diagrams

## Design Language

All diagrams follow a consistent premium aesthetic:
- **Dark theme** with `#0a0a0f` backgrounds
- **Glassmorphism** with subtle borders and translucency
- **Gradient accents** (green, blue, purple, amber, red)
- **Modern typography** (system-ui, Geist-like)
- **Precise spacing** and visual hierarchy

## Usage

```
/archify [diagram-type] [description]
```

Or invoke the skill when generating diagrams for README files, architecture docs, or technical presentations.

## Output

Diagrams are saved as `.svg` files in `docs/diagrams/` and can be directly embedded in Markdown or HTML.

## Quality Guarantees

- Valid SVG markup (XML-compliant)
- Responsive viewBox scaling
- Consistent color palette
- Readable at any zoom level
- Optimized file size (< 50KB per diagram)
