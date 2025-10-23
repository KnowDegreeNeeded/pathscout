# Complete GitHub Setup Guide for PathScout

**Total Time: 15 minutes**  
**Cost: $0**  
**Technical Skill Required: Beginner**

---

## 📋 Prerequisites

Before you start, make sure you have:
- [ ] A GitHub account (sign up free at [github.com](https://github.com))
- [ ] This PathScout code downloaded
- [ ] 15 minutes of time

That's it! No coding required.

---

## 🚀 Step-by-Step Deployment

### Step 1: Create GitHub Account (If You Don't Have One)

**Time: 2 minutes**

1. Go to [github.com](https://github.com)
2. Click **"Sign up"**
3. Enter your email, password, username
4. Verify your email
5. Choose the free plan

---

### Step 2: Create New Repository

**Time: 2 minutes**

1. Click the **"+"** in the top right corner
2. Select **"New repository"**
3. Fill out the form:
   ```
   Repository name: pathscout
   Description: Career intelligence platform - discover your next high-income career
   Public: ✓ (required for free GitHub Pages)
   Add README: ✓
   ```
4. Click **"Create repository"**

You now have: `https://github.com/YOUR-USERNAME/pathscout`

---

### Step 3: Upload Files

**Time: 3 minutes**

#### Method A: Web Upload (Easiest)

1. In your new repo, click **"Add file"** → **"Upload files"**
2. Drag and drop these files:
   - `index.html`
   - `dynamic.html` (optional for now)
   - `README.md`
3. Scroll down, add commit message: "Initial PathScout launch"
4. Click **"Commit changes"**

#### Method B: Git Command Line (If You Know Git)

```bash
# Clone your repo
git clone https://github.com/YOUR-USERNAME/pathscout.git
cd pathscout

# Copy PathScout files into this directory
cp /path/to/pathscout-files/* .

# Add and commit
git add .
git commit -m "Initial PathScout launch"
git push origin main
```

---

### Step 4: Enable GitHub Pages

**Time: 2 minutes**

1. In your repo, click **"Settings"** (top menu)
2. In the left sidebar, click **"Pages"**
3. Under "Build and deployment":
   ```
   Source: Deploy from a branch
   Branch: main
   Folder: / (root)
   ```
4. Click **"Save"**
5. Wait 30-60 seconds for deployment

You'll see: ✅ "Your site is live at https://YOUR-USERNAME.github.io/pathscout/"

---

### Step 5: Test Your Site

**Time: 2 minutes**

1. Click the URL GitHub gave you
2. You should see the PathScout landing page
3. Click through the assessment
4. Test on your phone (open the URL on mobile)

**If it doesn't work:**
- Wait another minute (sometimes takes 2-3 minutes)
- Check that `index.html` is in the root directory (not in a subfolder)
- Make sure the repository is set to "Public"

---

### Step 6: Update Your Links

**Time: 2 minutes**

1. Edit `README.md` in GitHub (click the pencil icon)
2. Replace `yourusername` with your actual GitHub username
3. Update the demo link to your actual URL
4. Commit changes

---

### Step 7: Set Up Email Capture

**Time: 5 minutes**

Choose one method:

#### Option A: Google Forms (Recommended for MVP)

1. Go to [forms.google.com](https://forms.google.com)
2. Create new form: "PathScout Email Capture"
3. Add field: "Email address" (required)
4. Click "Send" → Get link
5. In GitHub, edit `index.html`
6. Find the `handleEmailSubmit` function
7. Update it to post to your Google Form

**Pro tip:** Google Forms will collect emails in a spreadsheet automatically.

#### Option B: Formspree (Good for Production)

1. Sign up at [formspree.io](https://formspree.io)
2. Create new form
3. Copy your form endpoint
4. Update `index.html` with your endpoint:

```javascript
const handleEmailSubmit = async (e) => {
    e.preventDefault();
    if (email.includes('@')) {
        await fetch('https://formspree.io/f/YOUR-FORM-ID', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ 
                email: email,
                jobTitle: selectedJob.title,
                timestamp: new Date().toISOString()
            })
        });
        setShowResults(true);
    }
};
```

5. Commit changes
6. Test by entering your email

---

## 🎯 You're Live!

Your PathScout assessment is now:
✅ Live on the internet  
✅ Accessible from any device  
✅ Collecting emails (if you set it up)  
✅ Ready to share  

**Your URL:** `https://YOUR-USERNAME.github.io/pathscout/`

---

## 📢 Next Steps: Share Your Link

### Immediate (Do Now):

**1. Update Your Profiles**
```
LinkedIn headline: "Building PathScout - Career Intelligence Platform"
Twitter/X bio: "Helping people discover high-income careers | pathscout link"
Email signature: "P.S. Check out my new project: [link]"
```

**2. Tell 10 People**
Text/email 10 friends:
```
"Hey! I just launched a free career assessment tool. 
Can you try it and tell me what you think?
https://YOUR-USERNAME.github.io/pathscout

Takes 2 minutes. Even if you like your job, 
I'd really appreciate the feedback!"
```

**3. Post on Social Media**
```
LinkedIn:
"I just launched PathScout - a free tool that shows 
people what higher-paying careers they qualify for.

Example: Retail cashier skills = Medical coder skills
($32K → $52K in 12 weeks of training)

Try it: [link]

Know someone stuck in their career? Share this!"
```

### This Week:

**Day 1:** Launch + tell 10 people (TODAY ✅)  
**Day 2:** Post in 5 Facebook groups  
**Day 3:** Post on Reddit (r/careerchange, r/jobs)  
**Day 4:** Reach out to local workforce orgs  
**Day 5:** Start collecting feedback  

**Goal:** 100 people take the assessment by end of week

---

## 🔧 Common Issues & Fixes

### Issue: Site shows 404 error
**Fix:**
- Make sure `index.html` is in root directory (not in subfolder)
- Wait 2-3 minutes after enabling Pages
- Check repo is Public, not Private

### Issue: Styling looks broken
**Fix:**
- Check browser console for errors (F12)
- Make sure Tailwind CDN is loading
- Try different browser

### Issue: Email capture not working
**Fix:**
- Check console.log (F12 → Console tab)
- Verify form endpoint URL is correct
- Test with your own email first

### Issue: Site works on desktop but not mobile
**Fix:**
- This shouldn't happen with our responsive design
- Check browser console on mobile
- Try different mobile browser

### Issue: Can't edit files
**Fix:**
- Make sure you're logged into GitHub
- Click the pencil icon to edit
- Or clone locally and push changes

---

## 🎨 Quick Customizations

### Change Colors

Edit `index.html`, find the Tailwind config:

```javascript
colors: {
    gold: '#YOUR-COLOR-HERE',
    'gold-light': '#YOUR-LIGHT-COLOR',
    'gold-dark': '#YOUR-DARK-COLOR',
}
```

Use a color picker to find hex codes.

### Change Fonts

Update the Google Fonts link and Tailwind config:

```javascript
fontFamily: {
    'heading': ['Your-Heading-Font', 'sans-serif'],
    'body': ['Your-Body-Font', 'sans-serif'],
}
```

### Add Your Logo

Replace the "✨ PathScout Intelligence" badge:

```html
<div class="inline-block bg-gold text-white px-6 py-2 rounded-full text-sm font-semibold mb-4">
    <img src="your-logo.png" alt="Your Brand" class="h-8">
</div>
```

---

## 📊 Adding Analytics

### Google Analytics (Recommended)

1. Go to [analytics.google.com](https://analytics.google.com)
2. Create new property: "PathScout"
3. Get your measurement ID (G-XXXXXXXXXX)
4. Edit `index.html`, add before `</head>`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

5. Commit changes
6. Check analytics dashboard in 24 hours

### What to Track:

- Page views
- Assessment completions
- Email captures
- Button clicks
- Time on page

---

## 🌐 Custom Domain (Optional)

Want `pathscout.io` instead of `username.github.io/pathscout`?

### Steps:

1. **Buy domain** ($12/year):
   - Namecheap.com
   - Google Domains
   - GoDaddy

2. **Configure DNS** (in domain registrar):
   ```
   Type: CNAME
   Name: www
   Value: YOUR-USERNAME.github.io
   
   Type: A
   Name: @
   Value: 185.199.108.153
   Value: 185.199.109.153
   Value: 185.199.110.153
   Value: 185.199.111.153
   ```

3. **Update GitHub Settings**:
   - Go to repo Settings → Pages
   - Custom domain: `pathscout.io`
   - Check "Enforce HTTPS"
   - Save

4. **Wait 24-48 hours** for DNS propagation

---

## 🔄 Making Updates

### Edit Directly on GitHub:

1. Navigate to the file (e.g., `index.html`)
2. Click the pencil icon (Edit)
3. Make your changes
4. Scroll down, add commit message
5. Click "Commit changes"
6. Wait 30-60 seconds for update to deploy

### Using Git (Local Development):

```bash
# Make changes to files locally
# Then:

git add .
git commit -m "Description of changes"
git push origin main

# Wait 30-60 seconds for deploy
```

---

## 📱 Share Links

Once live, share using these platforms:

**Direct Links:**
- LinkedIn
- Twitter/X
- Facebook
- Instagram (link in bio)
- TikTok (link in bio)

**QR Code:**
Generate a QR code pointing to your site:
- [qr-code-generator.com](https://www.qr-code-generator.com)
- Print on business cards
- Put in presentations

**URL Shortener:**
Create a branded short link:
- bit.ly/try-pathscout
- tinyurl.com/pathscout
- Your own: pathscout.io/try (with custom domain)

---

## ✅ Launch Checklist

Before you share widely:

- [ ] Site loads correctly on desktop
- [ ] Site loads correctly on mobile
- [ ] All job profiles work
- [ ] Career matches display properly
- [ ] Email capture functional (test with your email)
- [ ] Analytics installed (if using)
- [ ] Shared with 10 friends for feedback
- [ ] Fixed any reported issues
- [ ] Social media posts ready
- [ ] First LinkedIn post scheduled

---

## 🎯 Week 1 Goals

**Days 1-2:** Launch + Get first 20 users
- Tell friends
- Post on LinkedIn
- Share in personal network

**Days 3-4:** Expand reach to 50 users
- Post in Facebook groups
- Post on Reddit
- Email connections

**Days 5-7:** Hit 100 users milestone
- Analyze feedback
- Make quick improvements
- Plan next phase

---

## 💡 Pro Tips

1. **Test Everything First**: Use your own email, try all job types
2. **Mobile Matters**: 60%+ of traffic will be mobile
3. **Speed Wins**: The faster someone sees results, the better
4. **Track Everything**: Install analytics from day 1
5. **Iterate Fast**: Fix issues within 24 hours
6. **Engage Users**: Reply to all feedback
7. **Build in Public**: Share your progress on social media

---

## 🆘 Need Help?

**Can't figure something out?**

1. Check [GitHub Issues](https://github.com/YOUR-USERNAME/pathscout/issues)
2. Google the error message
3. Ask ChatGPT/Claude to debug
4. Post in [GitHub Discussions](https://github.com/YOUR-USERNAME/pathscout/discussions)

**Common help resources:**
- GitHub Pages docs: [pages.github.com](https://pages.github.com)
- Tailwind CSS docs: [tailwindcss.com](https://tailwindcss.com)
- React docs: [react.dev](https://react.dev)

---

## 🎉 You Did It!

You now have:
✅ Live career assessment tool  
✅ Professional GitHub portfolio project  
✅ Foundation for PathScout business  
✅ Way to collect emails and validate idea  

**What's next?**

→ Get 100 users this week  
→ Collect feedback  
→ Build dynamic version (Phase 2)  
→ Launch PathScout Premium  
→ Change people's lives  

---

**Now go share your link! 🚀**

Your PathScout journey starts now.
