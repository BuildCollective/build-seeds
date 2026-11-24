# Arthouse — Architecture

## 1. Architecture Goals

Arthouse should be designed as a scalable portfolio and community platform with a clear separation between application logic, structured data and media storage.

The initial architecture should:

- Support cloud deployment through Docker.
- Be suitable for a growing public community.
- Keep application modules logically separated.
- Support independent scaling of media delivery and background processing.
- Avoid unnecessary infrastructure complexity.
- Minimise cloud-provider lock-in.
- Preserve the possibility of a future PHP/MySQL shared-hosting deployment.

## 2. Recommended Initial Architecture

**Deployment model:** Docker-based modular monolith.

A modular monolith is recommended over microservices for the first release. It provides a simpler development and deployment process while maintaining boundaries between product modules.

### Suggested Technology Stack

| Layer | Suggested technology | Responsibility |
|---|---|---|
| Backend | Laravel / PHP | Application logic and APIs |
| Database | MySQL or PostgreSQL | Accounts, profiles, projects and metadata |
| Cache | Redis | Caching, sessions and frequently accessed data |
| Queue | Laravel Queue with Redis | Background jobs |
| Web server | Nginx | HTTP routing and static delivery |
| Runtime | PHP-FPM | Backend execution |
| Frontend | Server-rendered application with selective JavaScript | Profile and project interfaces |
| Media storage | S3-compatible object storage | Artwork, thumbnails and media |
| CDN | Provider-independent CDN | Public media delivery |
| Containers | Docker | Repeatable deployment |
| Monitoring | Logs and metrics compatible with common monitoring systems | Operational visibility |

The table represents a recommended starting point, not a mandatory final technology selection.

## 3. High-Level System Structure

```text
                         Visitors / Artists
                                 |
                                 v
                           CDN / Nginx
                                 |
                                 v
                         Web Application
                                 |
             +-------------------+-------------------+
             |                   |                   |
             v                   v                   v
        User Module         Portfolio Module     Community Module
             |                   |                   |
             +-------------------+-------------------+
                                 |
                                 v
                           Data Layer
                                 |
                   +-------------+-------------+
                   |             |             |
                   v             v             v
                Database       Redis       Object Storage
                   |             |             |
                   +-------------+             |
                                 |              |
                                 v              v
                           Background Jobs   Media CDN
```

## 4. Application Modules

### 4.1 Authentication and Accounts

Responsibilities:

- Registration and login.
- Password recovery.
- Session management.
- Username management.
- Account privacy.
- Account suspension and deletion.
- Basic account security.

Authentication must be handled by trusted application mechanisms. User-controlled CSS must never interfere with authentication or security-sensitive interfaces.

### 4.2 Artist Profiles

Responsibilities:

- Profile information.
- Avatar and cover image.
- Biography and social links.
- Profile visibility.
- Profile navigation.
- Public profile rendering.
- Profile-specific CSS configuration.

Profile data should be separated from project content.

### 4.3 Projects and Entries

A project is a portfolio unit containing multiple structured entries.

Suggested conceptual relationship:

```text
User
 |
 +---- Profile
 |
 +---- Projects
         |
         +---- Project A
         |       |
         |       +---- Entry 1
         |       +---- Entry 2
         |       +---- Entry 3
         |
         +---- Project B
                 |
                 +---- Entry 1
                 +---- Entry 2
```

Suggested entities:

- `projects`
- `project_entries`
- `project_media`
- `media_assets`

Project entries should support structured content types such as text, image collections, video embeds and supported media blocks.

Avoid arbitrary HTML storage as the primary project content model.

### 4.4 Media Management

Media handling must be designed separately from relational data storage.

Responsibilities:

- Upload validation.
- File metadata.
- Image processing.
- Thumbnail generation.
- Storage-key management.
- Media access permissions.
- CDN delivery.
- Deletion and orphan cleanup.

Store files in object storage or an equivalent filesystem abstraction. Store metadata and storage keys in the database.

Do not store large image or video binaries as database BLOBs.

Background workers should handle expensive image processing and thumbnail generation.

### 4.5 Custom CSS Engine

The custom CSS system is a core differentiator and requires careful isolation.

Suggested data model:

- `profile_styles`
- `profile_style_versions`
- `profile_style_shares`

A profile style should have:

- Owner ID.
- Draft CSS.
- Published CSS or published version reference.
- Publication status.
- Theme-sharing preference.
- Created and updated timestamps.

#### Editing workflow

1. Artist opens the CSS editor.
2. The editor loads the current draft or published style.
3. Changes appear in a preview.
4. Saving the draft does not affect the live profile.
5. Clicking **Publish Style** validates and publishes the selected CSS.
6. The public profile renders the published version.

#### CSS isolation and validation

Custom CSS must be constrained to the artist's own profile presentation.

Required protections:

- Parse CSS using a real CSS parser.
- Reject unsupported or dangerous constructs.
- Prevent access to platform-wide controls and unrelated application interfaces.
- Restrict selectors to a profile-specific rendering boundary.
- Prevent custom styles from breaking essential navigation or accessibility.
- Apply reasonable limits to CSS size and complexity.
- Provide a way to disable or reset a problematic stylesheet.
- Do not permit user-authored JavaScript.

A simple regex filter is not sufficient for robust CSS validation.

The preview should use an isolated rendering context where practical. Production rendering should use a controlled profile container and validated CSS.

### 4.6 Theme Adaptation

Theme sharing is an extension of the custom CSS system.

Suggested workflow:

