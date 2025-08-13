# Pull Request Template

Create a `.github/pull_request_template.md` file in your repository:

```markdown
# Pull Request

## 📋 Description
<!-- Provide a brief description of the changes in this PR -->


## 🔧 Type of Change
<!-- Mark the relevant option with an "x" -->
- [ ] 🐛 Bug fix (non-breaking change that fixes an issue)
- [ ] ✨ New feature (non-breaking change that adds functionality)
- [ ] 💥 Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] 📚 Documentation update (changes to documentation only)
- [ ] 🎨 Style update (formatting, missing semi-colons, etc; no functional changes)
- [ ] ♻️ Refactoring (no functional changes, but improves code structure)
- [ ] ⚡ Performance improvement
- [ ] 🧪 Test update (adding missing tests or correcting existing tests)
- [ ] 🔧 Build/CI update (changes to build process or CI configuration)

## 🎯 Related Issues
<!-- Link to related issues using keywords like "Fixes #123" or "Closes #456" -->
- Fixes #
- Closes #
- Related to #

## 🧪 Testing
<!-- Describe the testing you've performed -->

### Manual Testing
- [ ] Tested on Firefox (latest stable)
- [ ] Tested on Firefox Developer Edition
- [ ] Tested with various cookie types (session, persistent, secure, etc.)
- [ ] Tested on different domains
- [ ] Tested edge cases and error conditions
- [ ] No console errors or warnings

### Specific Test Cases
<!-- List specific scenarios you tested -->
1. 
2. 
3. 

### Screenshots/GIFs
<!-- Add screenshots or GIFs demonstrating the changes (if applicable) -->
<!-- Before/After comparisons are especially helpful for UI changes -->

| Before | After |
|--------|-------|
| [Screenshot] | [Screenshot] |

## 🔍 Code Quality Checklist
<!-- Mark completed items with an "x" -->

### General
- [ ] Code follows the project's coding standards
- [ ] Self-review of code completed
- [ ] Code is commented where necessary
- [ ] No debugging code left in (console.log, debugger, etc.)
- [ ] No dead or commented-out code

### Security
- [ ] No hardcoded credentials or sensitive data
- [ ] Input validation implemented where needed
- [ ] No security vulnerabilities introduced
- [ ] Permissions handling is appropriate

### Performance
- [ ] No performance regressions
- [ ] Efficient algorithms and data structures used
- [ ] Memory leaks prevented
- [ ] DOM operations optimized

### Browser Compatibility
- [ ] Works with supported Firefox versions (57+)
- [ ] No browser-specific code without fallbacks
- [ ] WebExtensions API used correctly

## 📖 Documentation
<!-- Mark completed items with an "x" -->
- [ ] README.md updated (if needed)
- [ ] CHANGELOG.md updated (if applicable)
- [ ] Code comments added for complex logic
- [ ] API documentation updated (if applicable)
- [ ] User-facing documentation updated

## 🚀 Deployment Considerations
<!-- Any special considerations for deployment -->
- [ ] No breaking changes to existing user data
- [ ] Backwards compatible with existing configurations
- [ ] Migration strategy documented (if needed)
- [ ] No additional permissions required

## 📝 Additional Notes
<!-- Any additional information, concerns, or questions -->


## 🔗 References
<!-- Links to relevant documentation, Stack Overflow posts, etc. -->
- [Mozilla WebExtensions API](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions)
- [Firefox Extension Workshop](https://extensionworkshop.com/)
- 

---

## For Reviewers

### 🔍 Review Checklist
<!-- For maintainers reviewing this PR -->
- [ ] Code quality meets project standards
- [ ] Functionality works as described
- [ ] No security concerns identified
- [ ] Performance impact acceptable
- [ ] Documentation is adequate
- [ ] Tests are sufficient
- [ ] Ready for merge

### 🎯 Focus Areas
<!-- Highlight specific areas that need attention during review -->
- 
- 

### ⚠️ Concerns
<!-- Any specific concerns or areas of uncertainty -->
- 
- 
```

