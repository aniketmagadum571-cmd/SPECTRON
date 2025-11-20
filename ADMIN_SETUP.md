# Spectron Admin Panel - Setup Guide

## ✅ What I've Created:

1. **Admin Panel**: `/admin/index.html` - Your content management interface
2. **CMS Config**: `/admin/config.yml` - Defines what you can edit
3. **Identity Widget**: Added to main site for authentication

---

## 🚀 Deployment Steps (5 minutes)

### Step 1: Deploy to Netlify

1. Go to https://www.netlify.com/
2. Sign up with **Email** or **GitHub**
3. Click "Add new site" → "Deploy manually"
4. **Drag your entire `aniket-makes` folder** into the drop zone
5. Wait for deployment (~30 seconds)
6. Your site is live! Copy the URL (e.g., `https://spectron-xyz.netlify.app`)

### Step 2: Enable Netlify Identity

1. In Netlify dashboard, go to **Site settings** → **Identity**
2. Click **"Enable Identity"**
3. Under **Registration preferences**, select:
   - ✅ **Invite only** (so only you can access)
4. Under **External providers**, optionally enable:
   - Google, GitHub (for easier login)
5. Click **"Save"**

### Step 3: Enable Git Gateway

1. Still in **Identity** settings
2. Scroll to **Services** → **Git Gateway**
3. Click **"Enable Git Gateway"**
4. This allows the CMS to save changes

### Step 4: Invite Yourself as Admin

1. Go to **Identity** tab (top menu)
2. Click **"Invite users"**
3. Enter **your email address**
4. Click **"Send"**
5. Check your email for the invitation
6. Click the link and **set your password**

---

## 🎨 Using the Admin Panel

### Access Admin:
```
https://YOUR-SITE.netlify.app/admin
```

### Login:
1. Click **"Login with Netlify Identity"**
2. Enter your email and password
3. You're in! 🎉

### Edit Content:

**Hero Section:**
- Click "Site Settings" → "Hero Section"
- Edit title, subtitle, button text
- Click "Save"
- Changes go live immediately!

**Process Steps:**
- Click "Process Steps"
- Click existing step to edit OR "New Process Steps" to add
- Edit title, description, upload image
- Click "Publish"

**Projects:**
- Click "Projects"
- Click existing project to edit OR "New Projects" to add
- Edit title, description, upload image
- Set order number (1, 2, 3...)
- Click "Publish"

---

## 📱 Current Limitations

Since we're using Netlify CMS with the current static site:

❌ **Not Dynamic Yet**: Changes save to files, but site needs to read them
✅ **Solution**: I need to update `index.html` to load content from JSON files

---

## 🔄 Next Steps (Choose One):

### Option A: Make It Fully Dynamic (Recommended)
I'll update your site to:
- Read hero text from `content/hero.json`
- Load process steps from `content/process/`
- Load projects from `content/projects/`
- **Result**: Edit in admin → Changes appear instantly

**Time**: 30 minutes to implement

### Option B: Keep It Simple
- Use admin panel to manage content
- Manually copy changes to `index.html` when needed
- **Result**: Admin panel works, but manual step required

---

## 🎯 What Do You Want?

**Tell me:**
1. **Option A**: Make the site fully dynamic (I'll update the code now)
2. **Option B**: Keep it simple for now

I recommend **Option A** so you can edit everything from the admin panel without touching code!

---

## 🔐 Security Notes:

- ✅ Only invited users can access `/admin`
- ✅ Your email is the only admin
- ✅ All changes are tracked (version control)
- ✅ Can revert to previous versions anytime

---

## 📞 Quick Reference:

**Admin URL**: `https://YOUR-SITE.netlify.app/admin`  
**Login**: Your email + password you set  
**Invite more admins**: Netlify Dashboard → Identity → Invite users

Ready to deploy? Let me know if you want Option A (dynamic site) or Option B (simple)!
