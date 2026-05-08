# GitHub Pages Deployment Guide for SWS

## Quick Setup

### 1. Initialize Git Repository (if not already done)
```bash
git init
git add .
git commit -m "Initial SWS website"
```

### 2. Create GitHub Repository
- Go to https://github.com/new
- Name it whatever you want (e.g., `sws`, `sohrab-web-services`)
- Don't initialize with README (we already have one)
- Click "Create repository"

### 3. Push to GitHub
```bash
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

### 4. Enable GitHub Pages
1. Go to your repository on GitHub
2. Click "Settings"
3. Scroll down to "Pages" in the left sidebar
4. Under "Source", select "main" branch
5. Leave folder as "/ (root)"
6. Click "Save"

### 5. Access Your Site
After a few minutes, your site will be live at:
```
https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/
```

## Example Commands (Replace with your info)

```bash
# If your GitHub username is "aminarmenia" and repo is "sws"
git remote add origin https://github.com/aminarmenia/sws.git
git push -u origin main

# Your site will be at:
# https://aminarmenia.github.io/sws/
```

## Custom Domain (Optional)

If you own a domain like `sohrabws.am`:

1. Create a file named `CNAME` in your repository with your domain:
   ```
   sohrabws.am
   ```

2. Configure DNS (at your domain registrar):
   - Add an A record pointing to: `185.199.108.153`
   - Add an A record pointing to: `185.199.109.153`
   - Add an A record pointing to: `185.199.110.153`
   - Add an A record pointing to: `185.199.111.153`
   
   OR for subdomain (www.sohrabws.am):
   - Add CNAME record: `www` → `YOUR_USERNAME.github.io`

3. In GitHub Settings > Pages, enter your custom domain and save

## Updating Your Site

Whenever you make changes:
```bash
git add .
git commit -m "Update website"
git push
```

GitHub Pages will automatically rebuild and deploy your site!

## Cost

**100% FREE** ✨
- No hosting costs
- No server management
- Free SSL certificate
- Unlimited bandwidth (within GitHub's fair use)

## Notes

- GitHub Pages serves static files only (no server-side code)
- Perfect for this type of website
- The contact form uses `mailto:` links (opens user's email client)
- Course payments are handled manually through contact
