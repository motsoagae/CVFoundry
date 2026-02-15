# 🚀 Deployment Guide - GitHub Resume

Complete guide to deploying your GitHub Resume generator or generated portfolio.

## 📋 Table of Contents
1. [GitHub Pages](#github-pages)
2. [Vercel](#vercel)
3. [Netlify](#netlify)
4. [Custom Domain Setup](#custom-domain)
5. [Troubleshooting](#troubleshooting)

---

## 🌐 GitHub Pages (100% Free)

### Deploy the Generator Itself

**Step 1: Create a Repository**
```bash
git init
git add github-resume.html
git commit -m "Add GitHub Resume generator"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/github-resume.git
git push -u origin main
```

**Step 2: Enable GitHub Pages**
1. Go to your repo on GitHub
2. Click **Settings** → **Pages** (left sidebar)
3. Under "Source", select **main** branch
4. Click **Save**
5. Wait 1-2 minutes
6. Your site will be live at: `https://YOUR-USERNAME.github.io/github-resume/`

**Step 3: Set Index File**
Rename `github-resume.html` to `index.html` for cleaner URL:
```bash
mv github-resume.html index.html
git add index.html
git commit -m "Rename to index.html"
git push
```
Now accessible at: `https://YOUR-USERNAME.github.io/github-resume/`

### Deploy Your Generated Portfolio

**Option A: Separate Repository**
```bash
git init
git add your-portfolio.html
# Rename to index.html for cleaner URL
mv your-portfolio.html index.html
git add index.html
git commit -m "My awesome portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
git push -u origin main
```
✨ Your portfolio will be at: `https://YOUR-USERNAME.github.io/`

**Option B: Project Repository**
```bash
# Inside any existing repo
mkdir docs
mv your-portfolio.html docs/index.html
git add docs/
git commit -m "Add portfolio"
git push

# Then in GitHub Settings → Pages:
# Set source to "main" branch and "/docs" folder
```

---

## ⚡ Vercel (Free + Fast)

### One-Click Deploy

**Step 1: Install Vercel CLI**
```bash
npm install -g vercel
```

**Step 2: Deploy**
```bash
# Navigate to your folder
cd /path/to/github-resume

# Deploy (first time)
vercel

# Follow prompts:
# - Set up and deploy? Yes
# - Scope: your-username
# - Link to existing project? No
# - Project name: github-resume
# - Directory: ./
# - Override settings? No
```

**Step 3: Done!**
Your site is live at: `https://github-resume-xxx.vercel.app`

### Deploy from GitHub

1. Go to [vercel.com](https://vercel.com)
2. Click **"New Project"**
3. Import your GitHub repository
4. Vercel auto-detects static site
5. Click **Deploy**
6. Live in 30 seconds! 🎉

### Custom Settings (Optional)
Create `vercel.json`:
```json
{
  "version": 2,
  "name": "github-resume",
  "builds": [
    {
      "src": "github-resume.html",
      "use": "@vercel/static"
    }
  ],
  "routes": [
    {
      "src": "/",
      "dest": "/github-resume.html"
    }
  ]
}
```

---

## 🎯 Netlify (Free + Features)

### Drag & Drop Deploy (Easiest!)

1. Go to [netlify.com](https://netlify.com)
2. Sign up/login
3. Drag your HTML file onto the drop zone
4. Boom! Live in seconds
5. Get URL like: `https://amazing-name-123456.netlify.app`

### Deploy from Git

**Step 1: Push to GitHub** (if not already)
```bash
git init
git add .
git commit -m "Initial commit"
git push origin main
```

**Step 2: Connect to Netlify**
1. Go to [app.netlify.com](https://app.netlify.com)
2. Click **"Add new site"** → **"Import an existing project"**
3. Choose **GitHub**
4. Select your repository
5. Build settings:
   - Build command: (leave empty)
   - Publish directory: (leave empty or `.`)
6. Click **Deploy**

**Step 3: Done!**
Live at: `https://your-site-name.netlify.app`

### Netlify CLI Deploy

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login
netlify login

# Deploy
netlify deploy

# Follow prompts, then:
netlify deploy --prod
```

### Netlify Configuration (Optional)
Create `netlify.toml`:
```toml
[build]
  publish = "."

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[[headers]]
  for = "/*"
    [headers.values]
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
```

---

## 🌍 Custom Domain Setup

### For GitHub Pages

**Step 1: Add Domain to GitHub**
1. Go to repo **Settings** → **Pages**
2. Under "Custom domain", enter: `your-domain.com`
3. Click **Save**
4. GitHub creates a `CNAME` file in your repo

**Step 2: Configure DNS**
Add these records at your domain registrar:

**For Apex Domain (example.com):**
```
Type: A
Name: @
Value: 185.199.108.153
```
```
Type: A
Name: @
Value: 185.199.109.153
```
```
Type: A
Name: @
Value: 185.199.110.153
```
```
Type: A
Name: @
Value: 185.199.111.153
```

**For Subdomain (www.example.com):**
```
Type: CNAME
Name: www
Value: YOUR-USERNAME.github.io
```

**Step 3: Enable HTTPS**
1. Wait 24 hours for DNS propagation
2. Return to GitHub Pages settings
3. Check **"Enforce HTTPS"**

### For Vercel

**Step 1: Add Domain**
1. Go to project dashboard on Vercel
2. Click **Settings** → **Domains**
3. Enter your domain
4. Click **Add**

**Step 2: Configure DNS**
Vercel will show you the exact records needed:
```
Type: A
Name: @
Value: 76.76.19.19
```
```
Type: CNAME
Name: www
Value: cname.vercel-dns.com
```

**Step 3: Verify**
- Vercel auto-detects DNS changes
- SSL certificate issued automatically
- Usually live within minutes!

### For Netlify

**Step 1: Add Domain**
1. Go to **Site settings** → **Domain management**
2. Click **Add custom domain**
3. Enter your domain
4. Click **Verify**

**Step 2: Configure DNS**
Netlify will provide nameservers OR specific records:

**Option A: Nameservers (Recommended)**
```
dns1.p01.nsone.net
dns2.p01.nsone.net
dns3.p01.nsone.net
dns4.p01.nsone.net
```

**Option B: Records**
```
Type: A
Name: @
Value: 75.2.60.5
```
```
Type: CNAME
Name: www
Value: YOUR-SITE.netlify.app
```

**Step 3: Enable HTTPS**
- Netlify auto-provisions SSL via Let's Encrypt
- Usually ready in 1-2 minutes
- No configuration needed!

---

## 🐛 Troubleshooting

### GitHub Pages Issues

**❌ 404 Error**
- Make sure file is named `index.html`
- Check that GitHub Pages is enabled
- Verify branch is set to `main` (not `master`)
- Wait 2-3 minutes after pushing changes

**❌ CSS Not Loading**
- Use relative paths: `./style.css` not `/style.css`
- Check file names match exactly (case-sensitive)

**❌ HTTPS Not Available**
- Wait 24 hours after adding custom domain
- Verify DNS records are correct
- Remove and re-add custom domain if stuck

### Vercel Issues

**❌ Build Failed**
- Vercel expects `index.html` as entry point
- If using different name, configure in `vercel.json`

**❌ API Requests Blocked**
- Add CORS headers if needed
- Use environment variables for API keys

### Netlify Issues

**❌ Form Submission Not Working**
- Add `netlify` attribute to forms
- Or use Netlify's form handling

**❌ Redirect Not Working**
- Check `netlify.toml` syntax
- Ensure SPA fallback is configured

### General Issues

**❌ Claude API Errors**
- API key must be valid (no key needed in current version)
- Check browser console for specific errors
- Rate limits: 60 requests/hour for unauthenticated

**❌ GitHub API Rate Limit**
- Unauthenticated: 60 requests/hour
- Authenticated: 5000 requests/hour
- Wait an hour or add GitHub token

**❌ Slow Generation**
- AI description generation takes 2-5 seconds per project
- This is normal for quality output
- Consider caching results locally

---

## 📊 Performance Tips

### Optimize Loading Speed

1. **Minify HTML** (for production):
```bash
npm install -g html-minifier
html-minifier --collapse-whitespace --remove-comments github-resume.html -o github-resume.min.html
```

2. **Enable Caching**:
```html
<!-- Add to <head> -->
<meta http-equiv="Cache-Control" content="max-age=31536000">
```

3. **Lazy Load Images**:
```html
<img src="avatar.jpg" loading="lazy" alt="Avatar">
```

### CDN Configuration

**For GitHub Pages**: Automatic via Fastly CDN

**For Vercel**: Automatic global Edge Network

**For Netlify**: Automatic CDN + image optimization

---

## 🎉 Success Checklist

After deployment, verify:

- [ ] Site loads correctly
- [ ] All images display
- [ ] Links work properly
- [ ] Mobile responsive
- [ ] HTTPS enabled (shows padlock 🔒)
- [ ] Custom domain connected (if using)
- [ ] SEO meta tags present
- [ ] Analytics working (if added)
- [ ] Contact form working (if added)
- [ ] GitHub API calls successful

---

## 🚀 Next Steps

After successful deployment:

1. **Share Your Site**
   - Add to LinkedIn profile
   - Share on Twitter
   - Post in dev communities
   - Add to email signature

2. **Monitor Performance**
   - Add Google Analytics
   - Track GitHub API usage
   - Monitor site uptime

3. **Keep Updated**
   - Generate new portfolios as projects grow
   - Update content regularly
   - Fix any broken links

4. **Spread the Word**
   - Help others deploy their portfolios
   - Share on social media
   - Write a blog post about your experience

---

## 📞 Need Help?

- **GitHub Issues**: Report bugs or ask questions
- **Discord**: Join our community [link]
- **Twitter**: Tweet us [@GitHubResume]
- **Email**: support@github-resume.com

---

**Happy Deploying! 🎉**

Made with ⚡ by the GitHub Resume team
