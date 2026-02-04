# CLAUDE.md - AI Assistant Guide

This document provides context for AI assistants working with this repository.

## Project Overview

This is **david206.github.io** - a personal blog/portfolio website for David Shimon, hosted on GitHub Pages. The repository contains the **compiled output** of a Hugo static site generator, not the source files.

**Key Facts:**
- **Site URL:** https://david206.github.io
- **Primary Language:** Hebrew (he-IL), with English (en) support
- **Static Site Generator:** Hugo v0.126.1
- **Theme:** no-style-please (minimalist, nearly CSS-free theme)

## Repository Structure

```
david206.github.io/
├── index.html          # Redirect to /he/ (Hebrew homepage)
├── index.xml           # RSS feed
├── sitemap.xml         # XML sitemap
├── 404.html            # Custom 404 error page
├── about/              # About page
├── categories/         # Categories listing
├── tags/               # Tags listing
├── css/                # Compiled CSS assets (hashed filenames)
├── js/                 # JavaScript files
├── posts/              # Blog posts (language-neutral URLs)
├── en/                 # English language version
│   ├── index.html
│   ├── posts/
│   └── sitemap.xml
└── he/                 # Hebrew language version (default)
    ├── index.html
    ├── posts/
    └── sitemap.xml
```

## Important: Output-Only Repository

**This repository contains only compiled/built output, not source files.**

- No `.md` content files
- No Hugo configuration (`config.toml`, `hugo.toml`)
- No theme source files
- No build scripts

The source repository (with markdown content and Hugo configuration) exists separately. When making content changes, you would typically:
1. Edit markdown files in the source repository
2. Run `hugo` to build
3. Copy/commit the output to this repository

## Technology Stack

| Component | Technology |
|-----------|------------|
| Static Site Generator | Hugo 0.126.1 |
| Theme | no-style-please |
| Hosting | GitHub Pages |
| Languages | Hebrew (primary), English |
| Styling | Minimal CSS with dark/light/auto mode |
| Features | Code syntax highlighting, ToC, RTL support |

## Site Features

### Bilingual Support
- Hebrew (`/he/`) - Default, right-to-left text direction
- English (`/en/`) - Left-to-right text direction
- Root `/` redirects to `/he/`

### Theme Modes
The site supports three appearance modes via the `body` attribute:
- `a="dark"` - Dark mode
- `a="light"` - Light mode
- `a="auto"` - System preference detection

### Content Types
- Blog posts (located in `/posts/` and language-specific directories)
- Static pages (About, etc.)
- Categories and Tags (structure exists but currently empty)

## Blog Posts

Current posts include:
- `first_post` - Introductory post
- `test-highlight` - Code syntax highlighting examples
- `test-markdown` - Markdown formatting tests
- `test-cjk` - East Asian language support
- `test-tex` - LaTeX/math notation testing
- Various dated posts (`2020-07-*`) - Demo/test content

## Development Workflows

### Viewing the Site Locally
Since this is static HTML, you can serve it with any static file server:
```bash
# Python
python -m http.server 8000

# Node.js (npx)
npx serve .
```

### Making Changes
For content changes, the typical workflow is:
1. Locate the Hugo source repository
2. Edit markdown content files
3. Run `hugo` to rebuild
4. Copy generated files to this repository
5. Commit and push

### Direct HTML Edits
For small fixes, HTML files can be edited directly, but this is not recommended as changes will be overwritten on the next Hugo build.

## File Naming Conventions

- CSS files use content-hashed names for cache busting (e.g., `main.c5af9bae...css`)
- Post directories follow the pattern: `YYYY-MM-DD-slug` or just `slug`
- Language-specific content is prefixed with language code directories (`/en/`, `/he/`)

## Git Workflow

- **Main branch:** Contains the live site content
- **Feature branches:** Use `claude/` prefix for AI-assisted changes
- **Deployment:** GitHub Pages automatically deploys from the main branch

## SEO and Metadata

- `sitemap.xml` at root and in language directories
- RSS feeds (`index.xml`)
- Proper canonical URLs
- Generator meta tag identifies Hugo version

## Limitations and Notes

1. **No CI/CD pipeline** - No automated build/deploy workflows
2. **No .gitignore** - All generated files are tracked
3. **Categories/Tags empty** - Structure exists but not populated
4. **No search functionality** - Static site limitation
5. **No comments system** - Would require external service

## Common Tasks for AI Assistants

### Safe Operations
- Reading and analyzing HTML/CSS content
- Checking site structure and links
- Reviewing accessibility
- Creating documentation

### Requires Caution
- Direct HTML edits (will be overwritten by Hugo)
- Adding new pages (need to match Hugo's output format)
- Modifying CSS (uses hashed filenames)

### Not Possible Without Source
- Adding new blog posts properly
- Changing site configuration
- Modifying theme templates
- Updating menu structure

## Links and Resources

- **Live Site:** https://david206.github.io
- **Theme:** [riggraz/no-style-please](https://github.com/riggraz/no-style-please)
- **Hugo Documentation:** https://gohugo.io/documentation/
