# Hugo Retro Blog

A modern retro blog theme for Hugo with 5 distinctive, switchable designs inspired by different decades.

## Features

- **Statically Exported** — Pure HTML, zero server overhead
- **5 Retro Themes** — Switch between designs instantly
- **Responsive Design** — Works on mobile, tablet, desktop
- **Fast & Simple** — Git-based workflow, no CMS needed
- **Production Ready** — Deploy to DigitalOcean, Vercel, Netlify, anywhere

## Themes

1. **Terracotta Dream** — Warm 70s vibes with earth tones, serif typography
2. **Neon Rebellion** — Bold 80s maximalism with hot pink & cyan neon
3. **Grunge Archive** — Moody 90s aesthetics with distressed textures
4. **Cyber Sunset** — Sleek Y2K futurism with gradients & glows
5. **Warm Minimal** — Contemporary retro with soft tones & elegant spacing

## Quick Start

### Local Development

```bash
# Navigate to the project
cd hugo-retro-blog

# Start local server
hugo server

# Visit http://localhost:1313
```

The theme switcher dropdown (top-right) lets you preview all 5 designs. Your preference is saved to localStorage.

### Adding Posts

Create a new markdown file in `/content/posts/`:

```markdown
---
title: "Your Post Title"
date: 2024-01-15
draft: false
---

Your content here...
```

Then run `hugo server` to see it live.

### Building for Production

```bash
hugo

# Static files are in /public/
```

## Deployment to DigitalOcean

### Setup

1. Push your repo to GitHub
2. Create a DigitalOcean App Platform project
3. Connect your GitHub repo
4. Set build command: `hugo`
5. Set output directory: `public`
6. Deploy

### Auto-Rebuild on Push

Every `git push` triggers a rebuild and redeploy automatically.

### Manual Posts (Git Workflow)

1. Write post in `/content/posts/post-name.md`
2. Commit: `git add . && git commit -m "post: add new blog post"`
3. Push: `git push`
4. Your DigitalOcean app rebuilds automatically

## Customization

### Change Site Title & Description

Edit `config.toml`:

```toml
title = "My Awesome Blog"
description = "A collection of thoughts"
author = "Your Name"
```

### Modify Themes

Each theme lives in `/themes/retro-blog/static/css/themes/`:

- `terracotta.css`
- `neon.css`
- `grunge.css`
- `cyber.css`
- `warm.css`

Edit the CSS variables to customize colors, fonts, spacing.

### Add Custom Fonts

Edit `/themes/retro-blog/static/css/base.css` and add fonts to the `@import` statement.

## Project Structure

```
hugo-retro-blog/
├── config.toml              # Hugo config
├── content/
│   └── posts/              # Your blog posts
│       ├── welcome.md
│       ├── modern-retro-design.md
│       └── static-sites-are-fast.md
└── themes/
    └── retro-blog/         # Theme directory
        ├── layouts/        # HTML templates
        ├── static/
        │   ├── css/        # Stylesheets
        │   │   ├── base.css
        │   │   └── themes/
        │   │       ├── base-theme.css
        │   │       ├── terracotta.css
        │   │       ├── neon.css
        │   │       ├── grunge.css
        │   │       ├── cyber.css
        │   │       └── warm.css
        │   └── js/         # JavaScript
        │       └── theme-switcher.js
        └── theme.toml      # Theme metadata
```

## How It Works

### Static Export

Hugo reads your markdown files during build and generates static HTML. No server processing happens when visitors load your site.

### Theme Switching

The theme switcher is client-side only:
1. Dropdown selector in top-right
2. Click to switch themes
3. CSS file is loaded dynamically
4. Preference saved to localStorage
5. Works completely offline

### Git Workflow

- Write posts in markdown
- Commit to GitHub
- GitHub Action (via DigitalOcean) rebuilds the site
- Deploy to DigitalOcean App Platform

## No Backend Required

Everything is static HTML. No database, no API server, no authentication. Your blog is just files.

If you want to add a backend later (for comments, forms, etc.), it's a separate service. The blog itself stays static.

## License

MIT

---

Built with Hugo. Designed for static export. Ready to deploy.
