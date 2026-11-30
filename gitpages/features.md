
# GitPages — Features

## 1. Product Overview

GitPages is a browser-based, zero-backend content management system for static websites. It uses GitHub repositories and Personal Access Tokens (PATs) as its storage and publishing interface.

Users clone the GitPages project, configure GitHub Pages, create a PAT, and manage their website through a browser-based administration interface.

The system should not require a server, database, local development environment, command-line Git operations, or a conventional backend.

## 2. Authentication and Repository Access

- PAT-based authentication.
- Allow users to enter their GitHub PAT when logging into the admin interface.
- Support fine-grained PATs with appropriate repository permissions.
- Allow repository selection and branch configuration.
- Store the PAT only in browser memory during the active session.
- Provide an explicit Forget PAT / Logout option.
- Clear the PAT and session-related state when logging out.
- Do not persist credentials in localStorage, sessionStorage, cookies, IndexedDB, or repository files.
- Communicate directly with GitHub APIs from the browser.
- Display meaningful authentication, permission, API and publishing errors.

## 3. Website and Page Management

- Browse existing website pages.
- Display pages in a navigable page manager.
- Open an existing page for editing.
- Create new normal HTML pages.
- Edit existing HTML pages.
- Delete pages with confirmation.
- Rename pages and update their paths.
- Support custom page names and URL paths.
- Preview pages before publishing.
- Preserve existing website content and structure wherever possible.
- Support custom HTML in pages.
- Provide a page-level publishing workflow.

## 4. Page Editor

### 4.1 Visual Editor

- WordPress-like rich-text editing experience.
- WYSIWYG content editing.
- Formatting toolbar.
- Headings, paragraphs, bold, italic and underline.
- Ordered and unordered lists.
- Links and tables.
- Image insertion.
- HTML/custom content blocks.
- Support for custom CSS and JavaScript asset selection.
- Maintain a visual editing experience suitable for non-developers.

### 4.2 Code Editor

- Provide a separate Code mode.
- Display the generated HTML code for the current page.
- Allow users to paste their own HTML.
- Allow direct modification of generated code.
- Preserve supported custom HTML elements.
- Allow switching between Visual and Code modes.
- Avoid silently discarding HTML elements that cannot be represented in the visual editor.

### 4.3 Preview

- Preview the page before publishing.
- Preview custom HTML and associated assets.
- Preview the final generated page rather than only the editor content.
- Isolate custom code during preview to protect the admin session.

## 5. Blog Management

### 5.1 Multiple Blog Channels

- Allow administrators to create multiple blog channels.
- Each channel represents an independent blog section within the website.
- Each channel has its own URL path, landing page and posts.
- Examples: News, Jobs, Research, Articles.
- Allow editing and deleting blog channel configurations.
- Allow administrators to browse existing channels.

### 5.2 Blog Posts

- Provide a dedicated Create Post option.
- Allow administrators to select the destination blog channel.
- Support post title, slug, content, publication date and metadata.
- Use the same rich-text and HTML editing capabilities as normal pages.
- Support featured images and inline images.
- Allow editing and deleting existing posts.
- Allow previewing posts before publishing.
- Generate static HTML post pages.
- Update the corresponding blog channel listing when publishing.

### 5.3 Blog Listings

- Generate a channel landing page.
- Display posts belonging to that channel.
- Support post titles, excerpts, dates and featured images.
- Support pagination as a planned extension.
- Keep different blog channels independent.

## 6. Asset Management

### 6.1 CSS Library

- Dedicated CSS asset uploader.
- Upload CSS files into `/lib/css/`.
- Assign each asset a unique shortname or alias.
- Maintain an asset manifest.
- Display available stylesheets in the page editor.
- Allow selecting stylesheets from a dropdown.
- Automatically generate the corresponding HTML stylesheet reference.
- Allow replacing and deleting assets.
- Warn before deleting assets referenced by pages.

### 6.2 JavaScript Library

- Dedicated JavaScript asset uploader.
- Upload JS files into `/lib/js/`.
- Assign unique shortnames or aliases.
- Maintain an asset manifest.
- Display available scripts in the page editor.
- Allow selecting scripts from a dropdown.
- Automatically generate the corresponding HTML script reference.
- Preserve script loading attributes and ordering where configured.
- Warn before deleting referenced scripts.

