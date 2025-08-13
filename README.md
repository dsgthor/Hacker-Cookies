# 🍪 HackerCookies

<div align="center">

![HackerCookies Logo](assets/logo.png)

**A powerful, terminal-inspired Firefox cookie editor for power users**

[![Firefox](https://img.shields.io/badge/Firefox-Compatible-orange?logo=firefox)](https://www.mozilla.org/firefox/)
[![Version](https://img.shields.io/badge/version-v1.0.0-green)](https://github.com/yourusername/hackercookies/releases)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)

[Features](#features) • [Installation](#installation) • [Usage](#usage) • [Contributing](#contributing) • [Screenshots](#screenshots)

</div>

## 🚀 Overview

HackerCookies transforms Firefox's cookie management with a sleek, terminal-inspired interface. Built for developers, security researchers, and power users who demand precise control over their browser cookies with a professional dark theme that's easy on the eyes during long coding sessions.

## ✨ Features

### 🎨 **Terminal-Inspired Interface**
- Pure black background with Matrix green text
- Command-line aesthetic for professional workflows
- Minimal, distraction-free design

### 🛠️ **Complete Cookie Management**
- ✅ Create, edit, and delete cookies with precision
- ✅ View all cookie properties (secure, httpOnly, sameSite, etc.)
- ✅ Real-time cookie validation and error handling
- ✅ Support for all cookie attributes and flags

### 🔍 **Advanced Search & Filtering**
- Lightning-fast search through names, values, and domains
- Filter cookies by security flags
- Sort by expiration date, creation time, or alphabetically

### ⚡ **Bulk Operations**
- Delete all cookies for a domain instantly
- Bulk export/import functionality
- Mass cookie modification tools

### 💾 **Import/Export System**
- Export cookies to JSON format for backup
- Import cookies from JSON files
- Cross-browser cookie migration support

### 🔒 **Security Features**
- Visual indicators for secure and httpOnly cookies
- Domain validation and security warnings
- Safe cookie manipulation with confirmation dialogs

## 🖼️ Screenshots

<div align="center">

### Main Interface
![Main Interface](assets/screenshot-main.png)

### Cookie Editor
![Cookie Editor](assets/screenshot-editor.png)

### Search & Filter
![Search Feature](assets/screenshot-search.png)

</div>

## 📦 Installation

### Method 1: Firefox Add-ons Store (Recommended)
*Coming Soon - Currently under review*

### Method 2: Manual Installation (Developer Mode)

1. **Download the Extension**
   ```bash
   git clone https://github.com/yourusername/hackercookies.git
   cd hackercookies
   ```

2. **Load in Firefox**
   - Open Firefox and navigate to `about:debugging`
   - Click "This Firefox" in the left sidebar
   - Click "Load Temporary Add-on..."
   - Select the `manifest.json` file from the downloaded folder

3. **Verify Installation**
   - Look for the HackerCookies icon in your toolbar
   - The extension will show a badge with the current cookie count

## 🎯 Usage

### Basic Operations

1. **Access the Extension**
   - Click the HackerCookies icon in your Firefox toolbar
   - The popup will display cookies for the current domain

2. **View Cookies**
   - All cookies are displayed in a clean table format
   - Security flags are highlighted with visual indicators

3. **Search Cookies**
   - Use the search bar to filter by name, value, or domain
   - Search is case-insensitive and updates in real-time

4. **Edit a Cookie**
   - Click the edit button (✎) next to any cookie
   - Modify any attribute in the detailed editor modal
   - Click "Save" to apply changes

5. **Delete Cookies**
   - Single cookie: Click the delete button (×)
   - All domain cookies: Click "Delete All" button
   - Confirmation dialog prevents accidental deletions

6. **Create New Cookies**
   - Click "Add Cookie" button
   - Fill in all required fields
   - Set security flags as needed

### Advanced Features

#### Import/Export Workflow
```javascript
// Export format example
{
  "domain": "example.com",
  "cookies": [
    {
      "name": "session_id",
      "value": "abc123",
      "domain": "example.com",
      "path": "/",
      "secure": true,
      "httpOnly": true,
      "sameSite": "strict"
    }
  ]
}
```

#### Keyboard Shortcuts
- `Ctrl+F` - Focus search bar
- `Escape` - Close modal or clear search
- `Enter` - Save current cookie edit

## 🛠️ Technical Details

### Architecture
- **Manifest Version**: 2 (Maximum Firefox compatibility)
- **Popup Interface**: Responsive design with CSS Grid
- **Background Script**: Handles cookie operations and permissions
- **Content Security**: No external dependencies or CDNs

### Permissions Required
```json
{
  "permissions": [
    "cookies",
    "tabs",
    "activeTab",
    "<all_urls>"
  ]
}
```

### Browser Support
- Firefox 57+ (Quantum and later)
- Full support for WebExtensions API
- Optimized for Firefox Developer Edition

## 🎨 Customization

The extension uses CSS custom properties for easy theming:

```css
:root {
  --bg-primary: #000000;
  --text-primary: #00ff00;
  --accent-danger: #ff0000;
  --accent-warning: #ffff00;
  --border-color: #333333;
}
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Quick Start for Contributors
```bash
git clone https://github.com/yourusername/hackercookies.git
cd hackercookies
# Make your changes
# Test in Firefox developer mode
# Submit a pull request
```

### Development Setup
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly in Firefox
5. Submit a pull request

## 🐛 Issue Reporting

Found a bug? Please check our [Issue Tracker](https://github.com/yourusername/hackercookies/issues) and create a new issue if it hasn't been reported.

Include:
- Firefox version
- Operating system
- Steps to reproduce
- Expected vs actual behavior

## 📋 Changelog

See [CHANGELOG.md](CHANGELOG.md) for detailed version history.

## 🔒 Security

For security concerns or responsible disclosure, please see [SECURITY.md](SECURITY.md).

## 🙏 Acknowledgments

- Inspired by terminal interfaces and hacker aesthetics
- Built with love for the Firefox and developer communities
- Special thanks to all contributors and testers

## 📞 Support

- 📖 [Documentation](https://github.com/yourusername/hackercookies/wiki)
- 🐛 [Bug Reports](https://github.com/yourusername/hackercookies/issues)
- 💬 [Discussions](https://github.com/yourusername/hackercookies/discussions)
- 📧 [Email Support](mailto:support@hackercookies.dev)

---

<div align="center">

**Made with ❤️ for Firefox power users**

[⭐ Star this project](https://github.com/yourusername/hackercookies) if you find it useful!

</div>