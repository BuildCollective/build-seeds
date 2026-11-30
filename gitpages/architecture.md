
# GitPages — Architecture

## 1. Architectural Overview

GitPages is a client-side CMS that communicates directly with GitHub APIs.

The application is deployed as a static website and runs entirely in the user's browser.

GitHub repositories provide:

- Website source files.
- Content storage.
- Asset storage.
- Configuration storage.
- Publishing history.

GitHub Pages provides public website hosting. GitHub Actions handles the deployment process.

No application backend or database is required.

## 2. Core Architecture Principles

1. Browser-only execution.
2. Direct GitHub API communication.
3. No mandatory server or database.
4. Repository-based content and configuration.
5. Static HTML output.
6. Independent CMS infrastructure and website content.
7. Framework-independent website compatibility.
8. Minimal dependencies.
9. Session-only PAT handling.
10. Atomic publishing where practical.

## 3. Repository Structure

The repository should separate CMS infrastructure from the managed website.

```text
GitPages/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── docs/
│   ├── setup.md
│   ├── administration.md
│   ├── repository-structure.md
│   ├── asset-library.md
│   └── protected-files.md
│
├── lib/
│   ├── essential/
│   │   ├── admin/
│   │   │   ├── index.html
│   │   │   ├── css/
│   │   │   └── js/
│   │   │
│   │   ├── runtime/
│   │   │   ├── runtime.js
│   │   │   ├── admin-button.js
│   │   │   └── integration.js
│   │   │
│   │   ├── api/
│   │   │   ├── github-api.js
│   │   │   ├── contents-api.js
│   │   │   └── git-data-api.js
│   │   │
│   │   ├── editor/
│   │   │   ├── visual-editor.js
│   │   │   ├── code-editor.js
│   │   │   └── editor.css
│   │   │
│   │   └── cms.css
│   │
│   ├── css/
│   ├── js/
│   ├── images/
│   └── asset-manifest.json
│
├── www/
│   ├── index.html
│   ├── about.html
│   ├── contact.html
│   │
│   ├── assets/
│   │   └── uploads/
│   │
│   ├── news/
│   │   ├── index.html
│   │   └── posts/
│   │
│   └── jobs/
│       ├── index.html
│       └── posts/
│
└── README.md
```

The structure is illustrative and may be refined during implementation without changing its core separation.

### 3.1 Repository Directory Ownership

| Directory | Purpose | Management |
|---|---|---|
| `/lib/essential/` | CMS runtime and admin application | CMS protected |
| `/lib/css/` | Reusable stylesheets | Asset manager |
| `/lib/js/` | Reusable JavaScript | Asset manager |
| `/lib/images/` | Common website images | Asset manager |
| `/www/` | Public website source | Page and blog managers |
| `/www/assets/uploads/` | Content-specific images | Content editor |
| `/docs/` | Documentation | Maintainer |
| `/.github/` | Deployment workflow | Maintainer |

Normal page editing must never modify `/lib/essential/`.

### 3.2 Protected Integration

Every managed HTML page must include a CMS integration block.

Example:

```html
<!-- GITPAGES:ESSENTIAL:START -->
<script src="/BASE_PATH/lib/essential/runtime/runtime.js"></script>
<!-- GITPAGES:ESSENTIAL:END -->
```

The actual path must be generated using the configured deployment base path.

Requirements:

- The integration block must be identifiable.
- The editor must preserve it.
- The editor must validate it before publishing.
- The CMS should offer automatic restoration if it is missing.
- Users must not be able to remove it through ordinary visual editing.
- The integration block must not contain authentication credentials.

The CMS should use a dedicated integration mechanism rather than scattering administrative scripts throughout page content.

## 4. Deployment Architecture

The repository source and deployed website have different layouts.

The source repository contains:

- `/www/`
- `/lib/`
- `/docs/`
- `/.github/`

The GitHub Actions deployment workflow should construct a deployment artifact containing:

```text
Deployment Artifact/
│
├── index.html
├── about.html
├── contact.html
├── news/
├── jobs/
├── assets/
│
└── lib/
    ├── essential/
    ├── css/
    ├── js/
    ├── images/
    └── asset-manifest.json
```

Deployment rules:

1. Copy the contents of `/www/` to the deployment root.
2. Copy `/lib/` into the deployment root as `/lib/`.
3. Exclude repository documentation and source-only configuration.
4. Exclude private drafts and unpublished content.
5. Publish the resulting artifact through GitHub Pages.

This preserves the clean source structure while exposing the website at the domain root.

