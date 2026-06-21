# CareerLens AI - Complete Deployment Guide

## 🚀 Quick Start (5 minutes)

### Step 1: GitHub Setup
1. Create account at [GitHub.com](https://github.com) (if you don't have one)
2. Create new repository:
   - Click "+" in top-right → "New repository"
   - Name it: `careerlens-ai`
   - Description: "AI-powered career guidance platform"
   - Select "Public"
   - Click "Create repository"

### Step 2: Upload Project to GitHub
1. Open terminal/command prompt
2. Navigate to project folder:
   ```bash
   cd careerlens-ai
   ```
3. Initialize Git:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: CareerLens AI website"
   ```
4. Connect to GitHub (replace YOUR_USERNAME):
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/careerlens-ai.git
   git branch -M main
   git push -u origin main
   ```

### Step 3: Deploy to Vercel
1. Go to [Vercel.com](https://vercel.com)
2. Click "Sign Up" and connect with GitHub
3. Click "Add New" → "Project"
4. Select `careerlens-ai` repository
5. Click "Deploy"
6. **Done!** Your website is live 🎉

## 📱 Full Installation & Setup

### Local Development

#### Prerequisites
- Node.js 16 or higher
- npm or yarn
- Git
- Code editor (VS Code recommended)

#### Step 1: Install Node.js
- Download from [nodejs.org](https://nodejs.org)
- Install the LTS version
- Verify installation:
  ```bash
  node --version
  npm --version
  ```

#### Step 2: Project Setup
1. Extract the project files
2. Open terminal in project folder
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start development server:
   ```bash
   npm run dev
   ```
5. Open browser: `http://localhost:3000`

### Make Code Changes

All website content is in:
- **Pages**: `app/` folder (homepage, features, pricing, etc.)
- **Components**: `components/` folder (navigation, hero, footer, etc.)
- **Styles**: `app/globals.css` and Tailwind classes

#### Example: Change Hero Title
1. Open `components/Hero.tsx`
2. Find: `<h1>Your AI-Powered <span>Career Guide</span></h1>`
3. Edit the text
4. Save - changes appear instantly on `localhost:3000`

## 🔗 Connect GitHub to Vercel (Detailed)

### If You're New to Git/GitHub

1. **Create GitHub Account**
   - Go to [github.com](https://github.com)
   - Click "Sign up"
   - Create account with email, password, username

2. **Create New Repository**
   - On GitHub home, click "+" (top-right) → "New repository"
   - Enter name: `careerlens-ai`
   - Add description (optional)
   - Leave as Public
   - Click "Create repository"
   - You'll see a page with Git commands

3. **Install Git**
   - Download from [git-scm.com](https://git-scm.com)
   - Install with default settings
   - Open terminal/command prompt
   - Verify: `git --version`

4. **Upload Project**
   ```bash
   # Navigate to your project folder
   cd C:\Users\YourName\careerlens-ai

   # Or on Mac/Linux
   cd ~/careerlens-ai

   # Initialize Git
   git init
   git add .
   git commit -m "Initial commit: CareerLens AI"

   # Add GitHub remote (replace YOUR_USERNAME)
   git remote add origin https://github.com/YOUR_USERNAME/careerlens-ai.git
   git branch -M main
   git push -u origin main
   ```

5. **Verify on GitHub**
   - Refresh your GitHub repository page
   - You should see all your files there

### Deploy with Vercel

1. **Create Vercel Account**
   - Go to [vercel.com](https://vercel.com)
   - Click "Sign Up"
   - Select "Continue with GitHub"
   - Authorize Vercel to access your GitHub

2. **Import Project**
   - On Vercel dashboard, click "Add New" → "Project"
   - Find and select `careerlens-ai` repository
   - Framework: Select "Next.js"
   - Click "Deploy"

3. **Automatic Deployments**
   - Vercel watches your GitHub repository
   - Any push to `main` branch auto-deploys
   - You get a live URL like: `careerlens-ai.vercel.app`

## 📊 Project File Structure

### Important Files to Know

```
careerlens-ai/
├── app/                 # Website pages
│   ├── page.tsx        # Homepage (/)
│   ├── layout.tsx      # Page template
│   ├── globals.css     # Global styles
│   └── [features/pricing/about/contact/login/get-started]/page.tsx
│
├── components/         # Reusable components
│   ├── Navigation.tsx  # Top navbar
│   ├── Hero.tsx       # Hero section
│   ├── Features.tsx   # Features section
│   └── Footer.tsx     # Bottom footer
│
├── public/            # Images & static files
├── package.json       # Project dependencies
├── next.config.js     # Next.js config
├── tailwind.config.js # Tailwind config
├── vercel.json        # Vercel deployment config
└── README.md          # Documentation
```

## 🎨 Customization Guide

### Change Website Title/Description
**File**: `app/layout.tsx`
```tsx
export const metadata: Metadata = {
  title: "Your New Title - AI Career Guidance",
  description: "Your new description here",
};
```

### Change Colors
**File**: `tailwind.config.js`
```js
colors: {
  primary: "#6366f1",      // Change this hex code
  secondary: "#8b5cf6",    // Change this
  accent: "#ec4899",       // Change this
}
```

### Update Navigation Links
**File**: `components/Navigation.tsx`
```tsx
const navItems = [
  { label: "Home", href: "/" },
  { label: "Features", href: "/features" },
  // Add or modify here
];
```

### Edit Page Content
Edit corresponding files in `app/` folder:
- Home content: `app/page.tsx`
- Features: `app/features/page.tsx`
- Pricing: `app/pricing/page.tsx`
- About: `app/about/page.tsx`
- Contact: `app/contact/page.tsx`

## 🔧 Environment Variables

Create `.env.local` file (copy from `.env.example`):
```
NEXT_PUBLIC_SITE_URL=https://careerlens-ai.vercel.app
```

Add API keys here for future backend integrations.

## 📦 Building for Production

```bash
npm run build
npm start
```

This creates an optimized production build.

## 🚨 Troubleshooting

### Pages not updating after push to GitHub
- Wait 1-2 minutes for Vercel to redeploy
- Check Vercel dashboard for deployment status
- Look for errors in deployment logs

### Build fails on Vercel
- Check Node.js version compatibility
- Verify all imports are correct
- Check for TypeScript errors locally:
  ```bash
  npm run build
  ```

### Changes not showing locally
- Stop dev server: `Ctrl+C`
- Restart: `npm run dev`
- Clear browser cache: `Ctrl+Shift+Delete`

## 📚 Learning Resources

- **Next.js**: [nextjs.org/learn](https://nextjs.org/learn)
- **Tailwind CSS**: [tailwindcss.com/docs](https://tailwindcss.com/docs)
- **React**: [react.dev](https://react.dev)
- **TypeScript**: [typescriptlang.org](https://www.typescriptlang.org)
- **Git/GitHub**: [github.com/skills](https://github.com/skills)

## 🆘 Getting Help

1. **Check error messages** - They usually tell you what's wrong
2. **Google the error** - Most issues have solutions online
3. **Check GitHub Issues** - Others may have had same problem
4. **Vercel Support** - [vercel.com/support](https://vercel.com/support)

## ✅ Deployment Checklist

- [ ] Extract project files
- [ ] Create GitHub account
- [ ] Create GitHub repository
- [ ] Push project to GitHub
- [ ] Create Vercel account
- [ ] Connect GitHub to Vercel
- [ ] Deploy project
- [ ] Verify website is live
- [ ] Customize branding and content
- [ ] Test all pages and links
- [ ] Share your website! 🎉

---

**Congratulations! Your professional website is now live!**

Need help? Check the README.md or refer back to this guide.
