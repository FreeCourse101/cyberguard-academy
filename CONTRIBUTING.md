# Contributing to CyberGuard Academy

Thank you for your interest in contributing to CyberGuard Academy! We're an open-source, community-driven project dedicated to making cybersecurity education free and accessible to everyone. Every contribution—big or small—helps us achieve that mission.

## 🎯 How You Can Help

### 1. **Write or Improve Lessons** 📝
- Create new lessons on cybersecurity topics
- Improve existing lessons with clearer explanations
- Add practical examples and hands-on exercises
- Include real-world scenarios and case studies

### 2. **Report Bugs & Issues** 🐛
- Found a typo or error? Let us know!
- Spot outdated information? Help us update it
- Identify broken links or resources
- Open an issue with clear details

### 3. **Suggest Features & Improvements** 💡
- Ideas for new course modules
- Suggestions for better UI/UX
- Tools or labs we should include
- Ways to make learning more engaging

### 4. **Create Translations** 🌐
- Help us reach non-English speakers
- Translate lessons into other languages
- Adapt content for different regions

### 5. **Improve Design & Code** 🎨
- Enhance the website design
- Optimize performance
- Add interactive features
- Make the site more accessible

### 6. **Share Resources** 📚
- Recommend quality learning materials
- Share relevant tools and labs
- Contribute industry references
- Link to complementary content

---

## 📋 Getting Started

### Prerequisites
- GitHub account (free)
- Git installed on your computer
- Text editor (VS Code, Sublime, etc.)
- Basic familiarity with Markdown

