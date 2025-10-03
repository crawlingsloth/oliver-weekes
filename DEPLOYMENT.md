# GitHub Pages Deployment Guide

## 📋 Overview

This guide walks you through deploying the Oliver Weekes portfolio to GitHub Pages. The site is built as a static website with no build process required, making deployment straightforward.

---

## 🚀 Quick Start

### Step 1: Create GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the "+" icon → "New repository"
3. Name your repository (e.g., `oliverweekes-portfolio`)
4. Choose "Public" visibility
5. Click "Create repository"

### Step 2: Push Your Code

```bash
# Navigate to your project directory
cd oliverweekes

# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Oliver Weekes portfolio"

# Add remote origin (replace with your URL)
git remote add origin https://github.com/YOUR-USERNAME/oliverweekes-portfolio.git

# Push to GitHub
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Scroll to **Pages** section (left sidebar)
4. Under "Source":
   - Select branch: **main**
   - Select folder: **/ (root)**
5. Click **Save**
6. Wait 1-2 minutes for deployment

Your site will be available at:
```
https://YOUR-USERNAME.github.io/oliverweekes-portfolio/
```

---

## 🔧 Configuration

### Update Base URLs

If your repository is NOT named after your username (e.g., not `username.github.io`), update paths:

**In all HTML files**, check that paths are relative:
```html
<!-- ✅ Correct -->
<link rel="stylesheet" href="css/styles.css">
<a href="about.html">About</a>

<!-- ❌ Incorrect (absolute paths won't work) -->
<link rel="stylesheet" href="/css/styles.css">
<a href="/about.html">About</a>
```

### Custom Domain (Optional)

#### Using a custom domain:

1. **Add CNAME file** to repository root:
```bash
echo "www.oliverweekes.com" > CNAME
git add CNAME
git commit -m "Add custom domain"
git push
```

2. **Configure DNS** with your domain provider:

**For www subdomain:**
```
Type: CNAME
Name: www
Value: YOUR-USERNAME.github.io
```

**For apex domain (oliverweekes.com):**
```
Type: A
Name: @
Value: 185.199.108.153
Value: 185.199.109.153
Value: 185.199.110.153
Value: 185.199.111.153
```

3. **Enable HTTPS** in GitHub Pages settings (takes ~24 hours)

---

## 📁 File Structure Verification

Ensure your repository has this structure:

```
oliverweekes-portfolio/
├── index.html              ← Homepage (required at root)
├── about.html
├── contact.html
├── README.md
├── DEPLOYMENT.md           ← This file
├── UI-UX-IMPROVEMENTS.md
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── assets/
│   └── images/
│       └── (your images)
└── projects/
    ├── justgo.html
    ├── production-status.html
    ├── catch.html
    └── periscope-horizons.html
```

---

## ✅ Pre-Deployment Checklist

### Required Files
- [ ] `index.html` exists at root
- [ ] All HTML files use relative paths
- [ ] CSS and JS files are in correct directories
- [ ] No broken internal links

### Content Review
- [ ] Update personal information (email, phone)
- [ ] Add actual project images to `assets/images/`
- [ ] Update meta descriptions in all HTML files
- [ ] Verify all external links work

### Performance
- [ ] All images optimized (use tools like TinyPNG)
- [ ] No large files (>5MB)
- [ ] External resources use CDN

### Testing
- [ ] Test locally first: `python3 -m http.server 8000` or `npx serve`
- [ ] Test on mobile devices
- [ ] Check all pages load correctly
- [ ] Verify forms work (mailto fallback)

---

## 🧪 Local Testing

Before deploying, test locally:

### Option 1: Python
```bash
cd oliverweekes
python3 -m http.server 8000
# Visit http://localhost:8000
```

### Option 2: Node.js
```bash
npx serve oliverweekes
# Visit http://localhost:3000
```

### Option 3: VS Code
1. Install "Live Server" extension
2. Right-click `index.html`
3. Select "Open with Live Server"

---

## 🔄 Updating Your Site

After making changes:

```bash
# Stage changes
git add .

# Commit with descriptive message
git commit -m "Update: description of changes"

# Push to GitHub
git push origin main
```

GitHub Pages will automatically rebuild (1-2 minutes).

---

## 🐛 Troubleshooting

### Site not loading

**Problem**: 404 error
**Solutions**:
- Ensure `index.html` is at repository root
- Check GitHub Pages is enabled in Settings
- Wait 2-3 minutes after first deployment
- Check repository visibility is "Public"

### Styles not loading

**Problem**: CSS/JS not applied
**Solutions**:
- Verify paths are relative (no leading `/`)
- Check file names match exactly (case-sensitive)
- Clear browser cache (Cmd+Shift+R / Ctrl+Shift+R)
- Check browser console for errors

### Images not showing

**Problem**: Broken image links
**Solutions**:
- Ensure images are committed to repository
- Check file paths are correct
- Verify image files are not too large (>5MB)
- Use correct file extensions (.jpg, .png, .svg)

### Custom domain not working

**Problem**: Domain not resolving
**Solutions**:
- Wait 24-48 hours for DNS propagation
- Check DNS settings with your provider
- Verify CNAME file contains correct domain
- Ensure "Enforce HTTPS" is enabled

### GitHub Pages not building

**Problem**: No deployment after push
**Solutions**:
- Check Actions tab for build errors
- Ensure no special characters in file names
- Verify repository settings have Pages enabled
- Check main branch is selected as source

---

## 📊 Monitoring

### Check Deployment Status

1. Go to repository **Actions** tab
2. Look for "pages build and deployment" workflows
3. Green checkmark = successful
4. Red X = failed (click for details)

### View Live Site

```
https://YOUR-USERNAME.github.io/REPO-NAME/
```

Or if using custom domain:
```
https://www.oliverweekes.com
```

---

## 🔒 Security Best Practices

### Recommended Settings

1. **Enable "Enforce HTTPS"** (Settings → Pages)
2. **Add `.gitignore`** if needed:
```
.DS_Store
*.log
node_modules/
.env
```

3. **Protect sensitive data**:
   - Never commit API keys
   - Use environment variables for secrets
   - Review commits before pushing

### Privacy Considerations

- Email addresses are visible in HTML
- Phone numbers are public
- Consider using contact forms for privacy
- Review personal information before deployment

---

## 🚀 Performance Optimization

### Image Optimization

**Before uploading images**:
1. Resize to appropriate dimensions (max 1920px wide)
2. Compress using [TinyPNG](https://tinypng.com/)
3. Use modern formats (WebP with JPG fallback)
4. Implement lazy loading (already done in code)

### CDN Usage

Already implemented:
- ✅ Google Fonts via CDN
- ✅ AOS library via unpkg CDN
- ✅ No build process needed

### Caching

GitHub Pages automatically provides:
- Browser caching headers
- CDN distribution
- GZIP compression

---

## 📈 Analytics (Optional)

### Add Google Analytics

Add to `<head>` of all HTML files:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

Replace `GA_MEASUREMENT_ID` with your tracking ID.

---

## 🔄 Continuous Deployment

### Automatic Deployment

GitHub Pages automatically deploys when you:
1. Push to main branch
2. Merge pull requests
3. Make changes via GitHub web interface

### Manual Deployment

Not needed! Every push triggers automatic rebuild.

---

## 🌐 SEO Configuration

### Meta Tags (Already Included)

Each page has:
```html
<meta name="description" content="...">
<title>Page Title | Oliver Weekes</title>
```

### Sitemap (Optional)

Create `sitemap.xml`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://www.oliverweekes.com/</loc>
    <lastmod>2025-10-03</lastmod>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://www.oliverweekes.com/about.html</loc>
    <lastmod>2025-10-03</lastmod>
    <priority>0.8</priority>
  </url>
  <!-- Add more URLs -->
</urlset>
```

### robots.txt (Optional)

Create `robots.txt`:
```
User-agent: *
Allow: /

Sitemap: https://www.oliverweekes.com/sitemap.xml
```

---

## 📱 Mobile Testing

### Test on Real Devices

1. Deploy to GitHub Pages
2. Visit on mobile devices:
   - iOS Safari
   - Android Chrome
   - Different screen sizes

### Browser DevTools

1. Open Chrome DevTools (F12)
2. Click device toggle (Ctrl+Shift+M)
3. Test various devices:
   - iPhone 12/13/14
   - iPad
   - Android phones

---

## 🎯 Success Criteria

### Deployment Complete When:

- [ ] Site loads at GitHub Pages URL
- [ ] All pages accessible
- [ ] Navigation works correctly
- [ ] Images display properly
- [ ] Forms function (mailto works)
- [ ] Responsive on mobile
- [ ] No console errors
- [ ] Custom domain configured (if applicable)
- [ ] HTTPS enabled

---

## 📚 Resources

### GitHub Pages Docs
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Custom Domain Setup](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)

