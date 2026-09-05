---
name: archify
description: Generate premium architectural SVG diagrams for technical documentation. Produces production-quality SVGs with dark themes, glassmorphism, gradient accents, and precise technical detail.
version: 1.0.0
---

# Archify — Premium Architectural SVG Generation

## Purpose

Generate production-quality SVG diagrams for technical READMEs and documentation. Every diagram follows a consistent premium design language: dark backgrounds, subtle glassmorphism, precise typography, and gradient accents.

## When to Use

- Creating system architecture diagrams for README files
- Visualizing data flows between components
- Illustrating state machines
- Showing security layers and threat models
- Depicting database schemas
- Mapping API request/response flows
- Showing deployment pipelines

## Design Principles

### 1. Dark Theme Foundation
- Background: `#0a0a0f` (near-black with slight blue tint)
- Surface: `#111118` (slightly lighter for cards/panels)
- Border: `rgba(255, 255, 255, 0.06)` (subtle white borders)
- Text primary: `#ffffff`
- Text secondary: `rgba(255, 255, 255, 0.6)`
- Text tertiary: `rgba(255, 255, 255, 0.35)`

### 2. Accent Colors
- Primary accent: `#22c55e` (green — for success, active, primary flows)
- Secondary accent: `#3b82f6` (blue — for info, secondary flows)
- Warning: `#f59e0b` (amber — for pending, caution)
- Error: `#ef4444` (red — for errors, expired)
- Purple: `#8b5cf6` (for Soroban, smart contracts)

### 3. Typography
- Font family: `ui-sans-serif, system-ui, -apple-system, sans-serif` (matches Geist)
- Font weights: 400 (regular), 500 (medium), 600 (semibold), 700 (bold)
- Title sizes: 14-16px, medium weight
- Body sizes: 12-13px, regular weight
- Label sizes: 10-11px, medium weight, uppercase tracking

### 4. Glassmorphism Cards
```svg
<rect fill="rgba(255,255,255,0.03)" stroke="rgba(255,255,255,0.08)" rx="8" />
```

### 5. Gradient Accents
```svg
<linearGradient id="greenGrad" x1="0%" y1="0%" x2="100%" y2="0%">
 <stop offset="0%" stop-color="#22c55e" />
 <stop offset="100%" stop-color="#16a34a" />
</linearGradient>
```

### 6. Arrow Styles
- Use filled arrowheads (not open)
- Color: `rgba(255, 255, 255, 0.4)`
- Width: 1.5px
- Dashed lines for optional/conditional flows: `stroke-dasharray="4 3"`

### 7. Iconography
- Use simple geometric shapes for icons (circles, squares, diamonds)
- Color-code by type: database (purple), API (blue), blockchain (green), user (white)
- Keep icons minimal — no detailed illustrations

## SVG Structure Template

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 [WIDTH] [HEIGHT]" width="100%" font-family="ui-sans-serif, system-ui, -apple-system, sans-serif">
 <defs>
 <!-- Gradients, filters, markers -->
 </defs>

 <!-- Background -->
 <rect width="[WIDTH]" height="[HEIGHT]" fill="#0a0a0f" rx="12" />

 <!-- Title -->
 <text x="[CENTER_X]" y="32" text-anchor="middle" fill="#ffffff" font-size="15" font-weight="600">[TITLE]</text>

 <!-- Content -->
 <!-- Cards, arrows, labels -->

 <!-- Legend (if needed) -->
</svg>
```

## Diagram Types

### Type 1: System Architecture (Layered)
```
┌─────────────────────────────────────────┐
│ CLIENT LAYER │
│ ┌──────────┐ ┌──────────┐ │
│ │ React │ │ Mobile │ │
│ │ SPA │ │ Fallback│ │
│ └──────────┘ └──────────┘ │
├─────────────────────────────────────────┤
│ API LAYER │
│ ┌──────────────────────────────────┐ │
│ │ Vercel Serverless Functions │ │
│ │ /resolve /execute /sponsor │ │
│ └──────────────────────────────────┘ │
├─────────────────────────────────────────┤
│ DATA LAYER │
│ ┌──────────┐ ┌──────────────────┐ │
│ │Supabase │ │ Stellar Network │ │
│ │PostgreSQL│ │ Horizon + RPC │ │
│ └──────────┘ └──────────────────┘ │
└─────────────────────────────────────────┘
```

### Type 2: Data Flow (Sequential)
```
[User] → [React App] → [API Route] → [Stellar SDK] → [Horizon RPC]
 ↓
