# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file static HTML/CSS mockup for **R.J. Francis Motorcycles & Cycles Direct** (Fakenham, Norfolk). There are no build tools, package managers, frameworks, or JavaScript dependencies — the entire site is contained in `rjfrancis-mockup.html`.

To preview the site, open `rjfrancis-mockup.html` directly in a browser. No server or build step is required.

## Architecture

The file has two main sections:
1. **`<style>` block (lines 10–508)** — All CSS, including the design system and responsive breakpoints
2. **`<body>` (line 509+)** — Semantic HTML sections: nav → hero → stats-bar → products → services → brands → about → testimonials → contact → footer

All SVGs for product/service icons are embedded inline in the HTML.

External dependencies (loaded via CDN, no local assets):
- Google Fonts: Roboto + Material Design Icons
- Logo and hero image fetched from `rjfrancismotorcycles.co.uk`

## Design System

All colours and spacing are defined as CSS custom properties on `:root`:

| Variable | Value | Use |
|---|---|---|
| `--green` | `#7CB342` | Primary brand colour |
| `--green-dark` | `#558B2F` | Hover states |
| `--green-deeper` | `#33691E` | Active/deep accents |
| `--green-pale` | `#F1F8E9` | Section backgrounds |
| `--ink` | `#1A1A1A` | Body text |
| `--surface-2` | `#F7F9F4` | Alternate section background |
| `--radius` | `12px` | Standard border radius |

Responsive breakpoints (max-width): **1024px**, **900px**, **600px**.

Typography uses `clamp()` for fluid scaling. Font smoothing is applied globally.

## Conventions

- CSS is organised by section with ASCII divider comments (e.g. `/* ── NAV ──── */`)
- 2-space indentation throughout
- Component naming is flat/descriptive (e.g. `.btn-primary`, `.product-card`, `.stat-item`) rather than strict BEM
- All navigation links use `#` as placeholder hrefs
- The page includes a visible "mockup notice" banner — this is intentional placeholder content
