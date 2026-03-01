# Quick Guide: Testing GitHub Actions Workflows

This guide walks you through testing the automated workflows for your GitHub Pages site.

## Step 1: Push to GitHub

First, initialize git and push your code to GitHub:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: Jekyll site with GitHub Actions"

# Add remote (replace 'username' with your GitHub username)
git remote add origin https://github.com/username/username.github.io.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## Step 2: Create a Test Branch

Create a branch to test the workflows:

```bash
git checkout -b test/verify-workflows
```

## Step 3: Make a Test Change

Make a small change to test the workflows:

```bash
# Add a test line to README
echo "" >> README.md
echo "## Testing Workflows" >> README.md
echo "" >> README.md
echo "This section was added to test GitHub Actions workflows." >> README.md

# Commit the change
git add README.md
git commit -m "Test: Add testing section to README"

# Push the test branch
git push -u origin test/verify-workflows
```

## Step 4: Create Pull Request

1. Go to your repository on GitHub
2. Click the "Pull requests" tab
3. Click "New pull request"
4. Select:
   - Base: `main`
   - Compare: `test/verify-workflows`
5. Click "Create pull request"
6. Add title: "Test: Verify GitHub Actions workflows"
7. Click "Create pull request"

## Step 5: Watch Workflows Run

Once the PR is created, you'll see workflows start running:

1. On the PR page, scroll down to see "Checks" section
2. You should see 4 workflows running:
   - ⏳ Jekyll Build & Test
   - ⏳ Link Checker
   - ⏳ Markdown Linting
   - ⏳ Spell Check

3. Click "Details" next to any workflow to see its progress

4. Wait for all checks to complete (usually 1-3 minutes)

## Expected Results

### ✅ Success Scenario

All workflows should pass:

```
✓ Jekyll Build & Test — passed
✓ Link Checker — passed
✓ Markdown Linting — passed
✓ Spell Check — passed

All checks have passed
```

The "Merge pull request" button will be **enabled** (if branch protection is set up).

### ❌ Failure Scenarios

If you want to test failure cases, try these:

#### Test 1: Broken Link

```bash
# Create a file with a broken link
echo "[Broken Link](https://this-site-does-not-exist-12345.com)" >> test.md
git add test.md
git commit -m "Test: Add broken link"
git push
```

Result: Link Checker will fail ✗

#### Test 2: Spelling Error

```bash
# Add a misspelled word
echo "This is a misspeled word." >> test.md
git add test.md
git commit -m "Test: Add spelling error"
git push
```

Result: Spell Check will fail ✗

#### Test 3: Markdown Lint Error

```bash
# Create poorly formatted markdown
cat > bad-format.md << 'EOF'
# Heading

#Bad heading without space

- List item
-Bad list item without space
EOF

git add bad-format.md
git commit -m "Test: Add markdown lint errors"
git push
```

Result: Markdown Linting will fail ✗

#### Test 4: Jekyll Build Error

```bash
# Create invalid front matter
cat > _posts/2026-03-02-broken.md << 'EOF'
---
layout: post
title: "Test"
date: invalid-date
---
EOF

git add _posts/2026-03-02-broken.md
git commit -m "Test: Add invalid Jekyll file"
git push
```

Result: Jekyll Build will fail ✗

## Step 6: View Workflow Details

To see what each workflow does:

1. Click "Actions" tab in your repository
2. Select a workflow from the left sidebar
3. Click on a recent run
4. Expand steps to see detailed logs

### Example: Viewing Link Checker Results

1. Go to Actions → Link Checker
2. Click on the latest run
3. Expand "Check links" step
4. See which URLs were checked and results

### Example: Viewing Build Logs

1. Go to Actions → Jekyll Build & Test
2. Click on the latest run
3. Expand "Build Jekyll site" step
4. See full build output

## Step 7: Fix Any Failures

If workflows fail:

1. Read the error message in the workflow details
2. Fix the issue locally
3. Commit and push the fix
4. Workflows will automatically re-run

Example fix for broken link:

```bash
# Remove the file with broken link
git rm test.md
git commit -m "Fix: Remove broken link"
git push
```

## Step 8: Set Up Branch Protection

Once workflows are working, protect your `main` branch:

### Via GitHub Web Interface

1. Go to Settings → Branches
2. Click "Add branch protection rule"
3. Branch name pattern: `main`
4. Enable:
   - ✅ Require a pull request before merging
   - ✅ Require status checks to pass before merging
   - ✅ Require branches to be up to date
5. Select required status checks:
   - ✅ build
   - ✅ link-check
   - ✅ markdown-lint
   - ✅ spellcheck
6. Click "Create"

### Test Branch Protection

Try to push directly to main (should fail):

```bash
git checkout main
echo "test" >> README.md
git add README.md
git commit -m "Test: Direct push to main"
git push

# Should see error:
# ! [remote rejected] main -> main (protected branch hook declined)
```

This confirms branch protection is working!

## Step 9: Merge the PR

Once all checks pass:

1. Go back to your PR on GitHub
2. Click "Merge pull request"
3. Confirm merge
4. Delete the test branch

## Step 10: Verify Main Branch

After merging:

1. Workflows will run again on `main` branch
2. Go to Actions tab to verify
3. All workflows should pass ✓

## Common Issues & Solutions

### Issue: Workflows Don't Run

**Solution**: Check that `.github/workflows/` directory is in the repository root

```bash
ls -la .github/workflows/
```

### Issue: Jekyll Build Fails

**Solution**: Test build locally first

```bash
bundle exec jekyll build
```

### Issue: Link Checker Takes Too Long

**Solution**: Reduce scope or add timeouts in workflow

### Issue: Too Many Spelling Errors

**Solution**: Add words to custom dictionary in `spellcheck.yml`

## Cleanup Test Files

After testing, remove any test files:

```bash
git checkout main
git pull
git branch -d test/verify-workflows
```

## Monitoring Workflows

### Set Up Notifications

1. Go to your repository
2. Click "Watch" → "Custom"
3. Enable "Actions" to get notifications when workflows fail

### Weekly Link Check

The link checker runs weekly. To see results:

1. Go to Actions → Link Checker
2. Look for scheduled runs (marked with ⏰ icon)

## Next Steps

1. Customize workflow triggers if needed
2. Add more words to spell check dictionary
3. Adjust markdown linting rules
4. Set up additional workflows (e.g., security scanning)

## Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Workflow Syntax](https://docs.github.com/en/actions/reference/workflow-syntax-for-github-actions)
- [Branch Protection Rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/defining-the-mergeability-of-pull-requests/about-protected-branches)

---

**Quick Commands Reference**:

```bash
# Create test branch
git checkout -b test/my-feature

# Make changes and commit
git add .
git commit -m "Test: Description"

# Push and create PR
git push -u origin test/my-feature

# After PR is merged, clean up
git checkout main
git pull
git branch -d test/my-feature
```
