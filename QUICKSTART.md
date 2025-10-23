# PathScout - 5-Minute Quick Start

Get PathScout live in 5 minutes. No coding required.

---

## Option 1: GitHub Pages (Free, Permanent)

**Perfect for: Actual launch, professional URL, free hosting**

### Steps:

1. **Create GitHub account** (if you don't have one)
   - Go to [github.com](https://github.com)
   - Sign up (free)

2. **Create new repository**
   - Click "+" → "New repository"
   - Name: `pathscout`
   - Public: ✓
   - Click "Create"

3. **Upload files**
   - Click "Add file" → "Upload files"
   - Drag `index.html` and `README.md`
   - Click "Commit changes"

4. **Enable GitHub Pages**
   - Settings → Pages
   - Source: Deploy from branch
   - Branch: main / root
   - Save

5. **Done!**
   - Your site: `https://YOUR-USERNAME.github.io/pathscout`
   - Wait 1-2 minutes for deployment

**Full guide:** See `SETUP.md`

---

## Option 2: Netlify (Easiest, Professional)

**Perfect for: Quick test, production deployment, custom domain**

### Steps:

1. **Sign up** at [netlify.com](https://netlify.com) (free)

2. **Deploy**
   - Drag and drop the `pathscout-github-kit` folder
   - Or click "New site from Git" → Connect GitHub

3. **Done!**
   - Your site: `https://random-name-12345.netlify.app`
   - Change to custom domain in settings

**Time: 2 minutes**

---

## Option 3: Local Testing (Development)

**Perfect for: Making changes before going live**

### Steps:

1. **Open terminal/command prompt**

2. **Navigate to folder**
   ```bash
   cd /path/to/pathscout-github-kit
   ```

3. **Start server** (choose one):
   
   **Python 3:**
   ```bash
   python3 -m http.server 8000
   ```
   
   **Python 2:**
   ```bash
   python -m SimpleHTTPServer 8000
   ```
   
   **Node.js:**
   ```bash
   npx serve
   ```
   
   **PHP:**
   ```bash
   php -S localhost:8000
   ```

4. **Open browser**
   - Go to: `http://localhost:8000`
   - Test your changes

5. **Stop server**
   - Press `Ctrl+C` in terminal

---

## Option 4: Direct File Open (Quickest Test)

**Perfect for: Instant preview**

### Steps:

1. Double-click `index.html`
2. Opens in your browser
3. Test it out

**Note:** Some features (like form submission) may not work without a server.

---

## What to Do After Deploying

### Immediate (5 minutes):

1. **Test it**
   - Open on desktop
   - Open on mobile
   - Try the assessment
   - Check email capture

2. **Share with 5 people**
   ```
   "Hey! I just launched this career assessment tool.
   Can you try it and give me feedback?
   [your-link]"
   ```

3. **Post on LinkedIn**
   ```
   "Just launched PathScout - helps people discover 
   high-income careers they qualify for.
   
   Try it: [your-link]
   
   Know someone stuck in their career? Share this!"
   ```

### First 24 Hours:

4. **Track metrics**
   - How many people visit?
   - How many complete it?
   - What feedback do you get?

5. **Make quick fixes**
   - Typos
   - Broken links
   - Confusing wording

6. **Share in 5 places**
   - LinkedIn (done ✓)
   - Facebook groups (2-3)
   - Reddit (r/careerchange)
   - Twitter/X
   - Your email list

### First Week:

7. **Get 100 users**
   - More social media posts
   - Tell more friends
   - Post in more groups
   - Local networking

8. **Set up email capture**
   - Google Forms (easiest)
   - Formspree (better)
   - Your own backend (best)

9. **Start building dynamic version**
   - Use `dynamic.html` as base
   - Add more features
   - Plan monetization

---

## Troubleshooting

### "My site shows 404"
- Wait 2-3 minutes after enabling Pages
- Check file is named `index.html`
- Make sure repo is Public

### "Email capture doesn't work"
- Check browser console (F12)
- Verify form endpoint URL
- Test with your own email first

### "Site looks broken"
- Clear browser cache
- Try different browser
- Check internet connection
- Verify Tailwind CDN loads

### "Can't edit files"
- Make sure you're logged into GitHub
- Click pencil icon to edit
- Check you have write permissions

---

## Quick Customization

### Change your brand name:
1. Open `index.html`
2. Find/replace "PathScout" with "YourBrand"
3. Save and commit

### Change colors:
1. Find the Tailwind config
2. Update the `gold` color values
3. Save and commit

### Add your logo:
1. Upload logo to repo
2. Replace the badge with: `<img src="logo.png">`
3. Save and commit

---

## Next Steps

- [ ] Deploy to GitHub Pages or Netlify
- [ ] Test on mobile and desktop
- [ ] Share with 10 people
- [ ] Set up email capture
- [ ] Track metrics
- [ ] Get 100 users this week
- [ ] Build dynamic version
- [ ] Launch premium tier

---

## Resources

- **Full Setup Guide**: `SETUP.md`
- **README**: `README.md`
- **Launch Plan**: See `/docs/` folder
- **Support**: Open an issue on GitHub

---

## Help

**Stuck? Need help?**

1. Check `SETUP.md` for detailed instructions
2. Google the error message
3. Ask ChatGPT/Claude for help
4. Open a GitHub issue

---

**You're 5 minutes away from launch. Let's do this! 🚀**

Choose your deployment method above and follow the steps.

See you on the other side!