### 6.3 Common Image Library

- Separate reusable image library.
- Upload images into `/lib/images/`.
- Support common website assets such as logos, signatures, icons, watermarks and backgrounds.
- Allow image selection from the visual editor.
- Maintain image metadata and references.
- Allow replacing and deleting images.
- Warn before deleting images used by website pages.

### 6.4 Content Image Uploads

- Allow uploading images directly while editing a page or blog post.
- Keep selected image files in browser memory during editing.
- Do not upload each image immediately upon selection.
- Upload staged images when the user submits or publishes the content.
- Store content images under `/www/assets/uploads/` in the source repository.
- Automatically insert the generated image references into the content.
- Support multiple images in one publishing operation.

## 7. Repository Structure and CMS Infrastructure

- Maintain a clean repository root.
- Keep CMS infrastructure under `/lib/essential/`.
- Keep user website files under `/www/`.
- Keep reusable CSS, JS and common images under `/lib/`.
- Protect essential CMS files from normal page editing and asset management.
- Include mandatory CMS integration scripts in managed website pages.
- Identify and preserve CMS integration blocks during page editing.
- Validate integration blocks before saving.
- Provide a mechanism to restore missing CMS integration scripts.
- Keep CMS infrastructure and user website content logically independent.

## 8. CMS Integration

- Every managed website page should load the required CMS runtime scripts.
- Provide an administrator-only floating Edit Page control.
- Allow administrators to open the current page directly in the editor.
- Visitors should not see administrative controls.
- Allow administrators to navigate between pages while managing the website.
- Provide a separate admin interface accessible from the website.
- Ensure the admin interface can identify the current page and its repository path.

## 9. GitHub Publishing

- Read and write website files through GitHub APIs.
- Publish normal pages as static HTML.
- Publish blog posts as static HTML.
- Upload staged images and library assets.
- Update blog channel listings and configuration.
- Support multiple file updates in one publishing operation.
- Display publishing progress and success or failure messages.
- Avoid requiring users to understand Git commits, trees, blobs or branches.
- Maintain the actual repository history through GitHub's native functionality.

## 10. Website Deployment

- Support GitHub Pages as the primary deployment target.
- Provide deployment configuration using GitHub Actions.
- Publish the contents of `/www/` as the website root.
- Include `/lib/` in the deployed website at the root-level `/lib/` path.
- Keep CMS source files and other repository infrastructure out of the public website output.
- Support GitHub Pages project-site base paths and custom domains.
- Allow the static output to be deployed to other compatible hosting providers.

## 11. Contact and Email Integration

- Do not implement a server-side email system.
- Support ordinary `mailto:` links.
- Allow optional integration with external form submission providers.
- Support configurable third-party contact form endpoints.
- Keep provider credentials and integration settings out of public source code where possible.
- Clearly explain the limitations of backend-free email handling.

## 12. Configuration and Settings

- Website configuration.
- Repository and branch configuration.
- Site base URL and deployment path.
- Blog channel configuration.
- Asset library manifest.
- CMS integration configuration.
- Optional contact form integration.
- Publishing and preview settings.

## 13. Security and Reliability

- Never embed PATs in application source code or repository files.
- Never persist PATs beyond the active browser session.
- Use narrowly scoped GitHub permissions.
- Treat custom HTML and JavaScript as potentially untrusted.
- Use sandboxed previews.
- Avoid exposing authentication state to website scripts.
- Validate file paths and prevent path traversal.
- Prevent normal editing operations from modifying `/lib/essential/`.
- Warn about destructive file operations.
- Handle GitHub API rate limits and failures.
- Preserve existing page code wherever possible.

## 14. Future Possibilities

- Revision browser and content restoration.
- RSS feed generation.
- Advanced blog pagination and filtering.
- Custom page templates.
- Theme management.
- Custom reusable components.
- Additional static hosting providers.
- Additional Git-based storage providers.
- Import existing static websites.
- Improved media library search.
- Interactive scientific and educational content support.
