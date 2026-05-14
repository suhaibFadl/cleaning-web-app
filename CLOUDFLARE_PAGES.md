# Cloudflare Pages Deployment Guide

This guide will help you deploy your static cleaning web app to Cloudflare Pages.

## Deployment Settings

When setting up your project on Cloudflare Pages, use these settings:

### Required Fields:

1. **Project name**: `cleaning-web-app` (already filled)

2. **Build command**: 
   - **Leave empty** (this is a static site with no build process)
   - OR use: `echo "No build needed"` (if the field is required)

3. **Deploy command**: 
   - **Remove** `npx wrangler deploy` (this is for Cloudflare Workers, not Pages)
   - **Leave empty** (Cloudflare Pages handles deployment automatically)

4. **Build output directory**: 
   - Leave as default (usually `/` or root)
   - This is where your `index.html` file is located

5. **Root directory**: 
   - Leave as default (usually `/` or root)

### Additional Settings:

- **Framework preset**: Select "None" or "Static Site"
- **Node version**: Not needed (no Node.js build process)
- **Builds for non-production branches**: Keep checked if you want preview deployments

## Step-by-Step Deployment

1. **Connect your GitHub repository**:
   - Make sure your code is pushed to GitHub
   - Repository: `suhaibFadl/cleaning-web-app`

2. **Fill in the deployment fields** as specified above

3. **Click "Deploy"**

4. **Wait for deployment**:
   - Cloudflare will automatically deploy your site
   - You'll get a URL like: `https://cleaning-web-app.pages.dev`

## Important Notes

- **This is a static HTML site**, so no build process is needed
- Cloudflare Pages will automatically serve your `index.html` file
- All static assets (videos, images, etc.) will be served from the root directory
- The site will automatically redeploy when you push changes to your main branch

## Troubleshooting

- **404 errors**: Make sure `index.html` is in the root directory
- **Assets not loading**: Check that file paths are relative (e.g., `videos/video.mp4` not `/videos/video.mp4`)
- **Build fails**: Since there's no build command, this shouldn't happen. If it does, check that the output directory is set correctly

## Custom Domain

After deployment, you can add a custom domain:
1. Go to your project settings in Cloudflare Pages
2. Click "Custom domains"
3. Add your domain and follow DNS setup instructions
