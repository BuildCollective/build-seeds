# Arthouse — Development Roadmap

## Development Approach

Build Arthouse incrementally as a modular monolith.

Prioritise a working portfolio experience before advanced community features. Custom CSS and theme adaptation are important differentiators, but they should be developed on top of a stable profile and project system.

The roadmap describes proposed development stages. It does not imply that any feature has already been implemented.

---

## Phase 0 — Product and Technical Validation

**Objective:** Finalise requirements and reduce architectural uncertainty.

Tasks:

- Review and approve the feature specification.
- Confirm the initial technology stack.
- Define profile and project data models.
- Define project-entry content types.
- Evaluate CSS parsing and isolation approaches.
- Define media storage and processing strategy.
- Confirm privacy and moderation requirements.
- Define the first deployment environment.

**Deliverables:**

- Approved product requirements.
- Architecture decisions.
- Initial database model.
- Development environment specification.

## Phase 1 — Application Foundation

**Objective:** Establish the core application and deployment infrastructure.

Tasks:

- Create the backend application.
- Configure the frontend rendering approach.
- Set up the relational database.
- Configure Redis and background queues.
- Create Docker development and deployment configurations.
- Set up environment-based configuration.
- Establish logging and error handling.
- Implement authentication and account management.
- Add basic administration access.

**Deliverables:**

- Running Docker-based application.
- Registration and login.
- Account management.
- Initial deployment pipeline.

## Phase 2 — Artist Profiles

**Objective:** Make it possible for users to create and publish profiles.

Tasks:

- Profile creation and editing.
- Username and public profile URL.
- Biography and profile information.
- Avatar and cover image uploads.
- Social and external links.
- Public and private profile states.
- Responsive profile layout.
- Default profile design.

**Acceptance criteria:**

- An artist can create a profile without writing CSS.
- Public profiles can be accessed through their URLs.
- Private profiles are not exposed through public discovery.
- Profile layouts work on mobile and desktop.

## Phase 3 — Projects and Portfolio Entries

**Objective:** Build the primary portfolio publishing workflow.

Tasks:

- Project creation.
- Project title and description.
- Project cover image.
- Structured project entries.
- Text and image entry support.
- Entry ordering.
- Project draft and publication states.
- Project editing and deletion.
- Public project pages.

**Acceptance criteria:**

- An artist can create a project with multiple entries.
- Entries appear in the intended order.
- Projects can be edited without losing existing content.
- Public visitors can browse published projects.

## Phase 4 — Media Infrastructure

**Objective:** Establish scalable media upload and delivery.

Tasks:

- Object-storage integration.
- Upload validation.
- Image processing.
- Thumbnail generation.
- Optimised image variants.
- CDN integration.
- Media metadata management.
- Background processing.
- Media deletion and orphan cleanup.

Additional tasks:

- Supported video embeds.
- Hosted video support, if selected for the initial release.
- Media loading and failure states.

**Acceptance criteria:**

- Uploaded artwork is stored outside the relational database.
- Images are delivered efficiently.
- Large processing tasks do not block normal web requests.
- Media ownership and access rules are enforced.

## Phase 5 — Custom CSS Editor

**Objective:** Introduce artist-controlled profile styling.

Tasks:

- CSS editor interface.
- Live preview.
- Draft saving.
- CSS parsing and validation.
- Profile-specific selector isolation.
- Publish Style action.
- Published stylesheet versioning.
- Reset and disable controls.
- CSS size and complexity limits.
- Security testing.

**Acceptance criteria:**

- An artist can edit CSS and see a preview.
- Draft changes do not alter the public profile.
- Only **Publish Style** makes changes live.
- CSS cannot affect other artists' profiles.
- Essential platform functions remain usable.
- Invalid or unsupported CSS cannot break the application.

## Phase 6 — Theme Adaptation

**Objective:** Allow artists to share and adapt CSS styles.

Tasks:

- Add **Let users adapt your CSS** option.
- Show adaptation action on eligible profiles.
- Preview the theme using the visitor's profile content.
- Copy CSS into the visitor's draft.
- Preserve source attribution.
- Keep adapted CSS independent from the source.
- Handle source theme removal or changes.

**Acceptance criteria:**

- A visitor can preview a shared theme.
- Applying it creates an independent copy.
- Changes by either artist do not affect the other.
- Attribution remains visible.

## Phase 7 — Discovery and Landing Experience

**Objective:** Make the platform accessible and improve artist discovery.

Tasks:

