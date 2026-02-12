# Contributing to DataHub Pro

First off, thank you for considering contributing to DataHub Pro! 🎉

It's people like you that make DataHub Pro such a great tool for the Data Science community.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Getting Started](#getting-started)
- [Pull Request Process](#pull-request-process)
- [Style Guidelines](#style-guidelines)
- [Community](#community)

## 📜 Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code.

**Our Standards:**
- ✅ Be respectful and inclusive
- ✅ Welcome newcomers and help them learn
- ✅ Focus on what's best for the community
- ✅ Show empathy towards others
- ❌ No harassment, trolling, or insulting comments
- ❌ No spam or self-promotion without permission

## 🤝 How Can I Contribute?

### 🐛 Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates.

**When reporting bugs, include:**
- Clear, descriptive title
- Steps to reproduce the issue
- Expected vs actual behavior
- Screenshots (if applicable)
- Your Notion version
- Any error messages

**Example:**
```
Title: "Skills Tracker database properties not importing correctly"

Description:
When importing the template, the Skills Tracker database is missing 
the "Target Level" property.

Steps to reproduce:
1. Download DataHub_Pro_OpenSource.md
2. Import to Notion via /import
3. Navigate to Skills Tracker database
4. Check database properties

Expected: All properties from template should be present
Actual: "Target Level" property is missing

Environment: Notion Web App, Chrome 120, Windows 11
```

### 💡 Suggesting Enhancements

We love new ideas! Before suggesting, check if it already exists in issues or discussions.

**Enhancement suggestions should include:**
- Clear use case (why is this needed?)
- Detailed description of the feature
- Examples of how it would work
- Potential alternatives you've considered

**Example:**
```
Title: "Add 'Technologies Used' filter view to Projects Database"

Use Case: 
As a data analyst, I want to quickly find all projects where I used 
specific technologies (e.g., all Python projects) to showcase my 
experience with that tool.

Description:
Add a pre-configured Gallery view to Projects Database that groups 
projects by "Tools Used" tag, making it easy to filter by technology.

Benefits:
- Faster project discovery
- Better portfolio organization
- Helps identify technology expertise

Alternatives Considered:
- Manual filtering (current state) - time consuming
- Custom view per user - duplicative work
```

### 📝 Contributing Templates

Have a great template or view to share?

**What we accept:**
- New database views (Board, Calendar, Gallery)
- Custom templates for Projects, Analysis Log, etc.
- Workflow automation scripts
- Integration examples (API, webhooks)

**Submission requirements:**
- Include screenshots
- Provide clear use case
- Document setup steps
- Ensure it works in both web and mobile

### 🎨 Improving Documentation

Documentation improvements are always welcome!

**Areas to contribute:**
- Fix typos or unclear instructions
- Add missing information
- Create tutorials or guides
- Translate to other languages
- Add more code examples

### 💻 Code Contributions

For code contributions (automation scripts, integrations):

**What we're looking for:**
- Python scripts for Notion API
- Automation examples
- Integration with other tools (Google Sheets, GitHub, etc.)
- Data export/import utilities

**Requirements:**
- Well-commented code
- Error handling
- Basic tests
- Documentation/README

## 🚀 Getting Started

### Fork the Repository

1. Click the "Fork" button in the top right
2. Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/datahub-pro-opensource.git
   cd datahub-pro-opensource
   ```

### Set Up Development Environment

1. Test the template in Notion:
   - Import `templates/DataHub_Pro_OpenSource.md`
   - Verify all databases work correctly
   - Test all views and filters

2. Make your changes in a new branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```

### Testing Your Changes

Before submitting:

- [ ] Import template in Notion and verify it works
- [ ] Check all database relations are intact
- [ ] Test on both web and mobile Notion
- [ ] Update documentation if needed
- [ ] Run through the checklist in your PR template

## 🔄 Pull Request Process

### Before Submitting

1. **Update relevant documentation**
   - README.md if adding features
   - CHANGELOG.md with your changes
   - Any affected markdown files

2. **Follow style guidelines** (see below)

3. **Test thoroughly** in Notion

4. **Commit with clear messages**:
   ```bash
   git commit -m "Add: New calendar view for project deadlines"
   git commit -m "Fix: Skills Tracker import issue with Target Level property"
   git commit -m "Docs: Add tutorial for custom automation"
   ```

### Submitting the PR

1. Push to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```

2. Create Pull Request on GitHub

3. Fill out the PR template completely:
   ```markdown
   ## Description
   Brief description of changes
   
   ## Type of Change
   - [ ] Bug fix
   - [ ] New feature
   - [ ] Documentation update
   - [ ] Template enhancement
   
   ## Testing
   - [ ] Tested in Notion Web
   - [ ] Tested in Notion Mobile
   - [ ] All database relations work
   - [ ] Documentation updated
   
   ## Screenshots
   (if applicable)
   
   ## Related Issues
   Closes #123
   ```

4. Wait for review (we try to respond within 48 hours)

5. Address any feedback

6. Once approved, we'll merge! 🎉

## 📏 Style Guidelines

### Markdown Files

```markdown
# Use H1 for main title only
## H2 for major sections
### H3 for subsections

- Use bullet points for lists
- Keep line length reasonable (80-100 chars when possible)
- Use emojis sparingly but consistently
- Include blank lines between sections

**Bold** for emphasis
*Italics* for minor emphasis
`Code` for technical terms
```

### Notion Template Structure

**Database naming:**
- Use clear, descriptive names
- Capitalize first letter of each word
- Example: "Projects Database" not "projects_db"

**Property naming:**
- Clear and concise
- Use Title Case
- Example: "Start Date" not "start_date" or "STARTDATE"

**View naming:**
- Descriptive of purpose
- Use emojis for visual distinction
- Example: "📅 Timeline View" not "view2"

**Documentation:**
- Include property descriptions
- Document formulas clearly
- Provide examples where helpful

### Code Style (for scripts)

**Python:**
```python
# Follow PEP 8
# Use descriptive variable names
# Include docstrings
# Handle errors gracefully

def function_name(param1, param2):
    """
    Brief description of what this does.
    
    Args:
        param1: Description
        param2: Description
    
    Returns:
        Description of return value
    """
    try:
        # Your code here
        pass
    except Exception as e:
        print(f"Error: {e}")
        return None
```

**JavaScript:**
```javascript
// Use camelCase
// Comment complex logic
// Use const/let (not var)

const functionName = (param1, param2) => {
  // Your code here
};
```

## 👥 Community

### Ways to Get Involved

**GitHub:**
- ⭐ Star the repository
- 👁️ Watch for updates
- 🍴 Fork and experiment
- 💬 Join Discussions
- 🐛 Report issues
- 🔀 Submit PRs

**Social Media:**
- Share your setup (#DataHubPro)
- Write blog posts or tutorials
- Create video walkthroughs
- Recommend to colleagues

### Recognition

Contributors will be:
- Listed in CONTRIBUTORS.md
- Mentioned in release notes
- Credited in relevant documentation
- Given shoutouts on social media

**Contributor Levels:**
- 🌟 **New Contributor**: First PR merged
- 🔥 **Regular Contributor**: 3+ PRs merged
- 💎 **Core Contributor**: Significant feature additions
- 👑 **Maintainer**: Trusted community member with write access

## ❓ Questions?

Don't hesitate to ask! We're here to help.

- 💬 [GitHub Discussions](https://github.com/yourusername/datahub-pro/discussions)
- 📧 Email: contribute@datahubpro.com
- 🐦 Twitter: @DataHubPro

## 🎯 Good First Issues

New to open source? Look for issues labeled:
- `good first issue` - Perfect for newcomers
- `documentation` - No coding required
- `help wanted` - We need assistance
- `beginner friendly` - Great starting point

## 📚 Resources

**Learning Resources:**
- [GitHub Flow Guide](https://guides.github.com/introduction/flow/)
- [How to Write a Good Commit Message](https://chris.beams.io/posts/git-commit/)
- [Markdown Guide](https://www.markdownguide.org/)
- [Notion API Documentation](https://developers.notion.com/)

**Tools:**
- [Notion Web Clipper](https://www.notion.so/web-clipper)
- [Notion Mobile App](https://www.notion.so/mobile)
- [GitHub Desktop](https://desktop.github.com/)

## 🙏 Thank You!

Your contributions make DataHub Pro better for everyone in the Data Science community.

Every bug report, feature suggestion, and line of code helps!

---

**Happy Contributing!** 🚀

*Last Updated: February 12, 2026*
