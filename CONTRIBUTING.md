# Contributing to PathScout

First off, thank you for considering contributing to PathScout! 

## How Can I Contribute?

### Adding New Job Profiles

The most valuable contributions are new job profiles and career paths.

**What we need:**
- Current job titles (especially underserved populations)
- Accurate salary data for your region
- Realistic career transitions
- Training paths and costs

**How to add a job profile:**

1. Fork the repository
2. Edit `index.html`
3. Find the `JOB_DATABASE` object
4. Add your new profile following this template:

```javascript
'your-job-key': {
    title: 'Job Title',
    currentSalary: 35000,
    skills: {
        'skill-name': 4,  // Rate 1-5
        'another-skill': 3,
        // Add 6-8 relevant skills
    },
    careerPaths: [
        {
            title: 'Target Career',
            salary: 50000,
            match: 75,
            readyNow: false,
            trainingWeeks: 8,
            trainingCost: 500,
            salaryIncrease: 15000,
            percentIncrease: 43,
            matchedSkills: ['skill1', 'skill2'],
            missingSkills: ['skill3', 'skill4'],
            description: 'Brief description',
            nextStep: 'Recommended training',
            icon: '💼'
        },
        // Add 3-4 career paths
    ]
}
```

5. Test your changes locally
6. Submit a Pull Request with:
   - Description of the job
   - Why this profile is needed
   - Source for salary data

### Reporting Bugs

Found something broken? Please open an issue with:
- What you expected to happen
- What actually happened
- Steps to reproduce
- Screenshots if relevant
- Browser and device info

### Suggesting Features

Have an idea? Open an issue with:
- Problem you're trying to solve
- Your proposed solution
- Why this would help users
- Any examples from other tools

### Improving Documentation

See a typo? Instructions unclear? 
- Edit the relevant .md file
- Submit a PR
- We'll review quickly

## Code Style

Keep it simple:
- Follow existing code patterns
- Add comments for complex logic
- Test on mobile and desktop
- Keep it accessible (screen readers, etc.)

## Community Guidelines

- Be respectful and inclusive
- Assume good intentions
- Help newcomers
- Give constructive feedback
- Focus on the mission: helping people find better careers

## Questions?

Open a Discussion or email: your-email@example.com

## Recognition

All contributors will be:
- Listed in CONTRIBUTORS.md
- Thanked in release notes
- Part of something meaningful

Thank you for helping people discover better careers! 🚀
