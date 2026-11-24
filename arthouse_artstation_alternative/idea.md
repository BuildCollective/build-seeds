# Arthouse — An ArtStation Alternative

## 1. Overview

Arthouse is a community-driven portfolio platform for artists, illustrators, designers and visual creators.

It takes inspiration from the project-based portfolio experience of ArtStation while introducing a distinctive idea: **artists can customise the visual identity of their own profiles using CSS, without having to build or maintain a separate website.**

All artists remain part of one shared platform. They benefit from common discovery, project browsing and community features, while their individual profile pages can look substantially different.

Arthouse is not intended to be a website builder or a coding platform. Its purpose is to give artists more control over how their work is presented.

## 2. The Problem

Many portfolio platforms offer a standardised profile layout. This makes portfolios easy to browse, but individual artists have limited control over the presentation of their work.

Artists who want a distinctive portfolio often need to:

- Build and maintain a separate personal website.
- Learn web development or hire someone to create a custom design.
- Pay for hosting and manage their own infrastructure.
- Compromise between a standard portfolio layout and a fully independent website.

Arthouse aims to bridge this gap.

## 3. Product Vision

A shared artist community where every profile can have its own visual character.

The platform provides the common infrastructure: accounts, profiles, projects, media hosting, discovery and community interaction.

Artists control the presentation layer of their own profiles through a safe CSS customisation system.

This creates a balance between a unified community and individual creative expression.

## 4. Target Users

- Digital artists and illustrators.
- Concept artists and environment artists.
- 2D and 3D artists.
- Character and creature designers.
- Traditional artists.
- Motion designers and visual storytellers.
- Independent creators and portfolio-focused professionals.

## 5. Core Product Concepts

### 5.1 Artist Profiles

Every artist receives a public profile with a familiar navigation structure and portfolio sections.

Profiles should be usable immediately without any configuration. Customisation is optional.

### 5.2 CSS-Based Profile Identity

Artists can write CSS to change the appearance of their own profile.

A live editor and preview make experimentation possible. Publishing is an explicit action, separate from editing.

CSS controls appearance and animation only. It must not provide access to JavaScript execution or arbitrary page markup.

### 5.3 Adaptable Community Themes

Artists can optionally allow other users to adapt their published CSS.

A visitor can preview a theme with their own content, copy it into their own editor and customise it independently.

This encourages design sharing without creating dependencies between profiles.

### 5.4 Structured Projects

Projects are the primary portfolio content unit.

A project contains multiple structured entries, allowing an artist to present finished artwork, development stages, process images, videos and explanations in one coherent project page.

The system should retain a familiar project-based workflow rather than becoming a general-purpose publishing or website-building tool.

### 5.5 Random Artist Discovery

Visitors can discover artists through a simple random selection feature.

The selection must be genuinely random among eligible public artist accounts. It must not favour popular, active or highly complete profiles.

The feature is intended to make less-visible artists discoverable without introducing a recommendation algorithm.

### 5.6 External Commerce

Artists can link to their own external stores, payment services, print providers and commission platforms.

Arthouse remains a portfolio and community platform. It does not handle purchases, payments or fulfilment in V1.

### 5.7 Immersive Landing Page

The landing page can use a hero video or splash presentation to establish the platform's visual identity.

A static fallback ensures that the experience remains accessible and performant when video is unavailable.

## 6. Typical User Journeys

### New Artist

1. Registers an account.
2. Selects a username and completes their profile.
3. Uploads artwork.
4. Creates a project with multiple entries.
5. Publishes the project.
6. Optionally customises the profile CSS.

### Artist Customising a Profile

1. Opens the CSS editor.
2. Writes or modifies CSS.
3. Sees the changes in a live preview.
4. Saves the work as a draft.
5. Publishes using **Publish Style**.
6. The published style is applied only to that artist's profile.

### Artist Sharing a Theme

1. Enables **Let users adapt your CSS**.
2. Publishes the style.
3. Another signed-in artist visits the profile.
4. They choose **See this theme on my site**.
5. They preview the theme with their own profile content.
6. They copy the CSS into their own draft.
7. They modify and publish their independent version.

### Visitor Discovering Artists

1. Opens Arthouse.
2. Selects **Discover Random Artist**.
3. The platform selects an eligible public artist uniformly at random.
4. The visitor views the artist's profile and projects.

## 7. Product Boundaries

Arthouse is:

- A shared portfolio community.
- A project-based publishing platform for artists.
- A platform for individual profile styling.
- A place to discover artists and their work.

Arthouse is not:

- A general-purpose website builder.
- A social network driven by recommendation algorithms.
- An internal marketplace or payment processor.
- A replacement for professional video-hosting infrastructure.
- A platform requiring users to learn web development.

## 8. V1 Priorities

1. Accounts and artist profiles.
2. Project creation and structured entries.
3. Artwork and media management.
4. CSS editor, preview and publishing.
5. Optional theme adaptation.
6. Public artist discovery and uniform random selection.
7. Landing page with video and static fallback.
8. External commerce links.
9. Moderation and administrative tools.
10. Production deployment, backups and security.

## 9. Deployment Direction

The initial architecture should prioritise scalable cloud deployment using containers, a relational database, object storage and CDN delivery.

A modular monolith is preferred initially. It avoids the operational overhead of premature microservices while keeping major product areas logically separated.

PHP/MySQL shared-hosting compatibility may be explored later as an alternative deployment strategy for the same product.

## 10. Success Criteria

- An artist can create and publish a portfolio without technical knowledge.
- Projects support multiple types of structured content.
- Custom CSS can be edited and previewed safely.
- Published CSS affects only its owner's profile.
- Theme adaptation produces an independent copy.
- Random discovery gives every eligible artist equal selection probability.
- Artwork delivery remains reliable as usage grows.
- The platform can be deployed without depending on a proprietary application host.
- Artists can link to external commercial services without Arthouse processing transactions.