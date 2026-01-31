# 🚀 How to Put This on GitHub

Follow these simple steps to get your tracker online!

## 📋 Prerequisites

- Git installed on your computer ([Download Git](https://git-scm.com/downloads))
- A GitHub account ([Sign up free](https://github.com/join))

---

## 🎯 Quick Setup (5 Minutes)

### Step 1: Create GitHub Repository

1. Go to [github.com](https://github.com)
2. Click the **+** icon (top right) → **New repository**
3. Repository name: `revenant-tracker` (or any name you like)
4. Description: `My AI/ML learning progress tracker`
5. Make it **Public** (required for free GitHub Pages)
6. **Don't** check "Initialize with README" (we have one already)
7. Click **Create repository**

### Step 2: Prepare Your Files

1. Create a new folder on your computer called `revenant-tracker`
2. Copy these files into it:
   - `revenant-complete.html` (rename to `index.html`)
   - `README.md`

Your folder should look like:
```
revenant-tracker/
├── index.html
└── README.md
```

### Step 3: Upload to GitHub

**Option A: Using Git Command Line**

Open terminal/command prompt in your `revenant-tracker` folder and run:

```bash
# Initialize git
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: PROJECT REVENANT tracker"

# Add your GitHub repo (replace YOUR_USERNAME with your actual username)
git remote add origin https://github.com/YOUR_USERNAME/revenant-tracker.git

# Push to GitHub
git branch -M main
git push -u origin main
```

**Option B: Using GitHub Desktop (Easier)**

1. Download [GitHub Desktop](https://desktop.github.com/)
2. Open GitHub Desktop
3. File → Add Local Repository → Choose your `revenant-tracker` folder
4. Click "Publish repository"
5. Uncheck "Keep this code private"
6. Click "Publish repository"

**Option C: Using GitHub Website (Easiest)**

1. Go to your new repository on GitHub
2. Click "uploading an existing file"
3. Drag and drop `index.html` and `README.md`
4. Click "Commit changes"

### Step 4: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top menu)
3. Click **Pages** (left sidebar)
4. Under "Build and deployment":
   - Source: **Deploy from a branch**
   - Branch: **main** → **/ (root)** → **Save**
5. Wait 2-3 minutes

### Step 5: Access Your Live Tracker! 🎉

Your tracker will be live at:
```
https://YOUR_USERNAME.github.io/revenant-tracker/
```

Replace `YOUR_USERNAME` with your actual GitHub username.

---

## 🔄 Updating Your Tracker

### If you make changes to the HTML file:

**Using Git Command Line:**
```bash
git add index.html
git commit -m "Updated progress"
git push
```

**Using GitHub Desktop:**
1. Open GitHub Desktop
2. It will show your changes
3. Add a commit message
4. Click "Commit to main"
5. Click "Push origin"

**Using GitHub Website:**
1. Go to your repository
2. Click on `index.html`
3. Click the pencil icon (Edit)
4. Make changes
5. Click "Commit changes"

Your live site will update automatically in 1-2 minutes!

---

## 📱 Share Your Progress

Once it's live, you can:
- ✅ Share the link with friends/mentors
- ✅ Add it to your LinkedIn profile
- ✅ Include it in your resume
- ✅ Tweet your progress
- ✅ Bookmark it for daily use

---

## 🆘 Troubleshooting

**Site not loading?**
- Wait 5 minutes after enabling Pages
- Make sure file is named `index.html` (not `revenant-complete.html`)
- Check repo is Public

**Changes not showing?**
- Hard refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
- Wait 2-3 minutes for GitHub Pages to rebuild

**Lost your progress?**
- Progress is saved in your browser's localStorage
- It's tied to the specific URL/domain
- If you access from a different URL, you'll need to start fresh
- Tip: Always use the same URL (either local file or GitHub Pages URL)

---

## 💡 Pro Tips

1. **Backup your progress**: Periodically open browser DevTools (F12) → Console → Type:
   ```javascript
   console.log(localStorage.getItem('revenant-progress'))
   ```
   Copy and save the output

2. **Custom domain**: You can use a custom domain for GitHub Pages (see GitHub docs)

3. **Add to home screen** (Mobile): Open in browser → Menu → "Add to Home Screen"

4. **Daily routine**: Bookmark your live URL and check items daily!

---

## 🎯 Next Steps

1. ✅ Get your tracker online
2. ✅ Share the link
3. ✅ Start Phase 1, Week 1
4. ✅ Build in public - Tweet your progress
5. ✅ **THE 12-MONTH CLOCK STARTS NOW**

---

**Need help?** Open an issue on GitHub or drop a comment!

Good luck on your journey! 🚀
