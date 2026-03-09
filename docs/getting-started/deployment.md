---
icon: lucide/upload-cloud
---

# Deployment

This guide covers how to deploy your Zensical site to GitHub Pages and other hosting providers.

## GitHub Pages (Recommended)

This template includes a pre-configured GitHub Actions workflow that automatically builds and deploys your site whenever you push to the `main` branch.

### How It Works

1. You push changes to the `main` branch
2. GitHub Actions automatically runs `zensical build`
3. The built site is deployed to GitHub Pages
4. Your site is live at `https://yourusername.github.io/your-repo/`

### Setup Steps

1. **Enable GitHub Pages** in your repository settings:
    - Go to **Settings** → **Pages**
    - Under **Source**, select **GitHub Actions**

2. **Push to main** — the workflow will automatically trigger:

    ```bash
    git add .
    git commit -m "Update site content"
    git push origin main
    ```

3. **Check deployment status** — go to the **Actions** tab in your repository to monitor the build.

### Workflow Configuration

The deployment workflow is located at `.github/workflows/deploy.yml`:

```yaml
name: Deploy Zensical Site to GitHub Pages
on:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: "pages"
  cancel-in-progress: true
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.x'
      - run: pip install -r requirements.txt
      - run: zensical build --clean
      - uses: actions/upload-pages-artifact@v3
        with:
          path: site/
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

## Manual Build & Deploy

If you prefer to deploy manually:

```bash
# Build the site
zensical build --clean

# The output is in the site/ directory
ls site/
```

You can then upload the contents of `site/` to any static hosting provider.

## Other Hosting Options

### Netlify

1. Connect your repository to Netlify
2. Set the build command to `pip install -r requirements.txt && zensical build`
3. Set the publish directory to `site`

### Vercel

1. Connect your repository to Vercel
2. Set the build command to `pip install -r requirements.txt && zensical build`
3. Set the output directory to `site`

### Self-Hosted

Build locally and upload the `site/` directory to your web server:

```bash
zensical build --clean
rsync -avz site/ user@server:/var/www/html/
```

!!! tip "Custom domain"
    To use a custom domain with GitHub Pages, add a `CNAME` file to your `docs/` directory containing your domain name, and configure DNS accordingly.
