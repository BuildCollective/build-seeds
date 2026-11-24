# Arthouse — An ArtStation Alternative

**A community-driven portfolio platform where artists can customise the visual identity of their profiles.**

Arthouse combines a shared artist community with individual portfolio presentation. Artists can publish structured projects, showcase artwork, and customise their profile appearance through CSS without building a separate website.

## Concept

Most portfolio platforms provide a common profile layout. Arthouse retains the convenience of a shared community while allowing each artist to create a distinct visual identity.

The platform provides the infrastructure. Artists control how their own profiles look.

## Key Features

| Area | Concept |
|---|---|
| Artist profiles | Public profiles with familiar navigation |
| Projects | Structured projects containing multiple entries |
| Media | Artwork images, process media and supported video embeds |
| Custom CSS | Live editor, preview and explicit publishing |
| Theme sharing | Let other artists adapt published CSS |
| Discovery | Uniformly random public artist discovery |
| Landing page | Configurable splash or hero video |
| External commerce | Links to third-party stores and services |
| Administration | Account moderation and content management |

## What Makes It Different?

### Individual Profile Styling

Artists can customise the CSS of their own profiles. Customisation is optional, and profiles work normally without it.

### Adaptable Themes

Artists can allow others to preview and adapt their CSS. Adaptation copies the stylesheet into the visitor's own draft, preserving attribution without creating a live dependency.

### Random Artist Discovery

The random discovery feature gives every eligible public artist an equal chance of being selected. It is not a recommendation engine or popularity ranking.

## Product Boundaries

Arthouse does not aim to become a general-purpose website builder.

- No user-authored JavaScript.
- No arbitrary HTML editing.
- No drag-and-drop website builder.
- No internal checkout or payment processing.
- No print fulfilment or marketplace commissions.
- No popularity weighting in random artist discovery.

## Deployment Direction

The initial deployment strategy is Docker-first and cloud-oriented.

The planned architecture uses a modular application, relational database, background processing, object storage and CDN delivery. Shared-hosting compatibility using PHP/MySQL may be considered as a future alternative.

## Documentation

- [features.md](features.md) — Feature requirements and product boundaries.
- [idea.md](idea.md) — Product vision, audience and user journeys.
- [architecture.md](architecture.md) — Proposed system architecture and technical decisions.
- [roadmap.md](roadmap.md) — Suggested development phases.

## Project Status

**Concept and planning.**

This repository contains product documentation and development guidance. It does not represent an implemented or production-ready application.

## Guiding Principle

**One community. Individual creative identities.**