The deployment configuration must support both GitHub project sites and custom domains.

## 5. Authentication Architecture

### 5.1 PAT Authentication

The administrator supplies a GitHub Personal Access Token through the login interface.

The application uses the token for direct API requests.

Recommended permissions:

- Repository metadata: read.
- Repository contents: read and write.

The application should support fine-grained PATs restricted to selected repositories.

### 5.2 Session Handling

- Keep the PAT in JavaScript memory only.
- Do not use localStorage or sessionStorage.
- Do not write the token to cookies.
- Do not include the token in URLs.
- Never send the token to an external service.
- Provide an explicit Forget PAT action.
- Clear authentication state on logout.

The admin interface should retain the session during in-app navigation without requiring persistent browser storage.

A full browser refresh or closing the admin session should require authentication again.

### 5.3 Authentication Isolation

The public website and its custom scripts must not receive the PAT.

The CMS should isolate its authentication state from page content.

Custom HTML and JavaScript previews must run in a sandboxed context.

## 6. GitHub API Layer

Create a reusable API layer that hides GitHub API implementation details from the UI.

### 6.1 Repository Operations

- Retrieve authenticated user information.
- List accessible repositories.
- Read repository information.
- Select repository and branch.
- Read files and directory contents.
- Retrieve existing file content.

### 6.2 File Operations

- Create files.
- Update files.
- Delete files.
- Upload image assets.
- Update configuration files.
- Handle SHA requirements for existing files.
- Handle API conflicts and failures.

### 6.3 Publishing Operations

The Contents API can handle ordinary file operations.

For multi-file publishing, use the Git Data API when an atomic update is needed:

1. Create file blobs.
2. Create a tree containing the changed files.
3. Create a commit.
4. Update the target branch reference.

These operations remain invisible to the administrator.

The UI should expose only Save, Publish, Update and Delete actions.

## 7. Page Management Architecture

### 7.1 Page Discovery

The CMS reads the `/www/` directory and identifies managed HTML pages.

It should distinguish:

- Normal pages.
- Blog channel landing pages.
- Individual blog posts.
- System-generated pages.

### 7.2 Page Editing

The editor retrieves the selected HTML file.

It provides:

- Visual editing.
- HTML source editing.
- Preview.
- Asset insertion.
- Publishing.

The editor must preserve document metadata, existing stylesheets, scripts and custom HTML elements where possible.

### 7.3 Visual Editor

Use a suitable rich-text editor with HTML output.

The editor should support standard content formatting and custom HTML blocks.

Visual and source modes must operate on the same underlying page content.

When unsupported HTML is encountered, preserve it rather than silently removing it.

### 7.4 Code Editor

The code editor displays the generated HTML.

It allows direct editing and pasting of custom HTML.

Code changes must be validated before publishing.

## 8. Blog Architecture

### 8.1 Blog Channel Configuration

Each blog channel is independently configured.

Example:

```json
{
  "channels": [
    {
      "id": "news",
      "name": "News",
      "path": "news",
      "description": "Latest updates",
      "enabled": true
    },
    {
      "id": "jobs",
      "name": "Jobs",
      "path": "jobs",
      "description": "Career opportunities",
      "enabled": true
    }
  ]
}
```

The channel configuration is stored in a CMS-managed configuration file.

### 8.2 Blog Directory Structure

```text
www/
├── news/
│   ├── index.html
│   └── posts/
│       ├── article-one.html
│       └── article-two.html
│
└── jobs/
    ├── index.html
    └── posts/
        └── vacancy-one.html
```

### 8.3 Post Data

Each post should have a structured metadata representation.

Example:

```json
{
  "title": "Example Article",
  "slug": "example-article",
  "channel": "news",
  "description": "Article description",
  "published_at": "2026-12-01",
  "status": "published",
  "featured_image": "/assets/uploads/example.webp"
}
```

The generated HTML should contain appropriate SEO metadata.

### 8.4 Post Publishing

When a post is published:

1. Validate post data.
2. Upload staged images.
3. Generate the post HTML.
4. Update the appropriate channel listing.
5. Publish all related changes.
6. Trigger GitHub Pages deployment.

The CMS must not place a post in an unrelated channel.

## 9. Asset Management Architecture

The asset library is separate from the content image uploader.

### 9.1 CSS Library

Source directory:

`/lib/css/`

Each uploaded file has:

- Original filename.
- Unique shortname.
- Display name.
- Description.
- File path.

Example:

```json
{
  "stylesheets": [
    {
      "id": "main",
      "name": "Main stylesheet",
      "file": "main-style.css",
      "path": "lib/css/main-style.css"
    }
  ]
}
```