[User] ← [Claim Page] ← [Fee-Bump TX] ← [Network Confirmation]
```

### Type 3: State Machine
```
 ┌─────┐ link opened ┌─────────┐ has wallet ┌─────────┐
 │Start│───────────────→│ Resolve │─────────────→│Has Acct │
 └─────┘ └─────────┘ └────┬────┘
 │
 trustline? │
 ┌─────────┴─────────┐
 ▼ ▼
 ┌──────────┐ ┌──────────┐
 │Trustline │ │ Ready │
 │ Setup │ │ to Claim│
 └────┬─────┘ └────┬─────┘
 │ │
 └────────┬─────────┘
 ▼
 ┌─────────┐
 │ Claimed │
 └─────────┘
```

### Type 4: Security Layers
```
┌──────────────────────────────────────────────────┐
│ Layer 4: Application Security │
│ - Inner TX validation - IP rate limiting │
├──────────────────────────────────────────────────┤
│ Layer 3: Database Security │
│ - RLS policies - Atomic locking RPCs │
├──────────────────────────────────────────────────┤
│ Layer 2: Cryptographic Security │
│ - UUID v4 tokens - SHA-256 hashing │
├──────────────────────────────────────────────────┤
│ Layer 1: Protocol Security │
│ - Stellar predicates - Non-custodial keypair │
└──────────────────────────────────────────────────┘
```

### Type 5: Database Schema (ER)
```
┌──────────────┐ ┌──────────────┐
│ campaigns │───────│ recipients │
│ (1) (N)│ │ │
│ │ │ │
│ id (PK) │ │ id (PK) │
│ organizer_id │ │ campaign_id │
│ name │ │ wallet_addr │
│ status │ │ status │
│ deadline │ │ claim_token │
└──────────────┘ └──────┬───────┘
 │
 ┌─────────┴──────────┐
 │ transactions │
 │ │
 │ id (PK) │
 │ recipient_id (FK) │
 │ tx_hash │
 │ tx_type │
 └────────────────────┘
```

## Workflow

1. **Analyze the request** — determine which diagram type(s) are needed
2. **Gather data** — extract relevant information from the codebase
3. **Design the layout** — plan card positions, arrow routes, spacing
4. **Generate SVG** — write complete, valid SVG markup
5. **Validate** — check that SVG renders correctly (proper nesting, closed tags)
6. **Save** — write to `/docs/diagrams/[diagram-name].svg`

## Output Locations

- System overview: `docs/diagrams/system-architecture.svg`
- Data flows: `docs/diagrams/data-flow.svg`
- State machines: `docs/diagrams/state-machine.svg`
- Security: `docs/diagrams/security-layers.svg`
- Database: `docs/diagrams/database-schema.svg`
- API: `docs/diagrams/api-flow.svg`
- Deployment: `docs/diagrams/deployment-pipeline.svg`

## Quality Checklist

Before finalizing any SVG:
- [ ] Valid XML (all tags closed, attributes quoted)
- [ ] Consistent color scheme (dark theme)
- [ ] Proper text contrast (light on dark)
- [ ] Arrows are visible and directional
- [ ] No text overflow or clipping
- [ ] Legend present if using color coding
- [ ] Title and labels are readable at 100% zoom
- [ ] ViewBox is set for responsiveness
- [ ] File size < 50KB

## Advanced Techniques

### Glow Effects
```svg
<filter id="glow">
 <feGaussianBlur stdDeviation="3" result="coloredBlur"/>
 <feMerge>
 <feMergeNode in="coloredBlur"/>
 <feMergeNode in="SourceGraphic"/>
 </feMerge>
</filter>
```

### Drop Shadows
```svg
<filter id="shadow" x="-20%" y="-20%" width="140%" height="140%">
 <feDropShadow dx="0" dy="4" stdDeviation="8" flood-color="#000000" flood-opacity="0.5"/>
</filter>
```

### Animated Gradients (static in SVG, perceived motion via stops)
```svg
<linearGradient id="animated" x1="0%" y1="0%" x2="100%" y2="100%">
 <stop offset="0%" stop-color="#22c55e" />
 <stop offset="50%" stop-color="#3b82f6" />
 <stop offset="100%" stop-color="#8b5cf6" />
</linearGradient>
```

### Rounded Rectangles with Top Accent
```svg
<rect width="180" height="60" rx="8" fill="rgba(255,255,255,0.03)" stroke="rgba(255,255,255,0.08)" />
<rect width="180" height="3" rx="1.5" fill="url(#greenGrad)" />
```
