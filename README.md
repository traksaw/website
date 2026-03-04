# Philly AI Tech Alliance Website

Official website for the Philly AI Tech Alliance - a community hub for AI practitioners in Philadelphia.

**Live Site**: [https://philly-ai-tech-alliance.github.io/website/](https://philly-ai-tech-alliance.github.io/website/)

## About

This website serves as the public-facing platform for the Philly AI Tech Alliance, providing information about:
- Our mission and community
- Educational resources and learning paths
- Open source projects
- Events and workshops
- Ways to get involved

## Technology Stack

- **Static Site Generator**: [Hugo](https://gohugo.io/) v0.154+
- **Theme**: [PaperMod](https://github.com/adityatelange/hugo-PaperMod)
- **Deployment**: GitHub Pages via GitHub Actions
- **Content**: Markdown files
- **Styling**: Theme-based with custom configurations

## Prerequisites

To work on this website locally, you need:

- **Hugo**: v0.154.0 or higher (extended version)
  - Install via Homebrew (macOS): `brew install hugo`
  - Or download from [Hugo Releases](https://github.com/gohugoio/hugo/releases)
- **Git**: For version control
- **Text Editor**: VS Code, Sublime Text, or your preferred editor

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/Philly-AI-Tech-Alliance/website.git
cd website
```

### 2. Initialize Submodules

The theme is included as a git submodule:

```bash
git submodule update --init --recursive
```

### 3. Start Local Development Server

```bash
hugo server -D
```

The site will be available at `http://localhost:1313/website/`

- `-D` flag includes draft content
- Server automatically reloads when files change
- Press `Ctrl+C` to stop the server

### 4. Make Your Changes

Edit content files in the `content/` directory or configuration in `hugo.toml`.

### 5. Build for Production

```bash
hugo --minify
```

The built site will be in the `public/` directory.

## Directory Structure

```
website/
├── .github/
│   └── workflows/
│       └── deploy.yml          # GitHub Actions deployment workflow
├── archetypes/                 # Content templates
├── content/                    # Website content (Markdown files)
│   ├── _index.md              # Home page
│   ├── about.md               # About page
│   ├── projects.md            # Projects page
│   ├── learn.md               # Learning resources page
│   ├── events.md              # Events page
│   └── contribute.md          # Get involved page
├── docs/
│   └── BRAND-GUIDELINES.md    # Brand and design guidelines
├── layouts/                    # Custom Hugo templates (if needed)
├── static/
│   └── images/                # Static images and assets
├── themes/
│   └── PaperMod/              # Hugo theme (git submodule)
├── hugo.toml                  # Hugo configuration file
└── README.md                  # This file
```

## Content Management

### Adding a New Page

1. Create a new Markdown file in `content/`:

```bash
hugo new content/your-page-name.md
```

2. Edit the front matter and content:

```markdown
---
title: "Your Page Title"
description: "Page description for SEO"
---

# Your Content Here
```

3. Add the page to navigation in `hugo.toml` if needed:

```toml
[[menu.main]]
  identifier = "your-page"
  name = "Your Page"
  url = "/your-page-name/"
  weight = 70
```

### Editing Existing Pages

Simply edit the Markdown files in `content/`. Changes will appear immediately in the development server.

### Front Matter Fields

Common front matter fields:

```yaml
---
title: "Page Title"           # Required
description: "SEO description" # Recommended
date: 2026-03-03              # Optional
draft: false                   # Set true to hide from production
tags: ["ai", "community"]      # Optional
---
```

## Configuration

### Main Configuration File

`hugo.toml` contains all site configuration:

- **Site settings**: URL, title, language
- **Menu**: Navigation items
- **Theme parameters**: PaperMod-specific settings
- **Social links**: GitHub, LinkedIn, Slack, email
- **SEO settings**: Description, keywords

### Key Configuration Sections

#### Base Settings
```toml
baseURL = 'https://philly-ai-tech-alliance.github.io/website/'
title = 'Philly AI Tech Alliance'
theme = 'PaperMod'
```

#### Navigation Menu
Edit `[menu.main]` sections to add/remove/reorder navigation items.

#### Social Links
Edit `[[params.socialIcons]]` sections to modify social media links.

#### Home Page
Edit `[params.homeInfoParams]` to change home page hero content.

## Development Workflow

### Typical Workflow

1. **Create a branch** for your changes:
   ```bash
   git checkout -b update/page-name
   ```

2. **Make changes** and test locally:
   ```bash
   hugo server -D
   ```

3. **Build and verify**:
   ```bash
   hugo --minify
   ```

4. **Commit your changes**:
   ```bash
   git add .
   git commit -m "docs: update page name with new content"
   ```

5. **Push and create pull request**:
   ```bash
   git push origin update/page-name
   ```

6. **Create PR** on GitHub and request review

### Branch Naming Conventions

- `update/` - Content updates
- `feature/` - New features or pages
- `fix/` - Bug fixes
- `docs/` - Documentation changes

## Deployment

### Automatic Deployment

The website automatically deploys to GitHub Pages when changes are pushed to the `main` branch.

**Deployment Process:**
1. Push changes to `main` branch
2. GitHub Actions runs the deploy workflow
3. Hugo builds the site
4. Built site is deployed to GitHub Pages
5. Site is live at https://philly-ai-tech-alliance.github.io/website/

**Workflow file**: `.github/workflows/deploy.yml`

### Manual Deployment

If needed, you can manually trigger deployment:

1. Go to the repository on GitHub
2. Click "Actions" tab
3. Select "Deploy Hugo Site to GitHub Pages" workflow
4. Click "Run workflow"

### GitHub Pages Settings

To verify or modify GitHub Pages settings:

1. Go to repository Settings
2. Navigate to Pages section
3. Source should be "GitHub Actions"

## Theme Customization

We use the PaperMod theme. To customize:

### Override Theme Files

Create files with the same path in the root `layouts/` directory to override theme defaults.

Example: Override home page layout by creating `layouts/index.html`

### Theme Documentation

- [PaperMod Documentation](https://github.com/adityatelange/hugo-PaperMod/wiki)
- [PaperMod Features](https://github.com/adityatelange/hugo-PaperMod/wiki/Features)
- [Hugo Documentation](https://gohugo.io/documentation/)

### Theme Updates

To update the PaperMod theme:

```bash
git submodule update --remote --merge
```

## Contributing

We welcome contributions to improve our website!

### Ways to Contribute

- **Fix typos or errors**: Submit a quick PR
- **Improve content**: Make pages clearer or more helpful
- **Add new pages**: Propose new content areas
- **Enhance design**: Suggest UI/UX improvements
- **Report issues**: Found a bug? Open an issue

### Contribution Guidelines

1. Read our [Contributing Guide](https://github.com/Philly-AI-Tech-Alliance/.github/blob/main/CONTRIBUTING.md)
2. Follow our [Code of Conduct](https://github.com/Philly-AI-Tech-Alliance/.github/blob/main/CODE_OF_CONDUCT.md)
3. Review [Brand Guidelines](docs/BRAND-GUIDELINES.md) for design changes
4. Test changes locally before submitting
5. Write clear commit messages
6. Submit pull requests for review

### Content Guidelines

- Write in clear, accessible language
- Follow the established tone (professional but approachable)
- Include examples where helpful
- Link to relevant resources
- Check spelling and grammar
- Ensure accessibility (proper headings, alt text, etc.)

## Testing

### Local Testing

Before submitting changes:

1. **Build without errors**:
   ```bash
   hugo --minify
   ```

2. **Test locally**:
   ```bash
   hugo server -D
   ```

3. **Check all pages** load correctly

4. **Test navigation** and links

5. **Verify responsive design** (resize browser)

### Link Checking

Check for broken links:

```bash
hugo --minify && cd public && python3 -m http.server 8000
# Then use a link checker tool
```

## Troubleshooting

### Common Issues

#### Hugo not found
```bash
# Install Hugo
brew install hugo

# Verify installation
hugo version
```

#### Theme not loading
```bash
# Initialize/update submodules
git submodule update --init --recursive
```

#### Build errors
- Check `hugo.toml` for syntax errors
- Verify Hugo version is 0.154+
- Check for invalid front matter in content files

#### Changes not appearing
- Clear Hugo cache: `hugo --gc`
- Hard refresh browser: `Cmd+Shift+R` (Mac) or `Ctrl+Shift+R` (Windows/Linux)
- Check if file is marked as draft

### Getting Help

- **GitHub Discussions**: [Ask questions](https://github.com/orgs/Philly-AI-Tech-Alliance/discussions)
- **Issues**: [Report bugs](https://github.com/Philly-AI-Tech-Alliance/website/issues)
- **Email**: website@philly-ai-tech.org

## Resources

### Hugo Resources
- [Hugo Documentation](https://gohugo.io/documentation/)
- [Hugo Quick Start](https://gohugo.io/getting-started/quick-start/)
- [Hugo Content Management](https://gohugo.io/content-management/)

### Theme Resources
- [PaperMod Wiki](https://github.com/adityatelange/hugo-PaperMod/wiki)
- [PaperMod Installation](https://github.com/adityatelange/hugo-PaperMod/wiki/Installation)

### Markdown Resources
- [Markdown Guide](https://www.markdownguide.org/)
- [Hugo Markdown](https://gohugo.io/content-management/formats/)

### Design Resources
- [Brand Guidelines](docs/BRAND-GUIDELINES.md)
- [Accessibility Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)

## Project Status

This is an MVP (Minimum Viable Product) website. Current focus:
- ✅ Core pages created
- ✅ Automatic deployment configured
- ✅ Basic branding guidelines established
- ⏳ Custom logo and graphics (planned)
- ⏳ Blog/news section (planned)
- ⏳ Project showcase enhancements (planned)
- ⏳ Event calendar integration (planned)

See our [Roadmap](https://github.com/Philly-AI-Tech-Alliance/.github/blob/main/ROADMAP.md) for more details.

## License

This website content is licensed under [MIT License](LICENSE).

The PaperMod theme is licensed under the MIT License.

## Questions?

Have questions about the website?

- **General questions**: [GitHub Discussions](https://github.com/orgs/Philly-AI-Tech-Alliance/discussions)
- **Bug reports**: [Open an issue](https://github.com/Philly-AI-Tech-Alliance/website/issues)
- **Email**: website@philly-ai-tech.org

## Acknowledgments

- Built with [Hugo](https://gohugo.io/)
- Theme by [PaperMod](https://github.com/adityatelange/hugo-PaperMod)
- Hosted on [GitHub Pages](https://pages.github.com/)
- Developed by the Philly AI Tech Alliance community

---

**Maintained by**: Philly AI Tech Alliance Community
**Last Updated**: March 2026
**Website**: https://philly-ai-tech-alliance.github.io/website/
