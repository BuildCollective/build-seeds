
# GitPages

## A Browser-Based, GitHub-Powered CMS for Static Websites

### 1. Concept

GitPages is an open-source, zero-backend content management system designed to let anyone manage a static website directly through a browser.

It uses GitHub as the storage and publishing backend. Users deploy GitPages through GitHub Pages, create a Personal Access Token (PAT), and log into the administration interface to manage their website.

The application communicates directly with GitHub APIs. There is no application server, database, traditional CMS backend, or mandatory local development environment.

Users should be able to manage an existing website without having to understand Git, write code, or manually upload files through GitHub.

### 2. Problem

Static websites are fast, inexpensive and relatively easy to host. However, maintaining their content often requires technical knowledge.

Even simple operations such as editing a contact page, publishing a news article or replacing an image can require modifying HTML and committing changes through Git.

Traditional CMS platforms solve this problem but often introduce databases, servers, hosting requirements, maintenance and additional complexity.

GitPages aims to bridge this gap.

It provides a visual publishing interface while retaining the simplicity and portability of static websites.

### 3. Product Goals

- Make static website content editable through a browser.
- Use GitHub repositories as the content storage system.
- Avoid application servers and databases.
- Provide a non-technical publishing experience.
- Support existing HTML websites rather than forcing users into a website builder.
- Support multiple independent blog sections.
- Provide reusable CSS, JavaScript and image libraries.
- Keep website content portable and framework-independent.
- Make deployment straightforward through GitHub Pages.

### 4. Target Audience

- Individuals maintaining personal websites.
- Freelancers and creative professionals.
- Small businesses.
- Educational websites.
- Research groups and laboratories.
- Static website developers.
- Designers who want to provide clients with a simple content editor.
- Organisations that need lightweight publishing without maintaining a backend.

### 5. Core Product Philosophy

#### No Backend

The entire CMS operates in the browser. GitHub APIs handle repository access and file operations.

#### No Database

Website content, configuration and assets are stored as files in the repository.

#### No Git Knowledge Required

Users interact with pages, posts, assets and publishing actions. Git's underlying operations remain invisible.

#### Existing Website Compatibility

GitPages should work with websites built using ordinary HTML, CSS and JavaScript.

It should not force users to adopt a specific frontend framework or redesign their website.

#### Visual Editing with Code Freedom

Users can edit content using a WordPress-like rich-text editor or switch to HTML source mode for complete control.

#### User-Owned Infrastructure

Users control their repositories, content, hosting and GitHub credentials.

### 6. Product Workflow

1. Clone the GitPages repository.
2. Create or configure a GitHub repository.
3. Enable GitHub Pages using the supplied deployment workflow.
4. Open the deployed website.
5. Enter a GitHub PAT in the admin login interface.
6. Browse existing pages.
7. Edit pages or create new ones.
8. Create blog channels such as News, Jobs or Research.
9. Publish posts into the selected channel.
10. Manage reusable CSS, JavaScript and common images through the asset library.

The user should not need to install Git, Node.js, Python or any other development tools.

### 7. Website Management Model

GitPages distinguishes between three primary content types.

#### Normal Pages

Ordinary website pages such as:

- Home
- About
- Contact
- Services
- Portfolio

These can be created, edited, renamed and deleted through the page manager.

#### Blog Channels

Independent publishing sections within a website.

Examples:

- /news/
- /jobs/
- /research/

Each channel has its own listing page and collection of posts.

#### Blog Posts

Individual articles belonging to a selected blog channel.

Posts are generated as standalone static HTML pages and included in the appropriate channel listing.

### 8. Editing Experience

The page editor provides two modes.

**Visual Editor**

A WordPress-like rich-text editor for writing and formatting content without manually editing HTML.

**Code Editor**

Displays the generated HTML and allows users to modify or replace it with their own code.

The two modes should coexist. The system should preserve custom HTML elements even when they cannot be fully represented by the visual editor.

### 9. Asset Management Philosophy

GitPages separates reusable website assets from content-specific media.

Reusable assets are managed through a central library:

- CSS stylesheets.
- JavaScript files.
- Common website images.

Uploaded CSS and JavaScript files receive unique shortnames and can be selected from the editor. The CMS generates their corresponding HTML references.

Images selected while writing a post or page are staged in browser memory and uploaded together when the content is submitted.

### 10. Technical Scope

GitPages is intended to be a client-side application.

Primary technologies and interfaces:

- HTML, CSS and JavaScript.
- GitHub REST API.
- GitHub Git Data API where atomic multi-file publishing is required.
- GitHub Pages.
- GitHub Actions for deployment.
- Browser-based rich-text editor.

No mandatory server-side runtime or database is required.

### 11. What GitPages Is Not

- It is not a conventional server-based CMS.
- It is not a website hosting service.
- It is not a drag-and-drop website builder.
- It is not a replacement for GitHub.
- It does not provide native server-side email delivery.
- It does not require users to use a specific frontend framework.

### 12. Long-Term Vision

GitPages should evolve into a general-purpose publishing interface for static websites.

Future versions may support advanced content templates, RSS feeds, reusable components, interactive educational experiences and additional static hosting providers.

The central philosophy should remain unchanged: users own their websites, repositories and content, while GitPages provides an accessible interface for managing them.
