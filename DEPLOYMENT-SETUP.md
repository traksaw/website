# Deployment Setup Instructions

## GitHub Pages Configuration Required

Due to OAuth scope limitations, the GitHub Actions workflow file needs to be added manually or with elevated permissions.

## Option 1: Manual Setup via GitHub Web UI (Recommended)

### Step 1: Enable GitHub Pages
1. Go to https://github.com/Philly-AI-Tech-Alliance/website/settings/pages
2. Under "Build and deployment":
   - Source: Select "GitHub Actions"
3. Save the settings

### Step 2: Add the Workflow File
The workflow file is already in the repository at `.github/workflows/deploy.yml` but may need to be committed with proper permissions.

Two ways to do this:

**Method A: Via GitHub Web UI**
1. Go to https://github.com/Philly-AI-Tech-Alliance/website
2. Navigate to `.github/workflows/`
3. Click "Add file" → "Create new file"
4. Name it: `deploy.yml`
5. Copy the content from the local file `.github/workflows/deploy.yml`
6. Commit directly to main

**Method B: Via Git with Proper Token**
```bash
# If you have a Personal Access Token with 'workflow' scope:
cd /path/to/website
git add .github/workflows/deploy.yml
git commit -m "ci: add GitHub Actions deployment workflow"
git push origin main
```

### Step 3: Verify Deployment
1. Go to https://github.com/Philly-AI-Tech-Alliance/website/actions
2. You should see the "Deploy Hugo Site to GitHub Pages" workflow
3. If not triggered automatically, click "Run workflow"
4. Wait for the deployment to complete
5. Visit https://philly-ai-tech-alliance.github.io/website/

## Option 2: Alternative Deployment Method

If GitHub Pages with Actions doesn't work, here are alternatives:

### Deploy from Branch
1. Build the site locally:
   ```bash
   cd website
   hugo --minify
   ```
2. Create a `gh-pages` branch:
   ```bash
   git checkout --orphan gh-pages
   cp -r public/* .
   git add .
   git commit -m "Deploy site"
   git push origin gh-pages
   ```
3. In repository settings, set Pages source to `gh-pages` branch

### Deploy to Netlify
1. Connect repository to Netlify
2. Build command: `hugo --minify`
3. Publish directory: `public`
4. Update `baseURL` in `hugo.toml` to Netlify URL

## Workflow File Content

The workflow file (`.github/workflows/deploy.yml`) contains:

```yaml
name: Deploy Hugo Site to GitHub Pages

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

defaults:
  run:
    shell: bash

jobs:
  build:
    runs-on: ubuntu-latest
    env:
      HUGO_VERSION: 0.154.0
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          submodules: recursive
          fetch-depth: 0

      - name: Setup Hugo
        uses: peaceiris/actions-hugo@v3
        with:
          hugo-version: '0.154.0'
          extended: true

      - name: Setup Pages
        id: pages
        uses: actions/configure-pages@v5

      - name: Build with Hugo
        env:
          HUGO_CACHEDIR: ${{ runner.temp }}/hugo_cache
          HUGO_ENVIRONMENT: production
        run: |
          hugo \
            --minify \
            --baseURL "${{ steps.pages.outputs.base_url }}/"

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./public

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

## Troubleshooting

### Workflow not triggering
- Check that GitHub Pages source is set to "GitHub Actions"
- Manually trigger via Actions tab
- Check workflow file syntax

### Build failures
- Check Hugo version compatibility
- Verify theme submodule is properly initialized
- Review build logs in Actions tab

### 404 errors on site
- Verify `baseURL` in `hugo.toml` matches deployment URL
- Check that all internal links use relative paths
- Ensure content files have proper front matter

## Verification Checklist

After setup:
- [ ] GitHub Pages enabled with "GitHub Actions" source
- [ ] Workflow file exists in `.github/workflows/deploy.yml`
- [ ] Workflow runs successfully in Actions tab
- [ ] Site accessible at https://philly-ai-tech-alliance.github.io/website/
- [ ] All pages load correctly
- [ ] Navigation works
- [ ] Links are functional

## Need Help?

If you encounter issues:
1. Check GitHub Actions logs for error messages
2. Open an issue in the website repository
3. Ask in GitHub Discussions
4. Email: website@philly-ai-tech.org

---

**Status**: Workflow file created locally, awaiting manual push with proper permissions
**Last Updated**: March 2026
