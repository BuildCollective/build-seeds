# Arthouse — Feature Specification

## 1. Artist Profiles

- Public artist profiles with unique usernames and profile URLs.
- Customisable profile information, biography, avatar, cover image and social links.
- Familiar profile navigation with simple tabs and sections.
- Profiles should look complete and usable without any custom styling.
- Artists can make profiles private or public, subject to platform rules.
- Profile pages should support responsive layouts across desktop, tablet and mobile.

## 2. Custom CSS and Profile Styling

- Artists can customise the appearance of their own profiles using CSS.
- Provide a live CSS editor with an accompanying preview.
- CSS changes remain drafts until the artist explicitly clicks **Publish Style**.
- Published CSS applies only to the artist's own profile.
- CSS customisation is limited to presentation, styling and animations.
- Do not support user-authored JavaScript.
- Do not provide arbitrary HTML editing or a drag-and-drop website builder.
- Prevent custom CSS from affecting platform-wide controls, navigation, security-sensitive UI or essential functionality.
- Profiles must remain functional when custom CSS is absent, invalid or disabled.
- Avoid unnecessary theme modes and separate light/dark theme configuration systems.

## 3. Theme Sharing and Adaptation

- When publishing custom CSS, artists can enable **Let users adapt your CSS**.
- When enabled, signed-in visitors can see a **See this theme on my site** action.
- Visitors can preview the source theme using their own profile content.
- Visitors can copy the CSS into their own draft editor.
- Copied CSS must be independent of the original artist's stylesheet.
- Users can modify and publish their own version without affecting the original.
- Preserve attribution to the original CSS creator.
- Theme sharing is an optional profile feature, not a separate marketplace.

## 4. Projects and Portfolio Entries

- Artists can create projects to showcase their work.
- Each project has a title, description, cover image and associated metadata.
- Projects contain multiple structured entries.
- Entries can include images, text, videos and supported embedded media.
- Artists can use multiple entries to document a project's development or process.
- Entries can be reordered, edited and removed.
- Projects can be published, saved as drafts or unpublished.
- Project pages should support a clear, readable presentation of mixed media.
- Preserve the familiar project-based portfolio model rather than introducing a general-purpose HTML editor.

## 5. Media Management

- Support artwork image uploads.
- Support multiple images within a project.
- Support process videos through supported embeds and/or hosted media.
- Provide media previews and appropriate loading states.
- Validate file types and file sizes.
- Store media files separately from relational database records.
- Use scalable storage and delivery infrastructure.
- Support thumbnails and optimised image variants.

## 6. Landing Page and Splash Presentation

- Landing page with a configurable splash or hero section.
- Support background or hero video.
- Provide a static poster/image fallback.
- Landing page should introduce the community and provide clear navigation to artist discovery.
- Avoid making the landing page dependent on video playback.

## 7. Discover Random Artist

- Provide a **Discover Random Artist** feature.
- Available to both signed-in users and anonymous visitors.
- Select uniformly from eligible public artist accounts.
- Every eligible artist must have an equal probability of being selected.
- Do not use popularity, followers, likes, activity, completeness, profile age or other weighting.
- Exclude private, suspended and deleted accounts.
- The implementation should remain efficient as the artist population grows.
- Do not convert this feature into personalised recommendations, category filters or a recommendation feed.

## 8. External Commerce and Services

- Artists can add links to third-party stores, payment gateways, print providers and commission services.
- Artists can label their external links.
- Clearly identify links that navigate away from Arthouse.
- Validate URLs and apply appropriate security protections.
- Arthouse does not process payments.
- No internal checkout, order management, balances, commissions or fulfilment system in V1.

## 9. Community and Social Features

- Public artist profiles and portfolio browsing.
- Ability to navigate from projects to their creators.
- Basic community interaction can be introduced through profile following and project appreciation, subject to V1 prioritisation.
- Public discovery must not depend on social popularity.
- Privacy and moderation controls must be available.

## 10. Accounts and Administration

- User registration, authentication and account management.
- Username and profile URL management.
- Password recovery and account security.
- Account privacy controls.
- Administrative moderation of users, profiles and projects.
- Reporting mechanisms for inappropriate content.
- Suspension and deletion workflows.

## 11. Deployment and Infrastructure

- Docker-first deployment architecture.
- Support cloud deployment and horizontal scaling where appropriate.
- Use a relational database for structured platform data.
- Use object storage for artwork and media.
- Support CDN delivery for public media.
- Separate background processing from web request handling.
- Include backup, logging and monitoring considerations.
- Avoid unnecessary dependence on a single cloud provider.
- Keep the architecture modular enough to explore PHP/MySQL shared-hosting deployment in the future.

## 12. Explicit V1 Exclusions

- No internal payment processing.
- No internal artist marketplace checkout.
- No print fulfilment.
- No user-authored JavaScript.
- No arbitrary HTML editing.
- No drag-and-drop website builder.
- No personalised or popularity-ranked random artist discovery.
- No mandatory custom CSS.
- No AI training on uploaded artwork by default.
- No premature microservices or Kubernetes requirement.