### Step 1: Fork the Repository
1. Go to [github.com/yourusername/cyberguard-academy](https://github.com/yourusername/cyberguard-academy)
2. Click the **Fork** button in the top-right corner
3. This creates your own copy of the project

### Step 2: Clone Your Fork
```bash
# Replace 'yourgithubname' with your actual GitHub username
git clone https://github.com/yourgithubname/cyberguard-academy.git
cd cyberguard-academy
```

### Step 3: Create a Branch
```bash
# Create a new branch for your changes
git checkout -b add-new-lesson
# or
git checkout -b fix-typos
# or
git checkout -b improve-network-module
```

**Branch naming conventions:**
- `add-[topic-name]` - for new content
- `fix-[issue]` - for bug fixes
- `improve-[module]` - for enhancements
- `translate-[language]` - for translations

### Step 4: Make Your Changes
Edit files, add new content, or make improvements.

### Step 5: Commit Your Changes
```bash
# Stage your changes
git add .

# Commit with a clear message
git commit -m "Add lesson: Introduction to Firewalls"
# or
git commit -m "Fix: Correct encryption algorithm details"
# or
git commit -m "Improve: Add more examples to Network Security module"
```

**Commit message guidelines:**
- Keep it short and descriptive
- Start with a verb: Add, Fix, Update, Improve, etc.
- First line ≤ 50 characters
- Add details in subsequent lines if needed

### Step 6: Push to Your Fork
```bash
git push origin add-new-lesson
```

### Step 7: Create a Pull Request
1. Go to your fork on GitHub
2. Click **Compare & pull request**
3. Write a clear title and description
4. Click **Create pull request**

---

## ✍️ Creating a New Lesson

### Lesson Template
Create a new file in `courses/[module-number]-[module-name]/lesson-[number].md`:

```markdown
# Lesson Title

## 🎯 Learning Objectives
By the end of this lesson, you will be able to:
- Objective 1
- Objective 2
- Objective 3

## 📖 Introduction
Start with an engaging introduction that explains why this topic matters in cybersecurity.

## 🔍 Core Concepts

### Concept 1
Detailed explanation with examples...

### Concept 2
Detailed explanation with examples...

### Concept 3
Detailed explanation with examples...

## 🛠️ Hands-On Practice

### Activity 1: [Activity Name]
Instructions for a practical activity...

```bash
# Include code examples when relevant
example_command
```

### Activity 2: [Activity Name]
More hands-on exercises...

## ⚠️ Common Mistakes
- Mistake 1: Explanation of why this is wrong
- Mistake 2: How to avoid this pitfall
- Mistake 3: Best practices instead

## 📚 Key Takeaways
- Takeaway 1
- Takeaway 2
- Takeaway 3

## 🔗 Resources & Further Reading
- [Resource Name](link) - Brief description
- [Tool Name](link) - What it does
- [Article](link) - Key concepts

## ✅ Checklist Before Submitting
- [ ] Proofread for typos
- [ ] Include practical examples
- [ ] Add relevant links
- [ ] Test any code snippets
- [ ] Verify images load correctly
```

### Lesson Guidelines
- **Audience:** Beginners to intermediate learners
- **Length:** 2,000-4,000 words per lesson
- **Format:** Clear sections, bullet points, code blocks
- **Tone:** Friendly, encouraging, professional
- **Examples:** Real-world scenarios and practical applications
- **Accuracy:** Verify facts with credible sources
- **Images:** Use clear diagrams and screenshots (600px width)
- **Links:** No broken links, cite authoritative sources

---

## 🐛 Reporting Issues

### Before Opening an Issue
1. Check if it's already reported (search issues)
2. Make sure you're using the latest version
3. Try to narrow down the problem

### How to Report
Click **Issues** → **New issue** and include:

```markdown
## Description
Brief description of the issue...

## Location
- Module: [e.g., Network Security]
- Lesson: [e.g., Lesson 3: Firewalls]
- Section: [e.g., Common Mistakes]

## Current Behavior
What's currently happening?

## Expected Behavior
What should happen instead?

## Screenshots (if applicable)
[Paste screenshots here]

## Environment
- Browser/Device: [e.g., Chrome on Windows 10]
- When did you notice: [e.g., Today]

## Suggested Fix
(Optional) How might this be fixed?
```

---

## 📝 Pull Request Guidelines

### Your PR Title Should Be:
- Clear and descriptive: `Add lesson: Authentication Mechanisms`
- Include what was changed: `Fix: Update deprecated encryption examples`
- Reference issues: `Fix: #42 - Correct firewall terminology`

### Your PR Description Should Include:
```markdown
## What does this PR do?
Brief explanation of changes...

## Why?
Why is this change needed?

## Type of Change
- [ ] New lesson
- [ ] Bug fix
- [ ] Enhancement
- [ ] Documentation
- [ ] Translation

## Checklist
- [ ] I've read CONTRIBUTING.md
- [ ] I've tested my changes
- [ ] I've proofread for typos
- [ ] My code follows the style guide
- [ ] I've added necessary comments
- [ ] My changes don't break existing content

## Screenshots (if applicable)
[Paste here]

## Related Issues
Fixes #[issue number]
```

---

## 📖 Style Guide

### Writing Style
- **Tone:** Professional but friendly
- **Voice:** Active voice preferred
- **Clarity:** Use simple language, explain jargon
- **Consistency:** Follow existing terminology
- **Length:** Mix short and long sentences for readability

### Formatting
```markdown
# Main Heading (for new sections)

## Subheading (for topics within a section)

### Sub-subheading (for specific concepts)

**Bold** for emphasis
*Italic* for terms being defined
`code` for technical terms and commands

> Blockquotes for important notes

- Bullet points for lists
- Keep items concise
- Use parallel structure
```

### Code Examples
```markdown
\`\`\`python
# Include language identifier
def example_function():
    return True
\`\`\`

\`\`\`bash
# Bash examples for command-line
sudo apt-get install package
\`\`\`
```

### Diagrams
- Use ASCII art for simple diagrams
- Link to external images for complex diagrams
- Example format: PNG, SVG, or JPG (max 1MB)

---

## 🎓 Content Standards

### Accuracy
- ✅ Verify facts from credible sources
- ✅ Include citations for complex claims
- ✅ Test code examples
- ✅ Update outdated information

### Completeness
- ✅ Cover prerequisites
- ✅ Include practical exercises
- ✅ Explain the "why" not just "how"
- ✅ Connect to real-world scenarios

### Accessibility
- ✅ Use clear headers for structure
- ✅ Include alt text for images
- ✅ Avoid walls of text (break into sections)
- ✅ Use examples that relate to diverse audiences

### Engagement
- ✅ Start with interesting context
- ✅ Include hands-on activities
- ✅ Highlight key takeaways
- ✅ Encourage further learning

---

## 🔍 Review Process

Your PR will be reviewed by our maintainers. We may:
- Ask for clarifications
- Suggest improvements
- Request changes
- Approve and merge

### What We Look For
- ✅ Accuracy of content
- ✅ Clarity and readability
- ✅ Adherence to style guide
- ✅ Appropriate scope of changes
- ✅ No conflicts with existing content
- ✅ Inclusion of examples/exercises

---

## 🏆 Recognition

We love recognizing our contributors! When your PR is merged:
- Your name appears in our contributors list
- You'll get a shout-out on social media
- Significant contributions may earn special badges
- Top contributors get featured on our website

---

## ❓ Questions?

### Getting Help
- **General questions:** Open a Discussion
- **Technical help:** Check existing Issues
- **Need guidance:** Comment on an Issue/PR
- **Email:** hello@cyberguardacademy.com
- **Discord:** Join our community server

### Code of Conduct

We're committed to providing a welcoming and inclusive environment. Please:
- ✅ Be respectful and kind
- ✅ Welcome different perspectives
- ✅ Give constructive feedback
- ✅ Help others learn
- ❌ No harassment, discrimination, or hate speech

---

## 📚 Additional Resources

- [GitHub Guides](https://guides.github.com/) - Learn Git basics
- [Markdown Guide](https://www.markdownguide.org/) - Markdown syntax
- [Writing Great Documentation](https://developers.google.com/tech-writing) - Google's tech writing guide
- [OWASP Content Guidelines](https://owasp.org) - Security content best practices

---

## 🚀 Let's Build Something Great Together!

Thank you for being part of CyberGuard Academy. Your contributions help make cybersecurity education accessible to everyone, everywhere.

Happy contributing! 🎉

---

**First time contributing?** Don't worry! Start with:
- ✅ Fixing a typo
- ✅ Improving existing content
- ✅ Reporting a bug
- ✅ Suggesting an improvement

No contribution is too small! 💪