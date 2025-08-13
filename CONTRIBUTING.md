# Contributing to HackerCookies

🎉 Thank you for considering contributing to HackerCookies! This document provides guidelines and information about contributing to this Firefox extension.

## 🤝 How to Contribute

### Reporting Issues

Before creating an issue, please:

1. **Search existing issues** to avoid duplicates
2. **Use the latest version** of the extension
3. **Provide detailed information** using our issue templates

When reporting bugs, include:
- Firefox version and operating system
- Steps to reproduce the issue
- Expected behavior vs actual behavior
- Screenshots or error messages (if applicable)
- Console errors (if any)

### Suggesting Features

We welcome feature suggestions! Please:

1. Check if the feature already exists or is planned
2. Describe the use case and why it would be valuable
3. Consider the scope and complexity of the implementation
4. Be open to discussion and alternative approaches

## 🚀 Development Setup

### Prerequisites

- Firefox Browser (version 57+)
- Git
- Text editor or IDE
- Basic knowledge of JavaScript, HTML, and CSS
- Understanding of WebExtensions API

### Getting Started

1. **Fork the repository**
   ```bash
   git clone https://github.com/yourusername/hackercookies.git
   cd hackercookies
   ```

2. **Load the extension in Firefox**
   - Open Firefox and go to `about:debugging`
   - Click "This Firefox"
   - Click "Load Temporary Add-on"
   - Select `manifest.json` from the project folder

3. **Make your changes**
   - Follow our coding standards (see below)
   - Test your changes thoroughly
   - Ensure no console errors

4. **Test the extension**
   - Test on different websites
   - Verify cookie operations work correctly
   - Check UI responsiveness
   - Test import/export functionality

## 📋 Coding Standards

### JavaScript

- Use modern ES6+ features
- Follow semicolon-less style
- Use meaningful variable and function names
- Add comments for complex logic
- Handle errors gracefully

```javascript
// Good
const getCookiesForDomain = async (domain) => {
  try {
    const cookies = await browser.cookies.getAll({ domain })
    return cookies.filter(cookie => cookie.name !== '')
  } catch (error) {
    console.error('Failed to fetch cookies:', error)
    return []
  }
}

// Avoid
function getCookies(d) {
  // unclear parameter name and no error handling
  return browser.cookies.getAll({domain: d});
}
```

### CSS

- Use CSS custom properties for theming
- Follow mobile-first responsive design
- Maintain the dark hacker theme consistency
- Use meaningful class names

```css
/* Good */
.cookie-table__row--selected {
  background-color: var(--bg-secondary);
  border-left: 2px solid var(--accent-primary);
}

/* Avoid */
.row.sel {
  background: #111;
  border-left: 2px solid green;
}
```

### HTML

- Use semantic HTML elements
- Ensure accessibility with ARIA labels
- Keep markup clean and minimal
- Use data attributes for JavaScript hooks

```html
<!-- Good -->
<button 
  class="cookie-action__delete" 
  data-cookie-name="session_id"
  aria-label="Delete session_id cookie"
  title="Delete this cookie">
  ×
</button>

<!-- Avoid -->
<div class="btn" onclick="deleteCookie()">Delete</div>
```

## 🧪 Testing Guidelines

### Manual Testing Checklist

- [ ] Extension loads without errors
- [ ] Cookie list displays correctly
- [ ] Search functionality works
- [ ] Cookie creation works with all fields
- [ ] Cookie editing preserves all attributes
- [ ] Cookie deletion works (single and bulk)
- [ ] Import/export functionality works
- [ ] Extension works on various domains
- [ ] No console errors or warnings
- [ ] UI remains responsive during operations

### Testing Different Scenarios

1. **Various Cookie Types**
   - Session cookies
   - Persistent cookies
   - Secure cookies
   - HttpOnly cookies
   - SameSite cookies

2. **Different Domains**
   - Standard websites
   - Localhost development
   - Subdomains
   - International domains

3. **Edge Cases**
   - Very long cookie values
   - Special characters in names/values
   - Expired cookies
   - Cookies with unusual paths

## 📝 Pull Request Process

### Before Submitting

1. **Update documentation** if needed
2. **Add/update tests** for new features
3. **Follow commit message conventions** (see below)
4. **Ensure code passes all checks**
5. **Update CHANGELOG.md** if applicable

### Commit Message Format

Use conventional commits format:

```
type(scope): short description

Longer description if needed

Fixes #123
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(cookies): add bulk cookie import functionality

- Support JSON file import
- Validate cookie data before import
- Show progress indicator during import
- Handle duplicate cookies gracefully

Fixes #45
```

```
fix(ui): resolve search bar focus issue on Firefox 89+

The search input was not receiving focus when clicked due to
a change in Firefox's focus handling. Added explicit focus
call in the click handler.

Fixes #67
```

### Pull Request Template

When creating a pull request, use this template:

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Code refactoring

## Testing
- [ ] Manual testing completed
- [ ] Edge cases considered
- [ ] No console errors

## Screenshots (if applicable)
Add screenshots of UI changes

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] CHANGELOG.md updated (if applicable)
```

## 🏗️ Project Structure

```
hackercookies/
├── manifest.json          # Extension manifest
├── popup/
│   ├── popup.html         # Main popup interface
│   ├── popup.css          # Styling
│   └── popup.js           # Popup logic
├── background/
│   └── background.js      # Background script
├── icons/
│   └── *.png             # Extension icons
├── assets/
│   └── screenshots/      # Documentation images
├── docs/
│   └── *.md             # Additional documentation
└── README.md            # Project overview
```

## 🎨 Design Principles

### Theme Consistency
- Maintain the dark hacker aesthetic
- Use Matrix green (#00ff00) for primary text
- Pure black (#000000) for backgrounds
- Red (#ff0000) for dangerous actions
- Yellow (#ffff00) for warnings

### User Experience
- Prioritize speed and efficiency
- Minimize clicks for common operations
- Provide clear feedback for all actions
- Handle errors gracefully with helpful messages
- Maintain responsive design

### Code Quality
- Keep functions small and focused
- Use descriptive names for variables and functions
- Add comments for complex logic
- Handle edge cases and errors
- Write maintainable code

## 🔄 Release Process

1. **Version Bump**: Update version in `manifest.json`
2. **Update Changelog**: Add new version section
3. **Create Release**: Tag and create GitHub release
4. **Firefox Store**: Submit to Mozilla Add-ons if applicable

## 🏷️ Issue Labels

We use these labels to categorize issues:

- `bug` - Something isn't working
- `enhancement` - New feature request
- `documentation` - Documentation improvements
- `good first issue` - Good for newcomers
- `help wanted` - Extra attention needed
- `question` - Further information requested
- `wontfix` - This will not be worked on

## 📞 Getting Help

If you need help with contributing:

1. Check existing documentation
2. Search through past issues and discussions
3. Create a discussion thread
4. Join our community chat (if available)

## 🎖️ Recognition

Contributors are recognized in:
- README.md acknowledgments section
- Release notes
- GitHub contributors page
- Special mentions for significant contributions

## 📜 Code of Conduct

This project adheres to a code of conduct. By participating, you agree to:

- Be respectful and inclusive
- Welcome newcomers and help them learn
- Focus on constructive feedback
- Respect different viewpoints and experiences
- Show empathy toward other community members

---

Thank you for contributing to HackerCookies! 🍪 Your help makes this project better for everyone.