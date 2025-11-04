# Deployment Guide

This project is configured for deployment on multiple platforms. Choose the option that best suits your needs.

## 🚀 Quick Deploy Options

### Option 1: Vercel (Recommended - Easiest)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone)

**Steps:**
1. Visit [vercel.com](https://vercel.com)
2. Sign in with GitHub
3. Click "Add New Project"
4. Import this repository
5. Vercel will auto-detect the configuration and deploy

**Features:**
- Automatic deployments on every push
- Preview deployments for pull requests
- Global CDN
- Free SSL certificate
- Custom domain support

---

### Option 2: Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start)

**Steps:**
1. Visit [netlify.com](https://netlify.com)
2. Sign in with GitHub
3. Click "Add new site" → "Import an existing project"
4. Select this repository
5. Netlify will use the `netlify.toml` configuration and deploy

**Features:**
- Automatic deployments on every push
- Deploy previews for pull requests
- Global CDN
- Free SSL certificate
- Custom domain support

---

### Option 3: GitHub Pages

**Prerequisites:**
- Repository must be public (or have GitHub Pro for private repos)
- Enable GitHub Pages in repository settings

**Steps:**
1. Go to repository Settings → Pages
2. Under "Source", select "GitHub Actions"
3. Push your code to the `main` branch
4. The GitHub Actions workflow will automatically build and deploy
5. Your site will be available at: `https://an3parts-dev.github.io/3d-configurator/`

**Features:**
- Free hosting for public repositories
- Automatic deployments via GitHub Actions
- Custom domain support (CNAME)

---

## 🛠️ Local Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

---

## 📝 Configuration Files

- **vercel.json** - Vercel deployment configuration
- **netlify.toml** - Netlify deployment configuration
- **.github/workflows/deploy.yml** - GitHub Actions workflow for GitHub Pages
- **vite.config.ts** - Vite configuration with conditional base path for GitHub Pages

---

## 🔧 Custom Domain Setup

### Vercel
1. Go to Project Settings → Domains
2. Add your custom domain
3. Follow DNS configuration instructions

### Netlify
1. Go to Site Settings → Domain Management
2. Add custom domain
3. Follow DNS configuration instructions

### GitHub Pages
1. Add a `CNAME` file to the `public` folder with your domain
2. Configure DNS with your domain provider
3. Enable "Enforce HTTPS" in repository settings

---

## 📦 Build Output

- **Output Directory:** `dist/`
- **Build Command:** `npm run build`
- **Development Server:** `npm run dev`

---

## 🌐 Environment Variables

This project currently doesn't require environment variables for basic deployment. If you need to add API keys or other secrets:

### Vercel
Add them in Project Settings → Environment Variables

### Netlify
Add them in Site Settings → Build & Deploy → Environment

### GitHub Pages
Add them as repository secrets in Settings → Secrets and Variables → Actions

---

## 🐛 Troubleshooting

### Build fails
- Ensure Node.js version 18 or higher
- Clear `node_modules` and reinstall: `rm -rf node_modules package-lock.json && npm install`
- Check for TypeScript errors: `npm run lint`

### 404 on page refresh (SPA routing)
- Vercel and Netlify configs include redirects to handle this
- For other platforms, ensure proper SPA redirect rules

### Assets not loading
- Check the `base` path in `vite.config.ts`
- For GitHub Pages, ensure `GITHUB_PAGES` env var is set to `'true'`

---

## 📚 Additional Resources

- [Vite Deployment Guide](https://vitejs.dev/guide/static-deploy.html)
- [Vercel Documentation](https://vercel.com/docs)
- [Netlify Documentation](https://docs.netlify.com/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