### Tools
- [HTML Validator](https://validator.w3.org/)
- [CSS Validator](https://jigsaw.w3.org/css-validator/)
- [PageSpeed Insights](https://pagespeed.web.dev/)
- [Mobile-Friendly Test](https://search.google.com/test/mobile-friendly)

### Troubleshooting
- [GitHub Pages Troubleshooting](https://docs.github.com/en/pages/getting-started-with-github-pages/troubleshooting-404-errors-for-github-pages-sites)
- [DNS Troubleshooting](https://www.whatsmydns.net/)

---

## 🆘 Getting Help

### If you encounter issues:

1. **Check GitHub Status**: [githubstatus.com](https://www.githubstatus.com/)
2. **Review documentation**: See resources above
3. **Check browser console**: F12 → Console tab
4. **Clear cache**: Hard refresh (Cmd+Shift+R)
5. **Test incognito**: Rule out cache issues

### Support Channels

- GitHub Pages Documentation
- GitHub Community Forum
- Stack Overflow (tag: github-pages)

---

## ✨ Next Steps After Deployment

1. **Share your portfolio**:
   - Add link to LinkedIn
   - Update CV/resume
   - Share on social media

2. **Monitor performance**:
   - Run Lighthouse audits
   - Check PageSpeed Insights
   - Test on multiple devices

3. **Continuous improvement**:
   - Add more projects
   - Update content regularly
   - Gather user feedback

4. **Analytics**:
   - Set up Google Analytics
   - Track visitor behavior
   - Optimize based on data

---

## 📝 Deployment Checklist Summary

```
Pre-Deployment:
☐ All files committed to repository
☐ Relative paths verified
☐ Local testing complete
☐ Images optimized
☐ Content reviewed

GitHub Setup:
☐ Repository created
☐ Code pushed to main branch
☐ GitHub Pages enabled
☐ Source branch configured

Post-Deployment:
☐ Site loads correctly
☐ All pages accessible
☐ Mobile responsive
☐ No errors in console
☐ Custom domain (if needed)
☐ HTTPS enabled

Optional:
☐ Google Analytics added
☐ Sitemap created
☐ robots.txt added
☐ SEO optimized
```

---

**Last Updated**: 2025-10-03
**Repository**: oliverweekes-portfolio
**Live Site**: https://YOUR-USERNAME.github.io/oliverweekes-portfolio/

---

## 🎉 Congratulations!

Your modern, accessible portfolio is now live on GitHub Pages!

Remember: GitHub Pages is free, reliable, and perfect for static portfolios. Keep your content updated and your site will serve you well in your UX design career.

Happy deploying! 🚀
