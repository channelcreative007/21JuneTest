# CareerLens AI - Setup Commands Reference

## 🖥️ Terminal Commands for Windows, Mac & Linux

### Prerequisites Check
```bash
# Check Node.js is installed (should show v16+)
node --version

# Check npm is installed
npm --version

# Check git is installed
git --version
```

---

## 📦 Local Development Setup

### Step 1: Extract and Navigate
**Windows (Command Prompt):**
```bash
cd C:\Users\YourUsername\Desktop\careerlens-ai
```

**Mac/Linux (Terminal):**
```bash
cd ~/Desktop/careerlens-ai
# or
cd /path/to/careerlens-ai
```

### Step 2: Install Dependencies
```bash
npm install
```
Wait for installation to complete (takes 1-2 minutes)

### Step 3: Run Development Server
```bash
npm run dev
```
Output will show:
```
> careerlens-ai@1.0.0 dev
> next dev

- ready started server on 0.0.0.0:3000, url: http://localhost:3000
```

### Step 4: Open in Browser
Visit: `http://localhost:3000`

### Step 5: Stop Server
Press `Ctrl+C` in terminal

---

## 🔧 Common Commands

### Install specific package
```bash
npm install package-name
```

### Update all packages
```bash
npm update
```

### Build for production
```bash
npm run build
```

### Start production build
```bash
npm start
```

### Check for linting errors
```bash
npm run lint
```

### Clean cache
```bash
rm -rf .next node_modules
npm install
npm run dev
```

---

## 🐙 Git & GitHub Setup

### Initialize Git (first time only)
```bash
git init
```

### Check Git status
```bash
git status
```

### Add all files
```bash
git add .
```

### Commit changes
```bash
git commit -m "Your commit message here"
```

### Add GitHub remote (replace YOUR_USERNAME)
```bash
git remote add origin https://github.com/YOUR_USERNAME/careerlens-ai.git
git branch -M main
git push -u origin main
```

### View remotes
```bash
git remote -v
```

### Push changes to GitHub
```bash
git push origin main
```

### Pull from GitHub
```bash
git pull origin main
```

### Clone existing repository
```bash
git clone https://github.com/YOUR_USERNAME/careerlens-ai.git
cd careerlens-ai
npm install
npm run dev
```

---

## 🚀 Vercel Deployment

### Option 1: Via GitHub (Automatic)
1. Create Vercel account at vercel.com
2. Connect GitHub account
3. Select `careerlens-ai` repository
4. Vercel auto-deploys on every push to `main`

### Option 2: Via Vercel CLI
```bash
# Install Vercel CLI globally
npm i -g vercel

# Deploy from project directory
vercel

# Follow prompts to complete deployment
```

### View deployment status
```bash
vercel env
```

### View logs
```bash
vercel logs
```

---

## 📝 Environment Variables

### Create .env.local file
```bash
# Copy example file
cp .env.example .env.local

# Or create manually
# Windows (Command Prompt)
copy .env.example .env.local

# Mac/Linux
cp .env.example .env.local
```

### Edit .env.local
Add your variables:
```
NEXT_PUBLIC_SITE_URL=https://careerlens-ai.vercel.app
NEXT_PUBLIC_API_KEY=your_api_key_here
```

---

## 🧹 Cleanup & Maintenance

### Remove node_modules (free up space)
```bash
rm -rf node_modules
# Windows: rmdir /s /q node_modules
```

### Remove build cache
```bash
rm -rf .next
```

### Fresh install
```bash
rm -rf node_modules .next
npm install
npm run dev
```

### Check package size
```bash
npm ls
```

---

## 🔍 Troubleshooting Commands

### Check Node modules are installed
```bash
npm ls
```

### Verify Next.js installation
```bash
npx next --version
```

### Test build
```bash
npm run build
```

### Find errors
```bash
npm run lint
```

### Clear npm cache
```bash
npm cache clean --force
```

### Reinstall everything
```bash
rm -rf node_modules package-lock.json
npm install
npm run dev
```

---

## 📊 Useful File Operations

### List all files (Linux/Mac)
```bash
ls -la
```

### List all files (Windows)
```bash
dir
```

### Create new directory
```bash
mkdir new-folder
```

### Remove file
```bash
rm filename.txt
# Windows: del filename.txt
```

### Remove directory
```bash
rm -rf folder-name
# Windows: rmdir /s /q folder-name
```

### View file contents
```bash
cat filename.txt
# Windows: type filename.txt
```

---

## 🔐 Security

### Generate secure random string
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### Never commit secrets
```bash
# Add to .gitignore
echo ".env.local" >> .gitignore
echo ".env.*.local" >> .gitignore
```

---

## 📱 Mobile Testing

### Test responsive design locally
```bash
npm run dev
```
Then open `http://localhost:3000` in:
- Chrome DevTools (F12) → Toggle device toolbar
- Safari → Develop → Enter Responsive Design Mode
- Firefox → Right-click → Inspect → Responsive Design Mode

---

## 💡 Pro Tips

### Use npm shortcuts
```bash
npm i    # Instead of npm install
npm run  # Lists available scripts
npm ls   # Lists dependencies
```

### Open in VS Code from terminal
```bash
code .
```

### Keep terminal organized
```bash
# Windows
cls

# Mac/Linux
clear
```

### Background processes
```bash
# Run npm dev and keep using terminal (Mac/Linux)
npm run dev &

# Bring back to foreground
fg
```

---

## 📞 Getting Help

### Show npm version
```bash
npm -v
```

### Show npm help
```bash
npm help
```

### Show specific command help
```bash
npm help start
```

### Check Node.js documentation
Visit: https://nodejs.org/docs

---

## 🎯 Full Deployment Workflow Example

```bash
# 1. Development
npm install
npm run dev

# 2. Make changes and test
# (Edit files, verify locally)

# 3. Git workflow
git status
git add .
git commit -m "Add new feature"
git push origin main

# 4. Vercel auto-deploys
# (Check Vercel dashboard)

# 5. Verify live site
# Visit your-site.vercel.app
```

---

**Keep this file handy for reference!** 📌
