# Quick Start Guide

## Run Locally

```bash
cd hugo-retro-blog
hugo server
```

Visit **http://localhost:1313** in your browser.

You'll see the blog with 3 example posts. The **theme switcher** is in the top-right corner — click to preview all 5 designs.

## Test the Themes

Switch between these by selecting from the dropdown:

1. **Terracotta Dream** — Warm, earthy 70s aesthetic
2. **Neon Rebellion** — Bold, glowing 80s vibes
3. **Grunge Archive** — Moody, distressed 90s style
4. **Cyber Sunset** — Sleek Y2K futurism with gradients
5. **Warm Minimal** — Clean, contemporary retro

Your theme choice is saved locally — refresh the page, it remembers your pick.

## Folder Structure

```
hugo-retro-blog/
├── config.toml           # Site config
├── content/posts/        # Your blog posts go here
├── themes/retro-blog/    # The theme (don't edit unless customizing)
└── public/               # Generated site (created by `hugo`)
```

## Add a New Post

1. Create a file: `content/posts/my-post.md`

```markdown
---
title: "My Post Title"
date: 2024-01-20
draft: false
---

# Your content here

This is your blog post.
```

2. Save and refresh your browser at http://localhost:1313
3. Your post appears on the blog

## Deploy to DigitalOcean

### Option 1: DigitalOcean App Platform (Recommended)

1. Push this repo to GitHub
2. Go to DigitalOcean → App Platform
3. Connect GitHub repo
4. Set these build settings:
   - **Build Command**: `hugo`
   - **Output Directory**: `public`
5. Deploy

Every `git push` automatically rebuilds and deploys your blog.

### Option 2: Manual Deploy to VM

1. SSH into your DigitalOcean droplet
2. Clone your repo
3. Run `hugo` to build
4. Serve the `/public` folder with Nginx/Apache

## Writing Posts

### Post Frontmatter

Every post needs this header:

```markdown
---
title: "Your Post Title"
date: 2024-01-20
draft: false
---
```

- `title` — Your post title (shows in list + browser)
- `date` — Publication date (format: YYYY-MM-DD)
- `draft` — Set to `false` to publish, `true` to hide

### Markdown Features

Standard markdown works:

```markdown
# Heading 1
## Heading 2

**Bold text** and *italic text*

- Bullet list
- Item 2

1. Numbered list
2. Item 2

> Blockquote text

`inline code` and ```code blocks```

[Link text](https://example.com)
```

Hugo processes this and generates beautiful HTML.

## Customize the Site

### Site Title & Description

Edit `config.toml`:

```toml
title = "My Awesome Blog"

[params]
  description = "My thoughts on design & code"
  author = "Your Name"
```

### Theme Colors

Each theme lives in `themes/retro-blog/static/css/themes/`:

Open `terracotta.css` (or any theme) and edit the CSS variables:

```css
:root {
  --color-background: #faf8f3;
  --color-accent: #c85a17;
  /* etc */
}
```

### Add Google Analytics

In `config.toml`:

```toml
[params]
  googleAnalytics = "G-XXXXXXXXXX"
```

## Workflow

1. **Write** — Add markdown files to `/content/posts/`
2. **Preview** — Run `hugo server`, check http://localhost:1313
3. **Commit** — `git add . && git commit -m "post: add my new post"`
4. **Push** — `git push origin main`
5. **Deploy** — DigitalOcean auto-rebuilds and deploys (if App Platform)

That's it. Your blog is live.

## Next Steps

- [ ] Change site title in `config.toml`
- [ ] Write your first post
- [ ] Push to GitHub
- [ ] Set up DigitalOcean deployment
- [ ] Share your blog!

---

Questions? Check `README.md` for more details.
