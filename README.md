# Appalachian Health Foundation Website

Your website is now ready to deploy! This folder contains 3 files:

1. **index.html** - Main HTML file with both About and Research pages
2. **styles.css** - All styling
3. **script.js** - JavaScript for navigation and tabs

## How to Deploy to GitHub Pages

### Step 1: Create a GitHub Account
1. Go to https://github.com
2. Sign up for a free account if you don't have one

### Step 2: Create a New Repository
1. Click the "+" icon in top right → "New repository"
2. Name it: `appalachian-health-foundation` (or any name)
3. Make sure it's set to **Public**
4. Click "Create repository"

### Step 3: Upload Your Files
1. Click "uploading an existing file"
2. Drag and drop these 3 files:
   - index.html
   - styles.css
   - script.js
3. Click "Commit changes"

### Step 4: Enable GitHub Pages
1. Go to your repository Settings
2. Click "Pages" in the left sidebar
3. Under "Source", select "Deploy from a branch"
4. Under "Branch", select "main" and "/ (root)"
5. Click "Save"
6. Wait a few minutes - your site will be live at: https://yourusername.github.io/appalachian-health-foundation

### Step 5: Connect Your GoDaddy Domain

**In GitHub:**
1. Settings → Pages → Custom domain
2. Enter: `appalachianhealthfoundation.org`
3. Click "Save"

**In GoDaddy:**
1. Log into GoDaddy → My Products → DNS
2. Delete any existing A records pointing to GoDaddy
3. Add these 4 A records (Name: @):
   - 185.199.108.153
   - 185.199.109.153
   - 185.199.110.153
   - 185.199.111.153
4. Add CNAME record:
   - Name: www
   - Value: yourusername.github.io
5. Save changes

**Back in GitHub:**
1. Create a new file called "CNAME" (no extension)
2. Content: `appalachianhealthfoundation.org`
3. Commit the file

### Wait 24-48 hours for DNS to propagate

Your website will then be live at appalachianhealthfoundation.org!

## Alternative: Deploy to Netlify (Even Easier!)

1. Go to https://netlify.com and sign up
2. Drag and drop these 3 files onto Netlify's deploy page
3. Your site is instantly live!
4. Click "Domain settings" → "Add custom domain"
5. Enter your domain and follow Netlify's DNS instructions for GoDaddy

## Features

✅ Responsive design (works on mobile, tablet, desktop)
✅ Two pages: About and Research
✅ Mobile navigation menu
✅ Tabbed research findings section
✅ Professional styling
✅ No monthly fees - completely free hosting!

## Need Help?

If you run into any issues, just ask!
