
# GitPages

### Your website. Your repository. Your publishing freedom.

GitPages is an open-source, browser-based content management system for static websites.

It uses GitHub repositories as its storage and publishing backend, allowing users to manage website pages, blog posts, images, CSS and JavaScript through a visual administration interface.

No backend. No database. No mandatory installation.

## What is GitPages?

Static websites are fast, affordable and easy to host, but editing their content often requires modifying HTML or using developer tools.

GitPages provides a browser-based interface for managing these websites without introducing a conventional server-based CMS.

Users deploy GitPages through GitHub Pages, authenticate using their own GitHub Personal Access Token (PAT), and manage their website directly from the browser.

All repository operations are handled through GitHub APIs.

## Key Features

- **Browser-only CMS:** No application server or database.
- **PAT authentication:** Connect directly to your GitHub repository.
- **Page management:** Browse, create and edit existing HTML pages.
- **Visual editor:** WordPress-like rich-text editing.
- **HTML editor:** Direct access to generated HTML and custom code.
- **Multiple blog channels:** Manage independent sections such as News, Jobs and Research.
- **Asset library:** Manage reusable CSS, JavaScript and common images.
- **Deferred image uploads:** Stage images while writing and upload them when submitting.
- **Static publishing:** Generate ordinary HTML pages.
- **GitHub Pages deployment:** Use GitHub Actions for website deployment.
- **Portable content:** Website content remains independent of GitPages.

## How It Works

1. Clone the GitPages repository.
2. Configure GitHub Pages.
3. Create a GitHub PAT with the required repository permissions.
4. Open the deployed website.
5. Log into the administration interface.
6. Browse and edit website pages.
7. Create blog channels and publish posts.
8. Manage reusable assets through the asset library.

GitPages communicates directly with GitHub APIs from the browser.

GitHub handles repository storage and its native version history. GitHub Actions handles website deployment.

## Repository Structure

```text
GitPages/
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── docs/
│
├── lib/
│   ├── essential/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── asset-manifest.json
│
└── www/
    ├── index.html
    ├── about.html
    ├── contact.html
    ├── assets/
    │   └── uploads/
    ├── news/
    │   ├── index.html
    │   └── posts/
    └── jobs/
        ├── index.html
        └── posts/
```

### Directory Responsibilities

| Directory | Purpose |
|---|---|
| `lib/essential/` | Protected CMS infrastructure |
| `lib/css/` | Reusable stylesheets |
| `lib/js/` | Reusable JavaScript |
| `lib/images/` | Common website images |
| `www/` | Public website source |
| `www/assets/uploads/` | Page and post images |
| `docs/` | Project documentation |

The deployment workflow publishes the contents of `www/` and the `lib/` directory at the website root.

## Page Editing

GitPages provides two editing modes.

### Visual Mode

A WordPress-like rich-text editing experience for writing and formatting content.

### Code Mode

Displays the generated HTML and allows users to modify or paste their own code.

Both modes operate on the same page content.

## Blog Management

GitPages supports multiple independent blog channels.

Example:

```text
/news/
/jobs/
/research/
```

Each channel has its own landing page and posts.

Administrators can create a post and select its destination channel during publishing.

## Asset Management

GitPages separates reusable website assets from content-specific images.

### Reusable Library

- CSS stylesheets in `/lib/css/`
- JavaScript files in `/lib/js/`
- Common images in `/lib/images/`

Assets receive unique shortnames and can be selected through the editor.

### Content Images

Images selected while writing a page or post remain in browser memory until submission.

They are uploaded together with the associated content into `/www/assets/uploads/`.

## Authentication and Security

GitPages uses GitHub Personal Access Tokens.

- PATs are entered at login.
- PATs remain in browser memory only.
- No persistent credential storage.
- Explicit Forget PAT / Logout functionality.
- Fine-grained repository permissions are recommended.

Custom HTML and JavaScript should be treated as untrusted during preview and isolated from the administration session.

Never commit a PAT into the repository.

## Contact Forms

GitHub Pages cannot send emails directly.

GitPages can support ordinary email links and optional third-party form submission services without requiring its own backend.

## Technology

- HTML
- CSS
- JavaScript
- GitHub REST API
- GitHub Git Data API
- GitHub Pages
- GitHub Actions

The CMS does not require a conventional application backend or database.

## Project Status

GitPages is a proposed open-source project. The initial development focus is the browser-only architecture, repository integration, page editing, asset management and multiple blog channels.

See `roadmap.md` for planned development stages.

## Documentation

- `idea.md` — Product concept and goals.
- `features.md` — Feature requirements.
- `architecture.md` — Technical architecture.
- `roadmap.md` — Development plan.

## License

License to be selected before the public release.

## Project Philosophy

Your website should remain yours.

GitPages provides the interface. GitHub provides the storage and publishing infrastructure. You retain control over your repository, website and content.
