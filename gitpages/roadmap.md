
# GitPages — Roadmap

## Development Philosophy

GitPages should be developed incrementally.

The first release should establish the core browser-only architecture and prove that a user can manage a real static website using GitHub APIs without a backend.

Features should be added without compromising the central principles:

- No application backend.
- No database.
- No mandatory local installation.
- GitHub-based content storage.
- Browser-based editing and publishing.
- Independent CMS infrastructure and website content.

---

## Phase 0 — Foundation and Repository Setup

### Objectives

Establish the repository structure, deployment workflow and application foundation.

### Tasks

- Create the initial repository structure.
- Establish `/lib/essential/` as the protected CMS directory.
- Establish `/lib/css/`, `/lib/js/` and `/lib/images/`.
- Establish `/www/` as the website directory.
- Create the default website homepage.
- Implement the CMS integration block.
- Create the GitHub Actions deployment workflow.
- Configure GitHub Pages deployment.
- Implement deployment base-path handling.
- Prepare initial documentation.

### Completion Criteria

- GitHub Pages successfully deploys the website.
- The website is served from the deployment root.
- `/lib/` remains accessible at the deployed root.
- CMS infrastructure is separated from website content.

---

## Phase 1 — Authentication and GitHub API Foundation

### Objectives

Establish direct browser-to-GitHub communication.

### Tasks

- Implement PAT login.
- Validate PAT permissions.
- Retrieve authenticated user information.
- List accessible repositories.
- Allow repository and branch selection.
- Implement repository file reading.
- Implement file creation and updating.
- Implement file deletion.
- Implement GitHub API error handling.
- Implement Forget PAT.
- Ensure PAT remains in browser memory only.

### Completion Criteria

An administrator can authenticate, select a repository and browse its files without using GitHub's web interface.

---

## Phase 2 — Website Page Manager

### Objectives

Make existing website pages manageable through the CMS.

### Tasks

- Implement website page discovery.
- Display existing HTML pages.
- Create normal pages.
- Edit existing pages.
- Delete pages with confirmation.
- Rename pages.
- Support custom page paths.
- Implement page preview.
- Implement CMS integration validation.
- Implement protected-file checks.

### Completion Criteria

An administrator can browse, create, edit and publish normal website pages.

---

## Phase 3 — Visual and HTML Editor

### Objectives

Provide a practical content authoring experience.

### Tasks

- Integrate a rich-text editor.
- Implement formatting toolbar.
- Support headings, lists, links and tables.
- Support image insertion.
- Implement HTML source mode.
- Allow users to paste custom HTML.
- Implement visual/source mode switching.
- Preserve unsupported HTML elements.
- Implement preview.
- Isolate custom HTML previews.
- Implement page publishing.

### Completion Criteria

A user can edit a website page visually or through HTML without requiring a local development environment.

---

## Phase 4 — Asset Library

### Objectives

Implement reusable website asset management.

### Tasks

- Implement CSS asset uploader.
- Implement JavaScript asset uploader.
- Implement common image uploader.
- Establish `/lib/css/`, `/lib/js/` and `/lib/images/`.
- Implement asset manifest.
- Implement unique asset shortnames.
- Implement asset selection dropdowns.
- Generate stylesheet references.
- Generate script references.
- Support script loading attributes and ordering.
- Implement asset replacement.
- Implement asset deletion warnings.
- Implement asset dependency checks.

### Completion Criteria

Administrators can manage reusable CSS, JavaScript and images independently of page content.

---

## Phase 5 — Content Image Upload

### Objectives

Implement deferred image uploading.

### Tasks

- Allow selecting images from the editor.
- Keep selected images in browser memory.
- Implement staged image queue.
- Validate file types and sizes.
- Upload images on submission.
- Store images under `/www/assets/uploads/`.
- Replace temporary references.
- Handle multiple image uploads.
- Implement publishing failure recovery.

### Completion Criteria

Images selected while writing are uploaded together with the associated content rather than immediately upon selection.

---

## Phase 6 — Multiple Blog Channels

### Objectives

Implement independent blog sections.

### Tasks

- Implement blog channel configuration.
- Create new blog channels.
- Edit channel details.
- Delete channels with confirmation.
- Assign custom channel paths.
- Implement channel listing generation.
- Implement Create Post.
- Implement channel selection.
- Implement blog post editor.
- Implement post preview.
- Generate static HTML posts.
- Update channel listings during publishing.
- Implement post editing and deletion.

### Completion Criteria

An administrator can manage multiple independent blog channels, each with its own posts and landing page.

---

## Phase 7 — Publishing and Reliability

### Objectives

Improve publishing consistency and operational reliability.

### Tasks

- Implement coordinated multi-file publishing.
- Use Git Data API for atomic publishing where appropriate.
- Detect concurrent modifications.
- Handle GitHub API rate limits.
- Improve publishing progress indicators.
- Implement failure recovery.
- Validate generated HTML.
- Validate deployment paths.
- Ensure private drafts are excluded from public deployment.
- Test the complete publishing lifecycle.

### Completion Criteria

Normal pages, blog posts and their associated assets can be published reliably.

---

## Phase 8 — Contact Form Integrations and Documentation

### Objectives

Make GitPages usable as a general-purpose website CMS.

### Tasks

- Implement mailto link guidance.
- Add configurable external contact form integrations.
- Document provider configuration.
- Complete installation documentation.
- Complete administration documentation.
- Complete asset library documentation.
- Document protected CMS files.
- Prepare example website.
- Prepare public GitHub release.

### Completion Criteria

A new user can clone, deploy, configure and operate GitPages using the documentation alone.

---

## Future Development

These features are outside the initial release scope.

### Content and Publishing

- RSS feeds.
- Advanced pagination.
- Search and filtering.
- Scheduled publishing.
- Content revision browser.
- Content restoration.

### Website Customisation

- Theme management.
- Custom page templates.
- Reusable content blocks.
- Navigation management.
- Global website settings.
- Custom component library.

### Advanced Integrations

- Additional static hosting providers.
- Additional Git-based storage providers.
- Advanced media management.
- External publishing integrations.

### Interactive Experiences

- Interactive SVG components.
- Scientific visualisations.
- Custom educational experiences.
- WebGL and Three.js content.
- Reusable interactive content blocks.

---

## Release Strategy

| Release | Focus |
|---|---|
| v0.1 | Repository foundation, deployment and PAT authentication |
| v0.2 | Page manager and normal page editing |
| v0.3 | Rich-text editor and HTML source mode |
| v0.4 | CSS, JS and common image library |
| v0.5 | Deferred content image uploads |
| v0.6 | Multiple blog channels and post management |
| v0.7 | Publishing reliability and external form integrations |
| v1.0 | Documentation, security review and stable release |

Version numbers are indicative milestones, not fixed delivery commitments.
