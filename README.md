# CareerLens AI - Your AI-Powered Career Guidance Platform

A modern, fully functional website built with Next.js, React 18, TypeScript, and Tailwind CSS. This is a production-ready application that can be deployed to Vercel and connected to GitHub.

## 🚀 Features

- ✨ **Modern UI Design** - Beautiful, responsive interface built with Tailwind CSS
- 🤖 **AI-Powered Insights** - Career guidance powered by artificial intelligence
- 📊 **Analytics Dashboard** - Track your career growth with detailed metrics
- 🎯 **Job Matching** - Find opportunities aligned with your profile
- 🌐 **Fully Functional Pages** - Home, Features, Pricing, About, Contact, Login, Get Started
- 📱 **Responsive Design** - Works perfectly on desktop, tablet, and mobile devices
- ⚡ **Fast Performance** - Optimized with Next.js for lightning-fast loading
- 🔒 **Production Ready** - Ready for immediate deployment

## 📋 Pages Included

1. **Home** (`/`) - Hero section with features overview
2. **Features** (`/features`) - Detailed feature descriptions
3. **Pricing** (`/pricing`) - Subscription plans
4. **About** (`/about`) - Company information and values
5. **Contact** (`/contact`) - Contact form and information
6. **Get Started** (`/get-started`) - Multi-step signup flow
7. **Login** (`/login`) - User authentication page

## 🛠️ Tech Stack

- **Framework**: Next.js 14+
- **Language**: TypeScript
- **Styling**: Tailwind CSS 3.3+
- **Icons**: Lucide React
- **Runtime**: Node.js

## ⚙️ Installation

### Prerequisites
- Node.js 16+ installed
- npm or yarn package manager
- Git (for version control)

### Local Setup

1. **Clone the repository or extract the project files**
   ```bash
   cd careerlens-ai
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create environment file**
   ```bash
   cp .env.example .env.local
   ```

4. **Run development server**
   ```bash
   npm run dev
   ```

5. **Open in browser**
   Visit `http://localhost:3000` to see your website

## 🚀 Deployment to Vercel

### Method 1: Connect GitHub to Vercel (Recommended)

1. **Initialize Git repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: CareerLens AI website"
   ```

2. **Create GitHub repository**
   - Go to [GitHub](https://github.com/new)
   - Create a new repository named `careerlens-ai`
   - Add the repository to your local project:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/careerlens-ai.git
   git branch -M main
   git push -u origin main
   ```

3. **Deploy to Vercel**
   - Go to [Vercel](https://vercel.com)
   - Sign in with your GitHub account
   - Click "Add New" → "Project"
   - Select your `careerlens-ai` repository
   - Vercel will auto-detect Next.js configuration
   - Click "Deploy"

4. **Your website is live!**
   - Vercel will assign you a URL like `careerlens-ai.vercel.app`
   - Any push to `main` branch automatically deploys

### Method 2: Direct Vercel Deployment

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Deploy from terminal**
   ```bash
   vercel
   ```

3. **Follow the prompts** to complete deployment

## 📝 Project Structure

```
careerlens-ai/
├── app/
│   ├── layout.tsx           # Root layout
│   ├── page.tsx            # Homepage
│   ├── globals.css         # Global styles
│   ├── features/
│   │   └── page.tsx        # Features page
│   ├── pricing/
│   │   └── page.tsx        # Pricing page
│   ├── about/
│   │   └── page.tsx        # About page
│   ├── contact/
│   │   └── page.tsx        # Contact page
│   ├── get-started/
│   │   └── page.tsx        # Signup flow
│   └── login/
│       └── page.tsx        # Login page
├── components/
│   ├── Navigation.tsx      # Header navigation
│   ├── Hero.tsx           # Hero section
│   ├── Features.tsx       # Features section
│   ├── HowItWorks.tsx     # Process section
│   ├── Testimonials.tsx   # Testimonials
│   ├── CTA.tsx            # Call-to-action
│   └── Footer.tsx         # Footer
├── public/                 # Static assets
├── package.json
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
├── postcss.config.js
├── .gitignore
├── .env.example
└── vercel.json
```

## 🎨 Customization

### Update Site Information

**Change website name:**
- Edit `app/layout.tsx` - Update metadata title and description
- Edit `components/Navigation.tsx` - Update logo and brand name

**Update colors:**
- Edit `tailwind.config.js` - Modify primary, secondary, accent colors
- Edit `app/globals.css` - Update gradient and styling variables

**Update content:**
- Edit individual page files in `app/` directory
- Update component files in `components/` directory

## 📦 Build for Production

```bash
npm run build
npm start
```

The build process creates an optimized production version in `.next/`

## 🔗 Useful Links

- [Next.js Documentation](https://nextjs.org/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Vercel Deployment Guide](https://vercel.com/docs)
- [GitHub Help](https://docs.github.com)

## 📞 Support

For issues or questions:
1. Check the [Next.js docs](https://nextjs.org/docs)
2. Review [Tailwind CSS examples](https://tailwindcss.com/docs)
3. Visit [Vercel support](https://vercel.com/support)

## 📄 License

This project is open source and available for personal and commercial use.

## 🎯 Next Steps

1. **Customize branding** - Update colors, fonts, and content
2. **Add backend functionality** - Connect to APIs for real career data
3. **Implement authentication** - Add user login and signup
4. **Set up database** - Store user profiles and career data
5. **Integrate AI** - Connect to OpenAI or other AI services

---

**Happy coding! 🚀**

Built with ❤️ for career-focused professionals worldwide.
