# PathScout - Career Intelligence Platform

**Discover your next high-income career in 14 days.**

PathScout shows people how their current skills translate to higher-paying careers they didn't know they qualified for.

🚀 **[Try the Live Demo](https://yourusername.github.io/pathscout)** (Update after deployment)

---

## 🎯 What PathScout Does

- **Skills Assessment**: Analyzes transferable skills from current job
- **Career Matching**: Shows 3-6 career opportunities with 60%+ skill match
- **Salary Projections**: Real salary increases ($10K-$30K+)
- **Training Paths**: Exact roadmap to qualification (0-12 weeks)
- **Lead Capture**: Builds email list for PathScout Premium

---

## 📊 Results

**Example Matches:**
- Retail Cashier → Medical Coder ($32K → $52K, +63%)
- Restaurant Server → Sales Development Rep ($28K → $55K, +96%)
- Military Veteran → Project Manager ($42K → $75K, +79%)
- Stay-at-Home Parent → Operations Coordinator ($0 → $50K)

---

## 🚀 Quick Start (5 Minutes)

### Step 1: Fork This Repository
Click the "Fork" button in the top right

### Step 2: Enable GitHub Pages
1. Go to **Settings** → **Pages**
2. Source: Deploy from branch
3. Branch: `main` / `root`
4. Click **Save**

### Step 3: Access Your Site
Your site will be live at: `https://yourusername.github.io/pathscout`

**That's it!** Your PathScout assessment is now live.

---

## 📧 Email Integration Setup

The app currently logs emails to console. To capture them:

### Option 1: Google Forms (Easiest)
1. Create a Google Form with email field
2. Get the form action URL
3. Update `handleEmailSubmit` function in `index.html`:

```javascript
const handleEmailSubmit = (e) => {
    e.preventDefault();
    // Post to Google Form
    fetch('YOUR_GOOGLE_FORM_ACTION_URL', {
        method: 'POST',
        body: new FormData(e.target)
    });
    setShowResults(true);
};
```

### Option 2: Formspree (Free tier: 50 emails/month)
1. Sign up at [formspree.io](https://formspree.io)
2. Create a form, get your endpoint
3. Update email handler:

```javascript
fetch('https://formspree.io/f/YOUR_FORM_ID', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ email: email })
}).then(() => setShowResults(true));
```

### Option 3: Netlify Forms (If hosting on Netlify)
1. Add `netlify` attribute to form:
```html
<form netlify>
```
2. Emails appear in Netlify dashboard

### Option 4: Your Own Backend
Point to your API endpoint:
```javascript
fetch('https://your-api.com/capture-email', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ 
        email: email,
        jobTitle: selectedJob.title,
        timestamp: new Date()
    })
});
```

---

## 🎨 Customization

### Update Branding
Edit `index.html` - search for these sections:

**Colors:**
```javascript
colors: {
    gold: '#D4AF37',        // Your primary color
    'gold-light': '#F4E5B8', // Light accent
    'gold-dark': '#B8941F',  // Dark accent
}
```

**Fonts:**
```javascript
fontFamily: {
    'heading': ['Montserrat', 'sans-serif'],
    'body': ['Lato', 'sans-serif'],
}
```

**Company Name:**
Search and replace "PathScout" with your brand name

### Add More Job Profiles
In `JOB_DATABASE` object, add new entries:
```javascript
'your-job-key': {
    title: 'Your Job Title',
    currentSalary: 35000,
    skills: {
        'skill-name': 4, // 1-5 rating
        // ... more skills
    },
    careerPaths: [
        // ... career matches
    ]
}
```

### Add More Career Paths
In each job profile's `careerPaths` array:
```javascript
{
    title: 'Career Title',
    salary: 50000,
    match: 75,
    readyNow: false,
    trainingWeeks: 8,
    trainingCost: 500,
    // ... more details
}
```

---

## 📈 Analytics Setup

### Google Analytics
Add before closing `</head>` tag:

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### Track Events
Add event tracking to key actions:
```javascript
// When user completes assessment
gtag('event', 'assessment_complete', {
    'job_title': selectedJob.title
});

// When user enters email
gtag('event', 'email_captured', {
    'email': email
});
```

---

## 🔧 Technical Stack

- **Frontend**: React 18 (via CDN)
- **Styling**: Tailwind CSS (via CDN)
- **Hosting**: GitHub Pages (free)
- **No Build Step**: Runs directly in browser
- **No Backend Required**: Pure client-side (until you add email integration)

---

## 📁 Project Structure

```
pathscout/
├── index.html          # Main skills assessment app (static version)
├── dynamic.html        # Advanced 4-step assessment (Phase 2)
├── README.md          # This file
├── LICENSE            # MIT License
└── docs/
    ├── SETUP.md       # Detailed setup instructions
    ├── MARKETING.md   # Marketing strategies
    └── ROADMAP.md     # Product roadmap
```

---

## 🚀 Deployment Options

### GitHub Pages (Current - Free)
✅ Already set up  
✅ Free hosting  
✅ Automatic deployments  
❌ No server-side code  

### Netlify (Recommended for production)
✅ Free tier (100GB bandwidth)  
✅ Custom domain support  
✅ Form handling built-in  
✅ Easy deployment from GitHub  

**Deploy to Netlify:**
1. Sign up at [netlify.com](https://netlify.com)
2. Click "Add new site" → "Import from GitHub"
3. Select this repo
4. Click "Deploy"

### Vercel (Alternative)
Similar to Netlify, great performance

---

## 💰 Monetization Path

### Phase 1: Free Assessment (Current)
- Build email list
- Validate concept
- Get feedback

### Phase 2: PathScout Premium ($47/month)
- Complete career matches (10+)
- Training roadmaps
- Job board access
- Resume templates
- Weekly coaching

### Phase 3: Employer Network ($500-2K/month)
- Post jobs
- Access matched candidates
- Reduce hiring costs

### Phase 4: Enterprise (KDN Platform)
- White-labeled for workforce orgs
- API access
- Custom reporting
- $2K-$10K/month contracts

---

## 📊 Success Metrics

### Week 1 Goals:
- [ ] 100 assessments completed
- [ ] 50 email captures
- [ ] 5+ pieces of feedback

### Month 1 Goals:
- [ ] 500 assessments
- [ ] 250 emails
- [ ] 10 paying customers ($470 MRR)

### Month 3 Goals:
- [ ] 2,000 assessments
- [ ] 1,000 emails
- [ ] 50 paying customers ($2,350 MRR)

---

## 🛠️ Roadmap

- [x] Static skills assessment
- [x] Email capture
- [x] 4 job profiles with career matches
- [ ] Dynamic assessment (4-step questionnaire)
- [ ] Expand to 25+ job profiles
- [ ] Payment integration (Stripe)
- [ ] User accounts/dashboard
- [ ] Job board
- [ ] Employer portal
- [ ] Mobile app

---

## 🤝 Contributing

Want to add more job profiles or career paths? PRs welcome!

1. Fork the repo
2. Add your job profile to `JOB_DATABASE`
3. Test thoroughly
4. Submit PR with description

---

## 📄 License

MIT License - feel free to use this for your own projects!

---

## 💬 Support

Questions? Issues? Feedback?

- **Email**: your-email@example.com
- **Issues**: [GitHub Issues](https://github.com/yourusername/pathscout/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/pathscout/discussions)

---

## 🎉 Credits

Built with:
- React
- Tailwind CSS
- Love for helping people find better careers

---

**Ready to help people discover their next career?**

[⭐ Star this repo](https://github.com/yourusername/pathscout) | [🐛 Report a bug](https://github.com/yourusername/pathscout/issues) | [💡 Request a feature](https://github.com/yourusername/pathscout/issues)

---

*PathScout - Because everyone deserves to know what they're capable of.*
