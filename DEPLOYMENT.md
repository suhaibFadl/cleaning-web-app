# GitHub Pages Deployment Guide

Follow these steps to deploy your cleaning web app to GitHub Pages:

## Step 1: Initialize Git Repository (if not already done)

```bash
cd C:\Users\Surface\Desktop\Dev\cleaning-web-app
git init
git add .
git commit -m "Initial commit: Cleaning materials web app"
```

## Step 2: Create GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Name it: `cleaning-web-app` (or any name you prefer)
5. **Do NOT** initialize with README, .gitignore, or license (we already have these)
6. Click "Create repository"

## Step 3: Connect and Push to GitHub

```bash
# Add your GitHub repository as remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/cleaning-web-app.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

## Step 4: Enable GitHub Pages

### Option A: Using GitHub Actions (Recommended - Automatic)

1. Go to your repository on GitHub
2. Click on "Settings" tab
3. Click on "Pages" in the left sidebar
4. Under "Source", select "GitHub Actions"
5. The workflow will automatically deploy on every push to main branch

### Option B: Using Static Site (Manual)

1. Go to your repository on GitHub
2. Click on "Settings" tab
3. Click on "Pages" in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Select branch: `main` (or `master`)
6. Select folder: `/ (root)`
7. Click "Save"

## Step 5: Access Your Site

Your site will be available at:
```
https://YOUR_USERNAME.github.io/cleaning-web-app
```

**Note:** It may take a few minutes for the site to be live after the first deployment.

## Updating Your Site

To update your site:

```bash
# Make your changes to files
git add .
git commit -m "Update website content"
git push
```

If using GitHub Actions, the site will automatically redeploy. If using static site method, changes will be live within a few minutes.

## Troubleshooting

- **Site not loading?** Wait 5-10 minutes after first deployment
- **404 Error?** Make sure your `index.html` is in the root directory
- **Changes not showing?** Clear your browser cache or wait a few minutes
- **GitHub Actions failing?** Check the Actions tab for error messages

## Custom Domain (Optional)

To use a custom domain:

1. In GitHub Pages settings, enter your custom domain
2. Add a `CNAME` file in the root with your domain name
3. Configure DNS records with your domain provider