- Landing page design.
- Splash or hero video support.
- Poster-image fallback.
- Public artist browsing.
- Discover Random Artist action.
- Efficient eligible-artist selection.
- Discovery eligibility rules.
- Caching and invalidation strategy.

**Acceptance criteria:**

- Anonymous visitors can discover random artists.
- Signed-in users can discover random artists.
- Every eligible public artist has equal selection probability.
- Private, suspended and deleted accounts are excluded.
- Discovery is not weighted by popularity or activity.

## Phase 8 — Community and External Services

**Objective:** Add the initial community interaction and artist service links.

Tasks:

- Finalise and implement selected social features.
- Add profile-following functionality if included in V1.
- Add project appreciation if included in V1.
- Add external store and commission links.
- Add third-party payment and print-provider links.
- Validate and label external destinations.
- Test navigation and privacy controls.

**Acceptance criteria:**

- Artists can display external service links.
- External navigation is clearly identified.
- Arthouse does not process payments or orders.

## Phase 9 — Administration and Moderation

**Objective:** Prepare the platform for public use.

Tasks:

- Administrative user management.
- Profile moderation.
- Project moderation.
- Content reporting.
- Account suspension.
- Content removal.
- Audit logging.
- Abuse prevention and rate limiting.

**Acceptance criteria:**

- Administrators can handle reported content.
- Suspended accounts cannot participate in public discovery.
- Moderation actions are traceable.

## Phase 10 — Production Readiness

**Objective:** Validate the platform before a public launch.

Tasks:

- Security review.
- Authentication and authorisation testing.
- CSS isolation testing.
- Upload security testing.
- Database backup configuration.
- Object-storage recovery planning.
- Error monitoring.
- Performance testing.
- Load testing for discovery and portfolio browsing.
- Deployment rollback procedure.
- Privacy and data-deletion review.
- Accessibility review.
- Browser and responsive-layout testing.

**Deliverables:**

- Production deployment.
- Operational documentation.
- Backup and recovery procedures.
- Initial public release.

---

## Suggested Release Milestones

| Milestone | Included capabilities |
|---|---|
| Internal prototype | Accounts, profiles and basic projects |
| Portfolio alpha | Multi-entry projects and media |
| Styling alpha | CSS editor, preview and publishing |
| Community beta | Theme adaptation and random discovery |
| Public beta | Moderation, landing page and external links |
| V1 launch | Security, performance, backups and production deployment |

## Future Development

Features that can be evaluated after V1:

- Expanded community interaction.
- Additional project content types.
- Improved media processing.
- More advanced portfolio discovery.
- Artist collections and curated showcases.
- Additional profile presentation capabilities.
- Shared-hosting deployment profile using PHP/MySQL.
- Optional integrations with external artist services.

These are future possibilities, not commitments for the first release.

## Effort and Cost Planning

These are preliminary planning estimates, not fixed quotations.

### Development

| Work scope | Estimated effort |
|---|---:|
| Foundation and accounts | 50–80 hours |
| Profiles and projects | 80–120 hours |
| Media infrastructure | 50–80 hours |
| Custom CSS and theme adaptation | 80–130 hours |
| Discovery and landing page | 40–65 hours |
| Administration and moderation | 40–65 hours |
| Testing, security and deployment | 80–120 hours |
| Integration and contingency | 80–140 hours |
| **Total** | **500–800 hours** |

For one person directing an AI coding agent and performing code review, integration, debugging and testing, a reasonable preliminary target is approximately **4–7 months of full-time work**. Actual duration depends heavily on experience, scope changes and testing requirements.

AI-generated code must not be assumed production-ready without review.

### Initial Hosting

Indicative monthly budget for a modest early deployment:

| Component | Estimated monthly cost |
|---|---:|
| Cloud application server | ₹2,000–5,000 |
| Object storage | ₹500–2,000 |
| Database and backups | ₹1,000–3,000 |
| Email and operational services | ₹500–1,000 |
| Bandwidth and CDN | ₹1,000–2,000 |
| **Indicative total** | **₹5,000–13,000** |

A growing community may require approximately ₹13,000–40,000 per month or more, depending on media traffic, storage, video delivery and database requirements.

Video bandwidth can become a significant expense. Actual costs must be recalculated using the chosen provider, region, traffic and storage estimates.

## Development Principle

Build a reliable portfolio platform first. Add creative freedom without compromising security, usability or performance. Scale infrastructure in response to real usage rather than introducing unnecessary complexity at the beginning.