## GitHub Actions Workflow Template

Create a `.github/workflows/ci.yml` file for automated testing:

```yaml
name: CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  validate-extension:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
      
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '18'
        
    - name: Validate manifest.json
      run: |
        # Basic JSON validation
        node -e "JSON.parse(require('fs').readFileSync('manifest.json', 'utf8'))"
        echo "✅ manifest.json is valid JSON"
        
    - name: Check file structure
      run: |
        # Verify required files exist
        required_files=("manifest.json" "popup/popup.html" "popup/popup.css" "popup/popup.js")
        for file in "${required_files[@]}"; do
          if [ ! -f "$file" ]; then
            echo "❌ Missing required file: $file"
            exit 1
          else
            echo "✅ Found: $file"
          fi
        done
        
    - name: Validate HTML
      run: |
        # Basic HTML validation (you can use more sophisticated tools)
        if [ -f "popup/popup.html" ]; then
          # Check for basic HTML structure
          if grep -q "<!DOCTYPE html>" popup/popup.html && \
             grep -q "<html" popup/popup.html && \
             grep -q "</html>" popup/popup.html; then
            echo "✅ HTML structure looks valid"
          else
            echo "❌ HTML structure issues found"
            exit 1
          fi
        fi
        
    - name: Check CSS syntax
      run: |
        # Basic CSS validation
        if [ -f "popup/popup.css" ]; then
          # Check for unclosed braces (simple check)
          open_braces=$(grep -o "{" popup/popup.css | wc -l)
          close_braces=$(grep -o "}" popup/popup.css | wc -l)
          if [ "$open_braces" -eq "$close_braces" ]; then
            echo "✅ CSS braces are balanced"
          else
            echo "❌ CSS syntax error: unbalanced braces"
            exit 1
          fi
        fi
        
    - name: Check JavaScript syntax
      run: |
        # Basic JavaScript validation
        js_files=("popup/popup.js" "background/background.js")
        for file in "${js_files[@]}"; do
          if [ -f "$file" ]; then
            node -c "$file"
            echo "✅ JavaScript syntax valid: $file"
          fi
        done
        
    - name: Lint with ESLint (if config exists)
      run: |
        if [ -f ".eslintrc.json" ] || [ -f ".eslintrc.js" ]; then
          npx eslint popup/popup.js background/background.js
          echo "✅ ESLint passed"
        else
          echo "ℹ️ No ESLint config found, skipping"
        fi
        
    - name: Package extension
      run: |
        # Create a zip file for testing
        zip -r hackercookies.zip . -x "*.git*" "*.github*" "node_modules/*" "*.zip"
        echo "✅ Extension packaged successfully"
        
    - name: Upload artifact
      uses: actions/upload-artifact@v4
      with:
        name: hackercookies-extension
        path: hackercookies.zip
        retention-days: 30

  security-scan:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
      
    - name: Check for hardcoded secrets
      run: |
        # Simple regex patterns for common secrets
        if grep -r -i -E "(api[_-]?key|password|secret|token)" --include="*.js" --include="*.json" .; then
          echo "⚠️ Potential hardcoded credentials found - please review"
          # Don't fail the build, just warn
        else
          echo "✅ No obvious hardcoded credentials found"
        fi
        
    - name: Check permissions
      run: |
        # Verify that permissions in manifest are justified
        node -e "
          const manifest = JSON.parse(require('fs').readFileSync('manifest.json', 'utf8'));
          const permissions = manifest.permissions || [];
          console.log('Permissions requested:', permissions);
          
          // Check for overly broad permissions
          if (permissions.includes('<all_urls>')) {
            console.log('⚠️ Extension requests access to all URLs - ensure this is necessary');
          }
          
          console.log('✅ Permissions check completed');
        "
```

This comprehensive documentation package provides everything needed for a professional open-source project on GitHub, including proper issue templates, pull request guidelines, and automated CI workflows.