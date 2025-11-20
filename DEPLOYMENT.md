# Spectron - Deployment Guide

This guide will help you deploy your Spectron website to the internet for free.

## Option 1: GitHub Pages (Recommended - Free & Easy)

### Steps:
1. **Create a GitHub account** (if you don't have one): https://github.com/signup

2. **Create a new repository**:
   - Go to https://github.com/new
   - Name it: `spectron` (or any name you prefer)
   - Make it **Public**
   - Click "Create repository"

3. **Upload your files**:
   - Click "uploading an existing file"
   - Drag and drop ALL files from `aniket-makes` folder:
     - `index.html`
     - `style.css`
     - `script.js`
     - `images/` folder (with all images inside)
   - Click "Commit changes"

4. **Enable GitHub Pages**:
   - Go to repository Settings → Pages
   - Under "Source", select `main` branch
   - Click "Save"
   - Your site will be live at: `https://YOUR-USERNAME.github.io/spectron/`

**Time to deploy**: ~5 minutes  
**Cost**: FREE  
**Custom domain**: Supported (optional)

---

## Option 2: Netlify (Fastest - Drag & Drop)

### Steps:
1. Go to https://www.netlify.com/
2. Click "Sign up" (use GitHub, Google, or email)
3. Click "Add new site" → "Deploy manually"
4. **Drag the entire `aniket-makes` folder** into the drop zone
5. Done! Your site is live instantly at: `https://random-name.netlify.app`

**Time to deploy**: ~2 minutes  
**Cost**: FREE  
**Custom domain**: Supported (optional)  
**Auto-updates**: Connect to GitHub for automatic deployments

---

## Option 3: Vercel (Best for Future Updates)

### Steps:
1. Go to https://vercel.com/
2. Click "Sign up" (use GitHub recommended)
3. Click "Add New" → "Project"
4. Import your GitHub repository (from Option 1)
5. Click "Deploy"
6. Your site is live at: `https://spectron.vercel.app`

**Time to deploy**: ~3 minutes  
**Cost**: FREE  
**Auto-updates**: Automatic when you push to GitHub

---

## Quick Comparison

| Platform | Speed | Auto-Updates | Custom Domain | Best For |
|----------|-------|--------------|---------------|----------|
| **GitHub Pages** | ⭐⭐⭐ | ✅ (with Git) | ✅ Free | Long-term hosting |
| **Netlify** | ⭐⭐⭐⭐⭐ | ✅ (with Git) | ✅ Free | Instant deployment |
| **Vercel** | ⭐⭐⭐⭐ | ✅ (with Git) | ✅ Free | Professional projects |

---

## Adding a Custom Domain (Optional)

All three platforms support custom domains for free:

1. Buy a domain from Namecheap, GoDaddy, or Google Domains (~$10-15/year)
2. In your hosting platform settings, add your custom domain
3. Update your domain's DNS settings (they'll provide instructions)
4. Wait 24-48 hours for DNS propagation

Example: `spectron.com` instead of `spectron.netlify.app`

---

## Recommended: GitHub Pages + Netlify

For the best experience:
1. **Use GitHub** to store your code (version control)
2. **Connect Netlify** to your GitHub repo for instant deployments
3. Every time you update code on GitHub, Netlify auto-deploys!

---

## Need Help?

- GitHub Pages: https://pages.github.com/
- Netlify Docs: https://docs.netlify.com/
- Vercel Docs: https://vercel.com/docs

Your site is ready to go live! 🚀
