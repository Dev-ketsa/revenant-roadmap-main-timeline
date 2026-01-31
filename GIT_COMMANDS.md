# 🚀 Quick Git Commands Reference

## First Time Setup (Do Once)

```bash
# Navigate to your folder
cd path/to/revenant-tracker

# Initialize git repository
git init

# Add all files
git add .

# Make first commit
git commit -m "Initial commit: PROJECT REVENANT tracker"

# Connect to GitHub (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/revenant-tracker.git

# Push to GitHub
git branch -M main
git push -u origin main
```

---

## Daily Updates (When you make changes)

```bash
# See what changed
git status

# Add all changed files
git add .

# OR add specific file
git add index.html

# Commit with message
git commit -m "Updated my progress - completed Week 1"

# Push to GitHub
git push
```

---

## One-Line Quick Update

```bash
git add . && git commit -m "Progress update" && git push
```

---

## Useful Commands

```bash
# Check current status
git status

# See commit history
git log

# See what you changed
git diff

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Discard all local changes (be careful!)
git reset --hard HEAD
```

---

## GitHub Pages Commands

After pushing to GitHub, enable Pages:
1. Go to repository Settings
2. Click Pages
3. Source: main branch / (root)
4. Save

Your site: `https://YOUR_USERNAME.github.io/revenant-tracker/`

---

## Need Help?

- **Git not installed?** Download: https://git-scm.com/downloads
- **GitHub Desktop (easier)?** Download: https://desktop.github.com/
- **First time with Git?** Read: GITHUB_SETUP.md

---

**Remember**: 
- Commit often (daily is good!)
- Use clear commit messages
- Push to backup your work
- Your live site updates automatically after push!
