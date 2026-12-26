<!-- impeccable:product-schema 1 -->

# Product

## Platform

web

## Stack

Static, self-contained vanilla HTML/CSS/ES modules with a local Three.js vendor and a local GLB. No backend, no build step, no remote dependency at runtime. User delegated the implementation; this is the existing stack.

## Users

Pre-sales, IT and infrastructure decision-makers evaluating a Fortinet network for a new, multi-floor building. They arrive from a link or a proposal, usually on a laptop, and need to understand the scope without reading a full spreadsheet. Mobile is a quick-look surface.

## Product Purpose

Turn the complete 12-month BOM into an explorable, 3D building story: perimeter, aggregation, access, nine Wi-Fi 7 access points, PoE constraints, licensing and the 40 h implementation service. Success means a visitor can name the main components, understand how they relate and inspect every SKU line.

## Positioning

A conceptual digital twin and editorial explainer, not an operational monitoring dashboard. The building, devices, flows and narrative are authored to make a real, curated BOM legible; no client identity or pricing is exposed.

## Operating Context

Single-page demo published from GitHub Pages. Primary explorations: orbit, zoom, select one of four levels, open six guided stages, separate floors, toggle network layer/flows/glass, and open the nine-line BOM table. The public site carries a conceptual disclaimer and design assumptions.

## Capabilities and Constraints

- 4 illustrative levels, 6 stages, 17 active devices, 9 FortiAP-241K access points, 9 BOM lines, 32 total units, 12 months licensing, 40 h services.
- Local GLB, procedural 3D hardware, local Three.js; zero external requests.
- Existing texts and functions are preserved in the redesign. Client name, contacts and prices stay out of the public repo.
- Data is BOM v1.0. Assumptions: HA, LAG, 3 AP per floor, PoE direct only on floor 2, cable media illustrative.
- Web accessibility: keyboard operable, visible focus, live regions, prefers-reduced-motion, responsive to 390 px.

## Brand Commitments

- Anonymous, public, case-neutral. Never include the client's name, contacts or prices.
- User explicitly pinned the redesign direction: large type, warm/light terracotta palette like Claude Code, more magazine-like, modern and eye-catching.
- Preserve all product facts, narrative text and interactions.

## Evidence on Hand

- `datos.js`: curated complete BOM with quantities, specs, floors, services and notes.
- `assets/modelo/edificio.glb` + `edificio.json`: local conceptual base architecture, four levels recomposed.
- `assets/capturas/`: real render/QA captures; `qa.json`: test record.
- `README.md`: assumptions, controls, maintenance and publishing.
- No real client plan, user names, metrics or prices exist; none may be fabricated.

## Product Principles

- Show the system in the building, not only in a table.
- Make scope and limits legible at first glance.
- Keep every BOM line and every prior function available.
- Let one authored moment lead; motion serves orientation and explanation.
- Anonymous by default: facts about the solution, never the client.

## Accessibility & Inclusion

Keyboard-first controls (1–6, arrows, Space, Escape), visible focus states, modal with native dialog semantics, `aria-pressed`/`aria-checked`, live captions, responsive composition and reduced-motion support. Body text must remain readable on the warm paper palette.
