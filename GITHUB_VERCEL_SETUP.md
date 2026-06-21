# Complete GitHub & Vercel Setup Guide

## 🐙 GitHub Setup (Beginner-Friendly)

### What is GitHub?
GitHub is a platform where you store your code online. It allows you to:
- Backup your project
- Share code with others
- Track changes over time
- Deploy automatically to Vercel

### Step 1: Create GitHub Account

1. Go to [github.com](https://github.com)
2. Click "Sign up"
3. Enter your email
4. Create a password (save it!)
5. Choose a username (can't change later easily)
6. Click "Create account"
7. Verify your email
8. Complete account setup

### Step 2: Create Your First Repository

A repository is like a folder for your project.

1. After signing in, click **"+"** in top-right corner
2. Select **"New repository"**
3. Fill in the form:
   - **Repository name**: `careerlens-ai`
   - **Description**: `AI-powered career guidance platform`
   - **Visibility**: Select "Public" (everyone can see it)
   - Check "Add a README file"
4. Click **"Create repository"**
5. You should now see your empty repository

### Step 3: Upload Your Project Files

#### Option A: Using GitHub Desktop (Easiest for Beginners)

1. Download [GitHub Desktop](https://desktop.github.com)
2. Install and sign in with your GitHub account
3. Click "Add" → "Add Existing Repository"
4. Select your `careerlens-ai` folder
5. Click "Publish repository"
6. In the app:
   - Write a summary: "Initial commit: CareerLens AI website"
   - Click "Commit to main"
   - Click "Push origin"

#### Option B: Using Terminal (Command Line)

**Windows (Command Prompt):**
```bash
cd C:\path\to\careerlens-ai
git init
git add .
git commit -m "Initial commit: CareerLens AI website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/careerlens-ai.git
git push -u origin main
```

**Mac/Linux (Terminal):**
```bash
cd ~/path/to/careerlens-ai
git init
git add .
git commit -m "Initial commit: CareerLens AI website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/careerlens-ai.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username!

### Step 4: Verify on GitHub

1. Go to [github.com](https://github.com)
2. Sign in
3. Click your profile → "Your repositories"
4. Click `careerlens-ai`
5. You should see all your project files!

---

## ✅ Making Future Changes

### After you make changes locally:

```bash
git add .
git commit -m "Description of your changes"
git push origin main
```

This uploads your changes to GitHub automatically!

---

## 🚀 Vercel Deployment

### What is Vercel?
Vercel is a hosting platform. When you push code to GitHub, Vercel automatically:
- Builds your website
- Deploys it online
- Gives you a live URL
- Updates it on every push

### Step 1: Create Vercel Account

1. Go to [vercel.com](https://vercel.com)
2. Click "Sign Up"
3. Select "Continue with GitHub"
4. GitHub will ask permission - click "Authorize vercel"
5. Complete account setup

### Step 2: Deploy Your Project

1. On Vercel dashboard, click **"Add New"** → **"Project"**
2. You should see `careerlens-ai` repository listed
3. Click to select it
4. Vercel shows configuration:
   - **Framework**: Select "Next.js" (auto-detected)
   - **Build Command**: `npm run build`
   - **Output Directory**: `.next`
   - Leave other settings as default
5. Click **"Deploy"**
6. Wait 2-3 minutes for deployment to complete

### Step 3: Get Your Live URL

When deployment is done, Vercel shows your URL:
- Example: `careerlens-ai.vercel.app`
- Click the link to see your live website!
- Share this URL with anyone!

---

## 🔄 Automatic Updates

### The Best Part: Automatic Deployments

After initial setup:
1. Make changes locally
2. Push to GitHub: `git push origin main`
3. Vercel automatically redeploys
4. Your live website updates in 1-2 minutes!

No manual deployment needed!

---

## 📱 Domain Names (Optional)

### Add a Custom Domain

1. In Vercel dashboard, go to your project
2. Click "Settings"
3. Go to "Domains"
4. Click "Add Domain"
5. Enter your domain (must own it from GoDaddy, Namecheap, etc.)
6. Follow Vercel instructions to point domain to Vercel

Example: Instead of `careerlens-ai.vercel.app`, use `careerlens.com`

---

## 🔑 Git Concepts Explained

### Main
The "main" branch is your primary code. When you push to main, Vercel deploys it.

### Commit
A commit is like saving a version of your code. Include a message explaining changes.

### Push
Push uploads your commits from computer to GitHub.

### Pull
Pull downloads latest code from GitHub to your computer.

---

## 🆘 Common Issues & Solutions

### "fatal: not a git repository"
**Solution:**
```bash
cd path/to/careerlens-ai
git init
```

### "fatal: remote origin already exists"
**Solution:**
```bash
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/careerlens-ai.git
```

### "permission denied" when pushing
**Solution:** Check you have correct GitHub permissions:
1. Go to GitHub settings
2. SSH and GPG keys
3. Add your computer's SSH key (or use HTTPS instead)

### Vercel deployment failed
**Check:**
1. Did you push to GitHub?
2. Is there a syntax error in your code?
3. Check Vercel dashboard for error logs

---

## 📋 Complete Workflow Summary

### Initial Setup (One Time)
```
1. Create GitHub account
2. Create repository
3. Upload project to GitHub
4. Create Vercel account
5. Connect Vercel to GitHub repository
6. Deploy
```

### Regular Updates
```
1. Make code changes locally
2. Test with npm run dev
3. git add .
4. git commit -m "description"
5. git push origin main
6. Vercel auto-deploys
7. Check your live website
```

---

## 🎓 Learning Resources

### GitHub Basics
- [GitHub Skills](https://github.com/skills)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com)

### Vercel Documentation
- [Vercel Docs](https://vercel.com/docs)
- [Deploying Next.js](https://vercel.com/docs/frameworks/nextjs)

### Next.js & Development
- [Next.js Tutorial](https://nextjs.org/learn)
- [React Basics](https://react.dev)

---

## ✨ Congratulations!

You now have:
- ✅ Code stored on GitHub
- ✅ Website deployed to Vercel
- ✅ Automatic deployments on push
- ✅ Live, shareable URL
- ✅ Professional development workflow

**Share your website with the world!** 🎉

---

## 🆘 Still Stuck?

1. **GitHub Issues**: Search [github.com/issues](https://github.com)
2. **Stack Overflow**: Search your error on [stackoverflow.com](https://stackoverflow.com)
3. **Community**: Ask in development forums
4. **Support**: 
   - GitHub: [github.com/support](https://github.com/support)
   - Vercel: [vercel.com/support](https://vercel.com/support)

**You've got this!** 💪