```text
Artist A publishes CSS
        |
        v
Enables theme adaptation
        |
        v
Artist B visits profile
        |
        v
Selects "See this theme on my site"
        |
        v
Preview with Artist B's content
        |
        v
Copies CSS into Artist B's draft
        |
        v
Edits and publishes independently
```

Important implementation rules:

- CSS is copied, not remotely referenced.
- Artist B's changes cannot affect Artist A.
- Attribution to Artist A is retained.
- If Artist A later changes or deletes the original theme, Artist B's copy remains independent.
- Attribution metadata should be distinct from the CSS itself.

### 4.7 Random Artist Discovery

The feature must select uniformly from eligible public artist accounts.

Eligibility should exclude:

- Private profiles.
- Suspended accounts.
- Deleted accounts.
- Accounts that are otherwise ineligible for public discovery.

Do not use weighted ranking or recommendation scores.

Avoid relying on an expensive `ORDER BY RAND()` query for large datasets.

Possible implementation strategies:

1. Maintain an indexed pool of eligible artist IDs.
2. Select a uniformly distributed random index.
3. Resolve the selected ID to its current eligible profile.
4. Retry if the profile has become ineligible between selection and retrieval.

The selection mechanism must preserve equal probability across eligible accounts. Any optimisation must be tested for statistical bias, including the effects of deletions, stale indexes and concurrent changes.

### 4.8 External Commerce Links

Store external links as profile metadata.

Suggested fields:

- Link label.
- Destination URL.
- Link type or category.
- Display order.
- Visibility status.

Validate URLs and restrict unsafe schemes. Clearly communicate that the visitor is leaving Arthouse.

No payment credentials, transaction records, balances or checkout functionality are required.

### 4.9 Landing Page

The landing page should support:

- Hero or splash video.
- Poster image fallback.
- Responsive layout.
- Clear navigation.
- Artist discovery entry point.

Video should be optional and should not block the page from becoming usable.

### 4.10 Administration and Moderation

Administrative tools should support:

- Account management.
- Profile moderation.
- Project moderation.
- Reports and abuse handling.
- Suspension and restoration.
- Content removal.
- Operational audit logs.

## 5. Suggested Database Entities

| Entity | Purpose |
|---|---|
| users | Account identity and authentication |
| profiles | Artist profile information |
| projects | Portfolio projects |
| project_entries | Structured project content |
| media_assets | Uploaded media metadata |
| profile_styles | Current profile styling state |
| profile_style_versions | CSS history and published versions |
| profile_style_shares | Theme adaptation and attribution |
| external_links | Third-party service links |
| reports | User-submitted moderation reports |
| moderation_actions | Administrative actions |

Additional tables can be introduced when the social feature set is finalised.

## 6. Media Storage Strategy

Recommended approach:

- Object storage for original uploads.
- Background processing for image variants.
- CDN for public media delivery.
- Database records for metadata and ownership.
- Private storage or signed URLs for restricted content where needed.

The storage abstraction should allow a future move between compatible object-storage providers.

## 7. Security and Privacy

Key requirements:

- Secure password handling.
- Authentication and authorisation checks on every protected operation.
- Upload MIME and content validation.
- File-size and rate limits.
- CSRF protection where applicable.
- Output escaping for user-generated content.
- Safe handling of external URLs.
- CSS parsing, validation and isolation.
- Abuse reporting and moderation.
- Account export and deletion workflows.
- Backups and recovery testing.

Uploaded artwork should not be used for AI training by default. No training pipeline should be introduced without a separate, explicit product decision and appropriate consent.

## 8. Scalability Strategy

### Initial deployment

Start with:

- One application deployment.
- One relational database.
- Redis for caching and queues.
- Object storage for media.
- CDN for media delivery.
- Background workers for media processing and other asynchronous work.

### Growth stage

As usage increases:

- Separate database infrastructure from application containers.
- Increase application instances behind a load balancer.
- Scale background workers independently.
- Add database indexes based on actual query patterns.
- Add media processing capacity.
- Use CDN caching for public profile and project assets.
- Introduce read replicas only when measured read load requires them.

### Avoid premature complexity

Do not require Kubernetes, service meshes or a microservices architecture for the first release.

## 9. Deployment Alternatives

### Primary: Docker and Cloud

The first implementation should target a containerised cloud environment.

Advantages:

- Flexible runtime and service choices.
- Independent scaling.
- Background workers.
- Object storage integration.
- Better control over deployment and monitoring.

### Future: PHP/MySQL Shared Hosting

A later deployment profile may target conventional shared hosting.

This would require:

- PHP-compatible application execution.
- MySQL database support.
- Filesystem-based media storage or compatible remote storage.
- Reduced reliance on long-running workers.
- Alternative caching and queue strategies.

This is an alternative deployment path for the same product, not a separate product edition. It must not constrain the initial cloud architecture.

## 10. Operational Considerations

Plan for:

- Automated database backups.
- Object-storage backup and recovery strategy.
- Application error logging.
- Queue failure handling.
- Upload cleanup.
- Rate limiting.
- Security updates.
- Deployment rollback.
- Monitoring of storage and bandwidth costs.

## 11. Open Technical Decisions

These decisions should be validated before implementation:

- Final backend framework and frontend rendering strategy.
- Exact database choice.
- CSS parser and selector-isolation approach.
- Video hosting and embedding policy.
- Image-processing library and supported formats.
- Object-storage and CDN provider.
- Social features included in the first public release.
- Moderation and content-reporting workflow.
- Public profile caching and invalidation strategy.