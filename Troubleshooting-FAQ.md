# Troubleshooting FAQ

**Quick answers to the most common issues when developing randomwalk**

---

## Table of Contents

- [Nix Environment Issues](#nix-environment-issues)
- [Cachix and Binary Cache Issues](#cachix-and-binary-cache-issues)
- [GitHub Actions and CI/CD Issues](#github-actions-and-cicd-issues)
- [R Package Development Issues](#r-package-development-issues)
- [Shinylive Dashboard Issues](#shinylive-dashboard-issues)
- [Git and GitHub Issues](#git-and-github-issues)

---

## Nix Environment Issues

###  Q: "command not found" for tools that worked earlier (gh, git, curl)

**Symptom:**
```bash
gh run list
zsh: command not found: gh
# But it worked 2 hours ago!
```

**Cause:** Nix garbage collection removed store paths during your active session. Your shell's `$PATH` is stale.

**Quick Fix:**
```bash
# Exit and re-enter nix shell
exit
nix-shell default.nix

# Verify tools available
which gh git R
```

**Prevention:** Restart shell every 2-3 hours, or use direnv (see [Troubleshooting Nix Environment](Troubleshooting-Nix-Environment)).

**Learn more:** [Troubleshooting Nix Environment](Troubleshooting-Nix-Environment)

---

###  Q: Error: `/nix/store/XXX-tool/bin/tool: No such file or directory`

**Symptom:**
```bash
/nix/store/rd1mj7c2lrhxy0dbyzgpll7qi4p3wjw9-gh-2.82.1/bin/gh: No such file or directory
```

**Cause:** Same as above - GC removed the path, but `$PATH` still references it.

**Quick Fix:**
```bash
# Temporary: Find what's available
find /nix/store -name "gh" -type f 2>/dev/null | head -1

# Permanent: Restart shell
exit
nix-shell default.nix
```

**Prevention:** Use tmux + direnv for long sessions (see [Troubleshooting Nix Environment](Troubleshooting-Nix-Environment#best-practices-for-long-sessions)).

---

###  Q: R packages that loaded before won't load anymore

**Symptom:**
```r
library(ggplot2)
Error: package 'ggplot2' was installed by an R version with different internals
```

**Cause:** Nix environment degradation - R or package store paths changed.

**Quick Fix:**
```bash
# Restart nix shell
exit
nix-shell default.nix

# Verify R version
R --version
```

**Prevention:** Don't run `nix-collect-garbage -d` during active sessions.

---

###  Q: Should I use `nix-collect-garbage` or `nix-collect-garbage -d`?

**Use `nix-collect-garbage` (WITHOUT -d):**
- Removes unreferenced store paths
- Preserves profiles (development environments)
- Safe during active sessions (mostly)

**Use `nix-collect-garbage -d` (WITH -d):**
- Removes ALL old generations
- More aggressive cleanup
- **Only use when NOT in a nix shell**

**Recommendation:**
```bash
# Safe approach
exit  # Exit all nix shells first
nix-collect-garbage -d
cd /Users/johngavin/docs_gh/claude_rix/random_walk
nix-shell default.nix
```

---

## Cachix and Binary Cache Issues

###  Q: How do I know if packages are coming from cache vs being built?

**Check build logs:**
```bash
# Building from source (slow):
building '/nix/store/xxx-r-randomwalk.drv'...
running phase: buildPhase
compiling C files...

# Pulling from cache (fast):
copying path '/nix/store/xxx-r-randomwalk' from 'https://johngavin.cachix.org'...
```

**Quick test:**
```bash
# Time a build
time nix-build package.nix

# First run: 2-3 minutes (builds from source)
# Second run: 5-10 seconds (pulls from cache)
```

**Learn more:** [GitHub Actions and Cachix Optimization](GitHub-Actions-and-Cachix-Optimization#how-it-works)

---

###  Q: Why is ggplot2 in my johngavin cache if it's already on rstats-on-nix?

**This is expected!** When you push randomwalk to cachix:
```bash
cachix push johngavin ./result
```

**What happens:**
1. Cachix pushes **entire closure** (randomwalk + all dependencies)
2. This includes ggplot2, dplyr, crew, etc.
3. You **cannot prevent this** - it's how Nix binary caches work

**Why it's not a problem:**
- Users pulling randomwalk will still get ggplot2 from `rstats-on-nix` (faster)
- Your cache's ggplot2 is just storage overhead
- Automatic GC will clean it up when cache reaches 85%

**Recommendation:** Just pin your packages and trust GC.

**Learn more:** [inst/docs/CACHIX_WORKFLOW.md#why-dependencies-get-pushed](../../inst/docs/CACHIX_WORKFLOW.md#why-dependencies-get-pushed-and-why-thats-ok)

---

###  Q: Cachix authentication failed - how do I fix it?

**Symptom:**
```bash
cachix push johngavin ./result
Error: Failed to push to cachix
Authentication failed
```

**Fix:**
```bash
# 1. Get new token from https://app.cachix.org/personal-auth-tokens
# 2. Set it locally
cachix authtoken <your-token-here>

# 3. Verify it works
cachix cache johngavin --list | head -5
```

**For GitHub Actions:**
```bash
# Add secret to repository
gh secret set CACHIX_AUTH_TOKEN

# Verify workflows use it
grep -A2 "cachix-action" .github/workflows/*.yaml
# Should see: authToken: '${{ secrets.CACHIX_AUTH_TOKEN }}'
```

---

###  Q: How do I check my cachix storage usage?

**Via CLI:**
```bash
# List cache info
cachix cache johngavin --info

# List all packages
cachix cache johngavin --list | wc -l
```

**Via Web:**
- Visit: https://app.cachix.org/cache/johngavin
- Check: Storage usage bar (e.g., "2.1 GB / 5 GB")
- GC triggers at 85% (4.25 GB for 5GB tier)

**View GC queue:**
- Visit: https://app.cachix.org/garbage-collection
- See which paths will be deleted next

---

## GitHub Actions and CI/CD Issues

###  Q: Workflows are slow despite having cachix setup - why?

**Check if Magic Nix Cache is enabled:**
```bash
# View workflow file
cat .github/workflows/nix-builder.yaml | grep -A1 "magic-nix-cache"

# Should see:
# - name: Enable Magic Nix Cache
#   uses: DeterminateSystems/magic-nix-cache-action@main
```

**If missing, add it** (see PR #75):
```yaml
- uses: DeterminateSystems/nix-installer-action@main
- uses: DeterminateSystems/magic-nix-cache-action@main  # ← Add this
```

**Expected speedup:** 50-70% faster with Magic Nix Cache

**Learn more:** [GitHub Actions and Cachix Optimization](GitHub-Actions-and-Cachix-Optimization#magic-nix-cache)

---

###  Q: GitHub Actions cache is full - what should I do?

**Check cache usage:**
```bash
gh api repos/JohnGavin/randomwalk/actions/cache/usage \
  --jq '.active_caches_size_in_bytes / 1024 / 1024 / 1024'
# Output: 9.8 (GB out of 10GB limit)
```

**Fix:** GitHub automatically evicts old entries (7-day TTL). If persistent:
1. Magic Nix Cache provides unlimited storage (PR #75)
2. Delete old workflow runs (removes their caches):
   ```bash
   gh run list --limit 50 --json databaseId --jq '.[].databaseId' | \
     tail -20 | xargs -I {} gh run delete {}
   ```

---

###  Q: Workflow fails with "Error: Store path not found in cache"

**Symptom:**
```
cachix pin johngavin randomwalk-v2.0.0 /nix/store/xxx
Error: Store path not found in cache
```

**Cause:** Trying to pin before pushing to cachix.

**Fix - Correct order:**
```bash
# 1. Build
nix-build package.nix

# 2. Push FIRST
cachix push johngavin ./result

# 3. Pin SECOND
cachix pin johngavin "randomwalk-v2.0.0" ./result --keep-forever
```

---

###  Q: How do I check which workflows are passing/failing?

**List recent runs:**
```bash
# All workflows
gh run list --limit 10

# Specific workflow
gh run list --workflow=pkgdown --limit 5

# Check specific PR
gh pr checks 75
```

**View logs:**
```bash
# Get run ID
gh run list --limit 1 --json databaseId --jq '.[].databaseId'

# View logs
gh run view <run-id> --log

# View specific job
gh run view <run-id> --log --job=<job-id>
```

---

## R Package Development Issues

###  Q: `devtools::check()` fails but I can load the package - why?

**Common causes:**

**1. Missing documentation:**
```r
# Fix
devtools::document()
devtools::check()
```

**2. Missing dependencies in DESCRIPTION:**
```r
# Check what's imported
tools::package_dependencies("randomwalk", which = "Imports")

# Add missing packages to DESCRIPTION
usethis::use_package("ggplot2")
```

**3. Examples fail:**
```r
# Check examples
devtools::run_examples()

# Fix failing examples in R/*.R files
```

---

###  Q: How do I update Nix files after changing DESCRIPTION?

**Whenever you change dependencies:**
```bash
# Regenerate Nix files
cd /Users/johngavin/docs_gh/claude_rix/random_walk
nix-shell default.nix --run "Rscript R/setup/generate_nix_files.R"

# Verify changes
git diff default-ci.nix package.nix
```

**What this regenerates:**
- `default-ci.nix` - CI environment (all deps)
- `package.nix` - Package derivation

**Then:**
```bash
# Test new environment
nix-shell default-ci.nix --run "R --version"

# Commit changes
git add default-ci.nix package.nix DESCRIPTION
git commit -m "Update dependencies: added <package>"
```

---

###  Q: `pkgdown::build_site()` fails with "cannot open connection"

**Symptom:**
```r
pkgdown::build_site()
Error: cannot open connection to 'inst/docs/dashboard_async/index.html'
```

**Common causes:**

**1. Shinylive extension not cleaned:**
```bash
# Remove extension
rm -rf _extensions/quarto-ext/shinylive

# Rebuild
nix-shell default-ci.nix --run "Rscript -e 'pkgdown::clean_site(); pkgdown::build_site()'"
```

**2. Stale service workers:**
- Clear browser cache
- Delete `docs/` directory
- Rebuild from scratch

**Learn more:** [Deploying Shinylive Dashboards](Deploying-Shinylive-Dashboards#persistent-service-workers)

---

###  Q: Tests pass locally but fail in GitHub Actions - why?

**Check environment differences:**

**1. Nix versions match?**
```bash
# Local
nix-shell default-ci.nix --run "R --version"

# CI (check workflow logs)
gh run view <run-id> --log | grep "R version"
```

**2. Dependencies up to date?**
```bash
# Regenerate Nix files
Rscript R/setup/generate_nix_files.R

# Push to cachix BEFORE git push
./push_to_cachix.sh

# Then push to GitHub
git add default-ci.nix package.nix
git commit -m "Update Nix environment"
git push
```

**3. Environment variables?**
```r
# Check what CI has
Sys.getenv("GITHUB_PAT")  # Local
# vs workflow env section
```

---

## Shinylive Dashboard Issues

###  Q: Dashboard works locally but not on GitHub Pages

**Check deployment:**
```bash
# 1. Verify files deployed
gh api repos/JohnGavin/randomwalk/pages/builds/latest --jq '.status'
# Should be: "built"

# 2. Check actual site
curl -I https://johngavin.github.io/randomwalk/articles/dashboard_async/
# Should be: HTTP/2 200
```

**Common issues:**
1. Workflow didn't deploy → Check: `gh run list --workflow=pkgdown`
2. Service worker cached old version → Clear browser cache
3. CORS issues → Check browser console for errors

**Learn more:** [Deploying Shinylive Dashboards](Deploying-Shinylive-Dashboards)

---

###  Q: Dashboard shows "Loading..." forever

**Check browser console for errors:**
```
F12 → Console tab

Common errors:
- Failed to fetch library.data → Check GitHub release has file
- CORS error → Files must be same-origin
- ServiceWorker error → Clear application cache
```

**Fix:**
```bash
# 1. Verify library.data exists in release
gh release view --json assets --jq '.assets[].name'
# Should include: library.data, library.js.metadata

# 2. Rebuild and redeploy
nix-shell default-ci.nix --run "Rscript -e 'pkgdown::clean_site(); pkgdown::build_site()'"

# 3. Clear browser cache completely
# F12 → Application → Clear storage → Clear site data
```

---

## Git and GitHub Issues

###  Q: `git push` fails with "failed to push some refs"

**Symptom:**
```bash
git push
error: failed to push some refs to 'https://github.com/JohnGavin/randomwalk.git'
hint: Updates were rejected because the remote contains work that you do not have locally
```

**Fix:**
```bash
# Pull first
git pull --rebase origin main

# Resolve conflicts if any
git status
# Fix conflicts in listed files

# Complete rebase
git rebase --continue

# Push
git push
```

---

###  Q: How do I undo the last commit (not pushed yet)?

**Undo commit, keep changes:**
```bash
git reset --soft HEAD~1
# Changes still staged, commit undone
```

**Undo commit and changes:**
```bash
git reset --hard HEAD~1
# WARNING: Changes lost!
```

**Amend last commit:**
```bash
# Change commit message
git commit --amend -m "New message"

# Add forgotten files
git add forgotten_file.R
git commit --amend --no-edit
```

---

###  Q: How do I create a PR from the command line?

**Using gh package (R):**
```r
# Create branch
usethis::pr_init("fix-issue-123-description")

# Make changes, commit
gert::git_add(".")
gert::git_commit("Fix #123: Description")

# Push and create PR
usethis::pr_push()
```

**Using gh CLI (bash):**
```bash
# Create branch
git checkout -b fix-issue-123

# Make changes, commit
git add .
git commit -m "Fix #123"

# Push and create PR
git push -u origin fix-issue-123
gh pr create --title "Fix #123" --body "Description"
```

---

## Quick Reference

### Most Common Commands

**Environment:**
```bash
# Enter nix shell
nix-shell default.nix

# Check environment health
which gh git R

# Restart if broken
exit && nix-shell default.nix
```

**Development:**
```r
# Update after code changes
devtools::load_all()

# Run checks
devtools::document()
devtools::test()
devtools::check()
```

**Cachix:**
```bash
# Build and push
nix-build package.nix
cachix push johngavin ./result

# Check cache
cachix cache johngavin --list | head -10
```

**Git:**
```r
# Create PR (R way)
usethis::pr_init("fix-issue-123")
gert::git_add(".")
gert::git_commit("Fix #123")
usethis::pr_push()
usethis::pr_merge_main()
```

---

## Related Documentation

### Wiki Pages
- **[Troubleshooting Nix Environment](Troubleshooting-Nix-Environment)** - Environment degradation deep dive
- **[GitHub Actions and Cachix Optimization](GitHub-Actions-and-Cachix-Optimization)** - Caching performance guide
- **[Deploying Shinylive Dashboards](Deploying-Shinylive-Dashboards)** - Dashboard deployment guide
- **[Working with Claude Across Sessions](Working-with-Claude-Across-Sessions)** - Context preservation
- **[Using Gemini CLI for Large Codebases](Using-Gemini-CLI-for-Large-Codebases)** - Codebase analysis

### Repository Documentation
- **[inst/docs/DEPLOYMENT_GUIDE.md](../../inst/docs/DEPLOYMENT_GUIDE.md)** - Complete deployment workflow
- **[inst/docs/CACHIX_WORKFLOW.md](../../inst/docs/CACHIX_WORKFLOW.md)** - Cachix best practices
- **[inst/docs/DEVELOPMENT_WORKFLOW.md](../../inst/docs/DEVELOPMENT_WORKFLOW.md)** - Development guide

### External Resources
- **[rix package](https://docs.ropensci.org/rix/)** - Nix + R integration
- **[Magic Nix Cache](https://github.com/DeterminateSystems/magic-nix-cache-action)** - Performance optimization
- **[Cachix](https://cachix.org/)** - Binary cache hosting

---

## Still Having Issues?

1. **Check existing issues**: https://github.com/JohnGavin/randomwalk/issues
2. **Create new issue**: `gh issue create --title "Problem description"`
3. **Ask in discussions**: https://github.com/JohnGavin/randomwalk/discussions

**When reporting issues, include:**
- What you tried to do
- What went wrong (error message)
- Steps to reproduce
- Environment info (`nix-shell --run "R --version"`)

---

**Last updated**: December 2024
**Related to**: PR #75 (caching optimization), Magic Nix Cache implementation