The editor provides a stylesheet dropdown.

Selecting an asset generates its HTML reference automatically.

### 9.2 JavaScript Library

Source directory:

`/lib/js/`

Use the same manifest-driven approach.

Allow multiple script selections and preserve their configured loading attributes and order.

### 9.3 Common Image Library

Source directory:

`/lib/images/`

Used for reusable website assets such as logos, icons, signatures and backgrounds.

Images can be inserted into pages through the editor.

### 9.4 Content Image Uploads

Content images are stored separately:

`/www/assets/uploads/`

Selected images remain in browser memory while editing.

They are uploaded when the user submits or publishes the content.

The CMS should:

- Maintain a queue of staged image files.
- Validate file type and size.
- Upload all required images.
- Generate final image paths.
- Replace temporary editor references with uploaded paths.
- Avoid uploading duplicate files unnecessarily.

### 9.5 Asset Manifest

The asset manifest provides stable identifiers independent of filenames.

If an asset is renamed, the manifest and references should be updated safely.

Deleting an asset should check whether it is referenced by managed pages.

## 10. Page and Blog Publishing

Publishing is a coordinated operation.

### Normal Page

1. Retrieve page state.
2. Validate integration block.
3. Validate HTML.
4. Upload staged images.
5. Resolve asset references.
6. Write the updated page.
7. Report publishing status.

### Blog Post

1. Validate post metadata.
2. Validate destination channel.
3. Upload staged images.
4. Generate static post HTML.
5. Update channel listing.
6. Publish related files together.
7. Report publishing status.

The CMS should detect conflicting repository updates and offer a reload/reconcile workflow rather than silently overwriting changes.

## 11. CMS Admin Interface

The admin application should provide the following modules:

- Authentication.
- Dashboard.
- Page Manager.
- Blog Manager.
- Asset Library.
- Settings.

The admin interface should be independent of individual website themes.

The public website should include a small integration runtime that displays an administrator-only Edit control.

The admin application should be reachable through a predictable route within the deployed site, with the PAT entered at login.

## 12. Contact Form Integration

GitHub Pages cannot execute server-side email delivery.

GitPages should therefore support:

- Standard mailto links.
- Configurable external contact form endpoints.
- Optional third-party form providers.

External form providers handle submissions and email delivery.

Provider credentials must never be confused with the GitHub PAT or exposed unnecessarily in public HTML.

## 13. Deployment and Build Workflow

GitHub Actions is responsible for constructing the deployment artifact.

The workflow should:

1. Check out the repository.
2. Validate required directories.
3. Copy `/www/` contents to the deployment root.
4. Copy `/lib/` to the deployment root.
5. Exclude private drafts and source-only files.
6. Upload the Pages artifact.
7. Deploy to GitHub Pages.

The CMS itself must not require a separate backend deployment.

## 14. Error Handling

Provide understandable messages for:

- Invalid PAT.
- Insufficient permissions.
- Repository not found.
- Branch mismatch.
- File not found.
- Concurrent modification.
- GitHub API rate limits.
- Failed image upload.
- Failed publishing.
- Invalid page structure.
- Missing CMS integration.
- Deployment failure.

Do not expose raw credentials or sensitive API response data in user-facing errors.

## 15. Security Considerations

- Use fine-grained PATs.
- Restrict repository permissions.
- Keep PATs in memory.
- Never include PATs in published files.
- Isolate HTML and JavaScript previews.
- Treat custom website code as untrusted.
- Validate repository paths.
- Protect essential CMS files.
- Avoid third-party scripts that can access authentication state.
- Do not publish private drafts.
- Warn before destructive actions.

## 16. Technology Decisions

The application should use browser-native technologies wherever practical.

Proposed implementation:

- HTML5.
- CSS3.
- Modern JavaScript.
- GitHub REST API.
- GitHub Git Data API.
- GitHub Pages.
- GitHub Actions.
- A suitable rich-text editor.
- A suitable code editor.

Avoid introducing a mandatory Node.js or server-side build requirement for the CMS application itself.

A build step may be used in GitHub Actions for deployment packaging, but it should not be necessary for ordinary website administration.

## 17. Extensibility

The architecture should allow future additions without restructuring the core system.

Potential extensions:

- RSS generation.
- Advanced blog templates.
- Theme support.
- Custom reusable content components.
- Additional static hosting providers.
- Alternative Git providers.
- Advanced media management.
- Interactive scientific content.
- Additional page types.
