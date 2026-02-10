# Deployment Guide: DigitalOcean

This guide explains how to deploy your Hugo retro blog to DigitalOcean with auto-rebuild on push.

## Prerequisites

- GitHub account with your repo
- DigitalOcean account
- Git installed locally

## Step 1: Prepare Your GitHub Repo

1. Create a new GitHub repo (or use existing one)
2. Push this blog code to GitHub:

```bash
cd hugo-retro-blog
git init
git add .
git commit -m "Initial commit: retro blog setup"
git remote add origin https://github.com/YOUR_USERNAME/hugo-retro-blog.git
git branch -M main
git push -u origin main
```

## Step 2: Create DigitalOcean App

### Via DigitalOcean Dashboard

1. Go to [DigitalOcean Apps](https://cloud.digitalocean.com/apps)
2. Click **"Create App"**
3. Choose **"GitHub"** as the source
4. Authorize GitHub access if prompted
5. Select your repository
6. Choose **"main"** branch

### Configure Build

1. Under **"Buildpack"** section, select **"Static Site Generator"**
2. Set these values:
   - **Build Command**: `hugo`
   - **Output Directory**: `public`
   - **HTTP Port**: Leave blank (static sites don't need a port)

### Configure Hosting

1. Set a custom domain (or use DigitalOcean's auto-generated URL)
2. Review and create the app

DigitalOcean will now:
- Detect Hugo automatically
- Run `hugo` on every push
- Deploy the `/public` folder
- Give you a live URL

## Step 3: Deploy

Every push to `main` triggers auto-deploy:

```bash
git add .
git commit -m "post: add new blog post"
git push origin main
```

Within 2-3 minutes, your site rebuilds and deploys.

## Step 4: Custom Domain (Optional)

1. In your DigitalOcean App settings
2. Go to **"Settings"** → **"Domain"**
3. Add your custom domain
4. Update your domain's DNS records to point to DigitalOcean
5. SSL certificate is auto-provisioned

## Updating Your Blog

### To Add a New Post

```bash
# Create new post
echo "---
title: 'My New Post'
date: $(date +%Y-%m-%d)
draft: false
---

Your content here" > content/posts/my-post.md

# Test locally
hugo server

# Push to deploy
git add content/posts/my-post.md
git commit -m "post: add my new post"
git push origin main
```

Your site rebuilds automatically.

### To Change Site Title

1. Edit `config.toml`:
```toml
title = "New Blog Title"
```

2. Push to deploy:
```bash
git add config.toml
git commit -m "docs: update site title"
git push origin main
```

### To Customize a Theme

1. Edit theme CSS in `themes/retro-blog/static/css/themes/`
2. Save and test locally: `hugo server`
3. Push to deploy:
```bash
git add themes/retro-blog/static/css/themes/
git commit -m "design: customize theme colors"
git push origin main
```

## Monitoring Deployments

In DigitalOcean Dashboard:

1. Go to your app
2. Click **"Deployments"** tab
3. See build status and logs
4. View live URL

## Troubleshooting

### Build Fails

Click the failed deployment to see logs. Common issues:

- **Hugo not found**: Make sure `/public` exists and build command is `hugo`
- **Missing content**: Check frontmatter (title, date, draft status)
- **Path issues**: Verify theme path is `./themes/retro-blog`

### Site Looks Wrong

1. Check theme switcher (top-right) — you might be viewing wrong theme
2. Clear browser cache
3. Hard refresh: `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (Mac)

### SSL Certificate

Auto-provisioned by DigitalOcean. Typically appears within 24 hours of domain setup.

## Cost

- DigitalOcean App Platform is **free for static sites**
- No database, no server, no charges
- You only pay if you use dynamic services (databases, compute, etc.)

## Scaling

Your blog can serve millions of requests:

- CDN edge caching handled by DigitalOcean
- No server to crash
- Pure static files = unlimited concurrent users
- Latency depends on geography (DigitalOcean has global CDN)

## Advanced: Custom Deployment Script

If you need more control, use the GitHub Actions workflow:

1. Add these secrets in GitHub (Repo → Settings → Secrets):
   - `DO_HOST` — Your DigitalOcean Droplet IP
   - `DO_USER` — SSH username
   - `DO_SSH_KEY` — Your private SSH key

2. GitHub Actions will auto-deploy on push

See `.github/workflows/build-and-deploy.yml` for details.

## Summary

Your workflow is now:

1. Write post: `content/posts/my-post.md`
2. Test: `hugo server`
3. Commit: `git commit -m "post: add post"`
4. Push: `git push origin main`
5. **Done** — DigitalOcean rebuilds & deploys automatically

No FTP, no manual uploads, no server management. Just git and Hugo.

---

Your blog is now live and auto-deployable. 🚀
