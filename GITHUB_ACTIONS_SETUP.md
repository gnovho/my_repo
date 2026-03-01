# GitHub Actions Automation Setup

This repository includes automated workflows that run on every pull request to ensure code quality and prevent broken links or formatting issues.

## Automated Tasks

### 1. Link Checker ([.github/workflows/link-checker.yml](.github/workflows/link-checker.yml))

**Purpose**: Validates all links in markdown files and HTML pages to ensure they're not broken.

**Tool**: [Lychee](https://github.com/lycheeverse/lychee) - Fast, async link checker

**Triggers**:
- Pull requests to `main` branch
- Pushes to `main` branch
- Weekly schedule (Mondays at 9 AM UTC)

**What it checks**:
- All markdown files (`*.md`)
- All HTML files in built site (`_site/**/*.html`)
- Excludes localhost, example URLs, and social media placeholder links

**Actions on failure**:
- Workflow fails with red X (✗)
- Creates GitHub issue with broken link details

### 2. Markdown Linting ([.github/workflows/markdown-lint.yml](.github/workflows/markdown-lint.yml))

**Purpose**: Ensures consistent markdown formatting across all documentation.

**Tool**: [markdownlint](https://github.com/DavidAnson/markdownlint) - Markdown style checker

**Triggers**:
- Pull requests that modify `*.md` files
- Pushes that modify `*.md` files

**What it checks**:
- Heading styles and hierarchy
- List formatting
- Code block syntax
- Line length (disabled in this config)
- Consistent spacing

**Configuration**: [.markdownlint.json](.markdownlint.json)

### 3. Jekyll Build & Test ([.github/workflows/jekyll-build.yml](.github/workflows/jekyll-build.yml))

**Purpose**: Validates that the Jekyll site builds successfully without errors.

**Triggers**:
- All pull requests to `main`
- All pushes to `main`

**What it checks**:
- Jekyll dependencies install correctly
- Site builds without errors
- Required files are generated (`index.html`)
- No Liquid template exceptions
- Uploads build artifact for review

### 4. Spell Check ([.github/workflows/spellcheck.yml](.github/workflows/spellcheck.yml))

**Purpose**: Catches typos and spelling errors in markdown content.

**Tool**: [cspell](https://cspell.org/) - Code spell checker

**Triggers**:
- Pull requests that modify `*.md` files
- Pushes that modify `*.md` files

**Custom dictionary includes**:
- Company names (Manabie, Momo)
- Technical terms (mlops, kubernetes, debezium, etc.)
- Personal information (hoanhvong, anhvongho)
- Acronyms (PACLING, VNU, HCMC, BSc)

## How to Test Workflows

### Method 1: Create a Pull Request

1. Create a new branch:
```bash
git checkout -b test-workflows
```

2. Make a small change (e.g., add a line to README):
```bash
echo "Test change" >> README.md
git add README.md
git commit -m "Test: Verify GitHub Actions workflows"
```

3. Push the branch:
```bash
git push -u origin test-workflows
```

4. Create a pull request on GitHub

5. Navigate to the "Actions" tab to see workflows running

6. Check for green ✓ (success) or red ✗ (failure)

### Method 2: View Workflow Runs

1. Go to your repository on GitHub
2. Click the "Actions" tab
3. Select a workflow from the left sidebar
4. View past runs and their results

## Setting Up Branch Protection Rules

To require workflows to pass before merging pull requests:

### Step 1: Navigate to Settings

1. Go to your repository on GitHub
2. Click "Settings" tab
3. Click "Branches" in the left sidebar

### Step 2: Add Branch Protection Rule

1. Click "Add branch protection rule"
2. Enter branch name pattern: `main`

### Step 3: Configure Protection Settings

Enable these settings:

**Require a pull request before merging**
- ✅ Check this box
- Require approvals: 0 (or 1 if you have collaborators)

**Require status checks to pass before merging**
- ✅ Check this box
- ✅ Require branches to be up to date before merging
- Search and select these status checks:
  - ✅ `build` (from Jekyll Build & Test)
  - ✅ `link-check` (from Link Checker)
  - ✅ `markdown-lint` (from Markdown Linting)
  - ✅ `spellcheck` (from Spell Check)

**Additional recommended settings**:
- ✅ Require conversation resolution before merging
- ✅ Do not allow bypassing the above settings

### Step 4: Save Changes

Click "Create" or "Save changes"

## Workflow Behavior

### On Pull Requests

When you create a PR, all applicable workflows will run:

```
Pull Request #1: Add new blog post
├─ ✓ Jekyll Build & Test (passed)
├─ ✓ Markdown Linting (passed)
├─ ✓ Spell Check (passed)
└─ ✓ Link Checker (passed)

Status: All checks have passed
[Merge pull request] button is enabled
```

### On Failure

If any workflow fails:

```
Pull Request #2: Update about page
├─ ✓ Jekyll Build & Test (passed)
├─ ✗ Markdown Linting (failed)
├─ ✓ Spell Check (passed)
└─ ✗ Link Checker (failed - broken link detected)

Status: Some checks were not successful
[Merge pull request] button is disabled
```

You must fix the issues and push new commits to re-run workflows.

## Local Testing

### Test Jekyll Build Locally

```bash
eval "$(rbenv init - bash)"
bundle exec jekyll build
```

### Test Markdown Linting Locally

```bash
# Install markdownlint-cli
npm install -g markdownlint-cli

# Run linter
markdownlint '**/*.md' --config .markdownlint.json
```

### Test Spell Check Locally

```bash
# Install cspell
npm install -g cspell

# Run spellcheck (workflow creates config automatically)
cspell "**/*.md"
```

### Test Link Checker Locally

```bash
# Install lychee
cargo install lychee
# Or use Docker:
# docker pull lycheeverse/lychee

# Check links
lychee --exclude-mail --exclude localhost './**/*.md'
```

## Troubleshooting

### Workflow Doesn't Run

1. Check that `.github/workflows/` directory exists
2. Verify YAML syntax is correct
3. Ensure triggers match your branch/file changes

### Workflow Fails on Dependencies

1. Check Ruby version matches (3.1)
2. Verify Gemfile.lock is committed
3. Review dependency versions

### False Positives in Spell Check

Add words to the custom dictionary in [.github/workflows/spellcheck.yml](.github/workflows/spellcheck.yml):

```json
"words": [
  "newword",
  "technical-term"
]
```

### Link Checker False Positives

Add exclusions to [.github/workflows/link-checker.yml](.github/workflows/link-checker.yml):

```yaml
--exclude 'example.com'
```

## Workflow Files Summary

| File | Purpose | Runs On | Status Check Name |
|------|---------|---------|-------------------|
| `jekyll-build.yml` | Validates site builds | PR, Push | `build` |
| `link-checker.yml` | Checks for broken links | PR, Push, Weekly | `link-check` |
| `markdown-lint.yml` | Validates markdown format | PR (*.md), Push (*.md) | `markdown-lint` |
| `spellcheck.yml` | Checks spelling | PR (*.md), Push (*.md) | `spellcheck` |

## Benefits of Automation

1. **Catch Errors Early**: Find broken links before they go live
2. **Consistent Quality**: Enforce markdown formatting standards
3. **Prevent Typos**: Automated spell checking
4. **Build Validation**: Ensure site always builds successfully
5. **Save Time**: Automated checks instead of manual review
6. **Documentation**: Self-documenting through workflow files

## Next Steps

1. Push these workflows to GitHub
2. Create a test pull request
3. Verify all workflows run successfully
4. Set up branch protection rules
5. Document any custom words for spell check
6. Adjust linting rules if needed

## Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Lychee Link Checker](https://github.com/lycheeverse/lychee)
- [markdownlint Rules](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md)
- [cspell Documentation](https://cspell.org/)
- [Jekyll CI/CD Guide](https://jekyllrb.com/docs/continuous-integration/)
