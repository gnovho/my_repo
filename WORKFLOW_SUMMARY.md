# GitHub Actions Workflow Summary

## Overview

This repository uses 4 automated workflows to ensure code quality and prevent issues before they reach production.

## Workflows at a Glance

| Workflow | File | Trigger | Purpose | Status Check |
|----------|------|---------|---------|--------------|
| **Jekyll Build & Test** | `jekyll-build.yml` | PR, Push | Validates site builds | `build` |
| **Link Checker** | `link-checker.yml` | PR, Push, Weekly | Finds broken links | `link-check` |
| **Markdown Linting** | `markdown-lint.yml` | PR (*.md), Push (*.md) | Enforces markdown style | `markdown-lint` |
| **Spell Check** | `spellcheck.yml` | PR (*.md), Push (*.md) | Catches typos | `spellcheck` |

## Workflow Details

### 1. Jekyll Build & Test

```yaml
name: Jekyll Build & Test
triggers: [pull_request, push]
runs-on: ubuntu-latest
```

**Steps**:
1. ✓ Checkout code
2. ✓ Set up Ruby 3.1
3. ✓ Install dependencies
4. ✓ Build Jekyll site
5. ✓ Validate build output
6. ✓ Check for Liquid errors
7. ✓ Upload build artifact

**What it catches**:
- Missing dependencies
- Liquid template errors
- Invalid front matter
- Build configuration issues

**Example failure**:
```
Error: Invalid date format in post front matter
File: _posts/2026-03-01-example.md
Expected: YYYY-MM-DD HH:MM:SS
Got: invalid-date
```

---

### 2. Link Checker

```yaml
name: Link Checker
triggers: [pull_request, push, schedule(weekly)]
runs-on: ubuntu-latest
tool: lychee
```

**Steps**:
1. ✓ Checkout code
2. ✓ Build Jekyll site
3. ✓ Check all markdown files
4. ✓ Check all HTML files
5. ✓ Report broken links
6. ✓ Create issue if failures found

**What it catches**:
- 404 Not Found errors
- DNS resolution failures
- Timeout errors
- Redirect chains
- Invalid URLs

**Example failure**:
```
✗ https://example-broken-site.com/page
  Status: 404 Not Found
  File: about.md:15
```

**Exclusions**:
- `localhost` and `127.0.0.1`
- Email addresses (mailto links)
- Social media placeholder links
- Example URLs

---

### 3. Markdown Linting

```yaml
name: Markdown Linting
triggers: [pull_request(*.md), push(*.md)]
runs-on: ubuntu-latest
tool: markdownlint
```

**Configuration**: `.markdownlint.json`

**Rules enforced**:
- ✓ ATX-style headings (`#` not `===`)
- ✓ Consistent list markers (dashes)
- ✓ Proper heading hierarchy
- ✓ No duplicate headings (siblings only)
- ✓ Consistent indentation (2 spaces)
- ✗ Line length (disabled)
- ✗ First line heading (disabled)

**What it catches**:
- Inconsistent heading styles
- Improper list formatting
- Mixed indentation
- Missing blank lines

**Example failure**:
```
about.md:23 MD004/ul-style
  Unordered list style should be dash
  Expected: -
  Actual: *
```

---

### 4. Spell Check

```yaml
name: Spell Check
triggers: [pull_request(*.md), push(*.md)]
runs-on: ubuntu-latest
tool: cspell
```

**Custom dictionary** (60+ words):
- Company names: Manabie, Momo
- Technical terms: kubernetes, mlops, debezium, etc.
- Personal: hoanhvong, anhvongho
- Acronyms: PACLING, VNU, HCMC, BSc
- Tools: airflow, prometheus, grafana, etc.

**What it catches**:
- Typos in documentation
- Misspelled technical terms
- Inconsistent terminology

**Example failure**:
```
blog.md:45
  Unknown word: "machien"
  Suggestions: machine, machined, machines
```

## CI/CD Pipeline Flow

```
┌─────────────────────────────────────────────────────────┐
│  Developer pushes code or creates Pull Request         │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
     ┌───────────────────────────────────────┐
     │   GitHub Actions Triggers             │
     └───────────────┬───────────────────────┘
                     │
         ┌───────────┴───────────┬───────────┬────────────┐
         ▼                       ▼           ▼            ▼
    ┌────────┐            ┌──────────┐  ┌────────┐  ┌──────────┐
    │ Build  │            │  Links   │  │  Lint  │  │  Spell   │
    │  Test  │            │  Check   │  │  Check │  │  Check   │
    └────┬───┘            └────┬─────┘  └───┬────┘  └────┬─────┘
         │                     │            │            │
         └─────────┬───────────┴────────────┴────────────┘
                   │
                   ▼
         ┌─────────────────────┐
         │  All Checks Pass?   │
         └──────┬──────────────┘
                │
        ┌───────┴────────┐
        ▼                ▼
    ┌─────┐          ┌─────┐
    │ YES │          │ NO  │
    └──┬──┘          └──┬──┘
       │                │
       ▼                ▼
  ✅ Merge           ❌ Fix & Retry
   Allowed           Required
```

