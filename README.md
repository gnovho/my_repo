# Anh Vong Ho - Personal Website

A professional portfolio and technical blog built with Jekyll and hosted on GitHub Pages.

[![Jekyll Build](https://img.shields.io/badge/jekyll-build-passing-brightgreen)](.github/workflows/jekyll-build.yml)
[![Link Check](https://img.shields.io/badge/links-checked-blue)](.github/workflows/link-checker.yml)

## About

This is my personal website showcasing my work as a Data Scientist with 6.5+ years of experience in building production ML systems at scale. The site includes:

- Professional portfolio
- Technical blog posts
- Project case studies
- Contact information

## Tech Stack

- **Static Site Generator**: Jekyll 3.10
- **Theme**: Minima 2.5
- **Hosting**: GitHub Pages
- **CI/CD**: GitHub Actions
- **Language**: Markdown, Liquid, Ruby

## Getting Started

### Prerequisites

- Ruby 3.1 or higher
- Bundler
- rbenv (recommended for Ruby version management)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/username/username.github.io.git
cd username.github.io
```

2. Set Ruby version (if using rbenv):
```bash
rbenv install 3.1.4
rbenv local 3.1.4
```

3. Install dependencies:
```bash
gem install bundler
bundle install
```

### Running Locally

Start the development server:

```bash
eval "$(rbenv init - bash)"
bundle exec jekyll serve
```

Then open your browser and visit: `http://127.0.0.1:4000`

The site will automatically rebuild when you make changes to files.

### Building for Production

```bash
JEKYLL_ENV=production bundle exec jekyll build
```

The built site will be in the `_site` directory.

## Project Structure

```
coursera_web/
├── _config.yml              # Site configuration
├── _posts/                  # Blog posts
│   ├── 2026-03-01-welcome-to-jekyll.md
│   ├── 2026-02-15-building-ml-platform-cost-optimization.md
│   ├── 2026-01-20-data-pipeline-optimization-kafka-spark.md
│   ├── 2025-12-10-ekyc-fraud-detection-at-scale.md
│   └── 2025-11-05-constraint-programming-scheduling.md
├── _site/                   # Generated site (not in git)
├── .github/
│   └── workflows/          # GitHub Actions workflows
│       ├── jekyll-build.yml
│       ├── link-checker.yml
│       ├── markdown-lint.yml
│       └── spellcheck.yml
├── index.md                # Homepage
├── about.md                # About page
├── projects.md             # Projects showcase
├── contact.md              # Contact information
├── blog.md                 # Blog listing
├── resources.md            # Technical skills
├── Gemfile                 # Ruby dependencies
└── README.md               # This file
```

## Content Management

### Creating a New Blog Post

1. Create a new file in `_posts/` directory:
```bash
touch _posts/YYYY-MM-DD-your-post-title.md
```

2. Add front matter and content:
```markdown
---
layout: post
title: "Your Post Title"
date: YYYY-MM-DD HH:MM:SS -0000
categories: category1 category2
---

Your content here...
```

3. Preview locally, then commit and push

### Adding a New Page

1. Create a new markdown file in the root directory
2. Add front matter:
```markdown
---
layout: page
title: Page Title
permalink: /page-url/
---
```

## GitHub Actions Workflows

This repository uses automated workflows to ensure quality:

- **Jekyll Build**: Validates site builds successfully
- **Link Checker**: Checks for broken links (runs on PR, push, and weekly)
- **Markdown Linting**: Ensures consistent markdown formatting
- **Spell Check**: Catches typos in content

See [GITHUB_ACTIONS_SETUP.md](GITHUB_ACTIONS_SETUP.md) for detailed setup instructions.

## Branch Protection

The `main` branch is protected and requires:
- All status checks to pass
- Pull request reviews (if collaborators exist)
- Up-to-date branches before merging

## Deployment

### GitHub Pages Setup

1. Push code to GitHub repository named `username.github.io`
2. Go to repository Settings → Pages
3. Set source to `main` branch
4. Wait a few minutes for deployment

Your site will be available at: `https://username.github.io`

### Custom Domain (Optional)

1. Add a `CNAME` file with your domain
2. Configure DNS settings with your domain provider
3. Enable HTTPS in GitHub Pages settings

## Contributing

If you find any issues or have suggestions:

1. Create an issue describing the problem
2. Fork the repository
3. Create a feature branch
4. Make your changes
5. Submit a pull request

All pull requests will run through automated checks before merging.

## License

This project is open source and available under the MIT License.

## Contact

- **Email**: hoanhvong.cv@gmail.com
- **LinkedIn**: [linkedin.com/in/anh-vong-ho-434684177](https://linkedin.com/in/anh-vong-ho-434684177)
- **GitHub**: [@anhvongho](https://github.com/anhvongho)

## Acknowledgments

- Built with [Jekyll](https://jekyllrb.com/)
- Themed with [Minima](https://github.com/jekyll/minima)
- Hosted on [GitHub Pages](https://pages.github.com/)
- CI/CD with [GitHub Actions](https://github.com/features/actions)