## Pull Request Workflow

### Typical PR Lifecycle

**1. Create PR**
```
Pull Request: Add new blog post
Status: Checks starting...
```

**2. Workflows Run** (1-3 minutes)
```
⏳ Jekyll Build & Test — running
⏳ Link Checker — queued
⏳ Markdown Linting — running
⏳ Spell Check — running
```

**3. All Pass** ✅
```
✓ Jekyll Build & Test — passed
✓ Link Checker — passed
✓ Markdown Linting — passed
✓ Spell Check — passed

Merging is allowed ✓
```

**4. Or Some Fail** ❌
```
✓ Jekyll Build & Test — passed
✗ Link Checker — failed
✓ Markdown Linting — passed
✗ Spell Check — failed (2 errors)

Merging is blocked ✗
```

## Branch Protection Rules

When enabled, the following rules apply to `main` branch:

```
┌──────────────────────────────────────────────┐
│           main Branch Protection             │
├──────────────────────────────────────────────┤
│                                              │
│  ✅ Require pull request before merge       │
│  ✅ Require status checks:                  │
│     • build                                  │
│     • link-check                             │
│     • markdown-lint                          │
│     • spellcheck                             │
│  ✅ Require branches up to date             │
│  ✅ Require conversation resolution          │
│  ❌ Allow force pushes                       │
│  ❌ Allow deletions                          │
│                                              │
└──────────────────────────────────────────────┘
```

## Cost & Performance

All workflows run on GitHub-hosted runners:

| Metric | Value |
|--------|-------|
| **Cost** | FREE (public repos, 2000 min/month) |
| **Typical run time** | 1-3 minutes per workflow |
| **Concurrent workflows** | Up to 20 |
| **Storage** | Artifacts kept for 7 days |

## Maintenance

### Weekly Tasks
- ✓ Automated: Link checker runs Mondays at 9 AM UTC

### Monthly Tasks
- Review and update custom spell check dictionary
- Check for workflow updates
- Review failed workflow patterns

### As Needed
- Add new words to spell check dictionary
- Adjust markdown linting rules
- Update exclusions for link checker

## Monitoring

### View Workflow Status

**Option 1: Pull Request Page**
- See all checks at the bottom of PR
- Click "Details" for logs

**Option 2: Actions Tab**
- Repository → Actions
- Filter by workflow or status
- View detailed logs

**Option 3: Email Notifications**
- Configure in GitHub settings
- Get notified of failures

### Workflow Badges

Add to README.md:

```markdown
![Build Status](https://github.com/username/repo/workflows/Jekyll%20Build%20&%20Test/badge.svg)
![Links](https://github.com/username/repo/workflows/Link%20Checker/badge.svg)
```

## Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| Workflow doesn't run | Check `.github/workflows/` path |
| Build fails locally | Run `bundle exec jekyll build` |
| Link check false positive | Add exclusion to workflow |
| Spell check false positive | Add word to dictionary |
| Workflow times out | Increase timeout in workflow file |

## Files Reference

```
.github/workflows/
├── jekyll-build.yml       # Build validation
├── link-checker.yml       # Link checking
├── markdown-lint.yml      # Markdown linting
└── spellcheck.yml         # Spell checking

.markdownlint.json         # Linting configuration

GITHUB_ACTIONS_SETUP.md    # Detailed setup guide
TEST_WORKFLOW_GUIDE.md     # Testing instructions
WORKFLOW_SUMMARY.md        # This file
README.md                  # Project overview
```

## Quick Commands

```bash
# View workflows
ls -la .github/workflows/

# Test locally
bundle exec jekyll build

# Create test PR
git checkout -b test/workflows
# ... make changes ...
git push -u origin test/workflows

# View logs (requires gh CLI)
gh run list
gh run view <run-id>
```

## Resources

- 📚 [Full Setup Guide](GITHUB_ACTIONS_SETUP.md)
- 🧪 [Testing Guide](TEST_WORKFLOW_GUIDE.md)
- 📖 [GitHub Actions Docs](https://docs.github.com/en/actions)
- 🔗 [Workflow Examples](https://github.com/actions/starter-workflows)

---

**Last Updated**: 2026-03-01
**Workflows Version**: 1.0
**Status**: ✅ All Systems Operational
