# GitHub Issue Templates

Create a `.github/ISSUE_TEMPLATE/` directory in your repository and add these files:

## 1. bug_report.yml
```yaml
name: 🐛 Bug Report
description: Report a bug or unexpected behavior
title: "[BUG] "
labels: ["bug", "needs-triage"]
assignees: []
body:
  - type: markdown
    attributes:
      value: |
        Thanks for taking the time to report a bug! Please fill out the information below to help us understand and reproduce the issue.
        
  - type: textarea
    id: description
    attributes:
      label: Bug Description
      description: A clear and concise description of what the bug is.
      placeholder: Describe what happened and what you expected to happen...
    validations:
      required: true
      
  - type: textarea
    id: reproduction
    attributes:
      label: Steps to Reproduce
      description: Detailed steps to reproduce the behavior
      placeholder: |
        1. Go to '...'
        2. Click on '...'
        3. Scroll down to '...'
        4. See error
    validations:
      required: true
      
  - type: textarea
    id: expected
    attributes:
      label: Expected Behavior
      description: What you expected to happen
      placeholder: Describe the expected behavior...
    validations:
      required: true
      
  - type: textarea
    id: actual
    attributes:
      label: Actual Behavior
      description: What actually happened
      placeholder: Describe what actually happened...
    validations:
      required: true
      
  - type: dropdown
    id: firefox-version
    attributes:
      label: Firefox Version
      description: Which version of Firefox are you using?
      options:
        - Firefox 120+ (Latest)
        - Firefox 115-119
        - Firefox 110-114
        - Firefox 100-109
        - Firefox 90-99
        - Firefox 80-89
        - Other (please specify in additional info)
    validations:
      required: true
      
  - type: dropdown
    id: extension-version
    attributes:
      label: Extension Version
      description: Which version of HackerCookies are you using?
      options:
        - v1.0.0 (Latest)
        - Development/Beta version
        - Other (please specify in additional info)
    validations:
      required: true
      
  - type: dropdown
    id: operating-system
    attributes:
      label: Operating System
      description: Which operating system are you using?
      options:
        - Windows 11
        - Windows 10
        - macOS Ventura (13.x)
        - macOS Monterey (12.x)
        - macOS Big Sur (11.x)
        - Ubuntu 22.04
        - Ubuntu 20.04
        - Other Linux distribution
        - Other (please specify in additional info)
    validations:
      required: true
      
  - type: textarea
    id: console-errors
    attributes:
      label: Console Errors
      description: Any error messages from the browser console (F12 → Console tab)
      placeholder: Paste any error messages here...
      render: shell
      
  - type: textarea
    id: additional-info
    attributes:
      label: Additional Information
      description: Any additional context, screenshots, or information that might be helpful
      placeholder: Add any other context about the problem here...
      
  - type: checkboxes
    id: checklist
    attributes:
      label: Pre-submission Checklist
      description: Please confirm you have completed these steps
      options:
        - label: I have searched for existing issues before creating this one
          required: true
        - label: I am using the latest version of the extension
          required: true
        - label: I have provided detailed steps to reproduce the issue
          required: true
```

## 2. feature_request.yml
```yaml
name: 💡 Feature Request
description: Suggest a new feature or improvement
title: "[FEATURE] "
labels: ["enhancement", "needs-triage"]
assignees: []
body:
  - type: markdown
    attributes:
      value: |
        Thanks for suggesting a new feature! Please provide as much detail as possible to help us understand your request.
        
  - type: textarea
    id: problem
    attributes:
      label: Problem Description
      description: Is your feature request related to a problem? Please describe.
      placeholder: I'm always frustrated when...
    validations:
      required: false
      
  - type: textarea
    id: solution
    attributes:
      label: Proposed Solution
      description: Describe the solution you'd like to see
      placeholder: I would like to see...
    validations:
      required: true
      
  - type: textarea
    id: alternatives
    attributes:
      label: Alternative Solutions
      description: Describe any alternative solutions or features you've considered
      placeholder: I have also considered...
    validations:
      required: false
      
  - type: dropdown
    id: priority
    attributes:
      label: Priority Level
      description: How important is this feature to you?
      options:
        - Low - Nice to have
        - Medium - Would improve my workflow
        - High - Essential for my use case
        - Critical - Blocking my ability to use the extension
    validations:
      required: true
      
  - type: dropdown
    id: complexity
    attributes:
      label: Estimated Complexity
      description: How complex do you think this feature would be to implement?
      options:
        - Simple - Minor UI change or small addition
        - Medium - New functionality but straightforward
        - Complex - Significant new feature or architectural change
        - Unknown - Not sure about the complexity
    validations:
      required: false
      
  - type: textarea
    id: use-case
    attributes:
      label: Use Case
      description: Describe your specific use case for this feature
      placeholder: I would use this feature when...
    validations:
      required: true
      
  - type: textarea
    id: mockup
    attributes:
      label: Mockups or Examples
      description: If applicable, add mockups, screenshots, or examples from other tools
      placeholder: Attach images or describe visual examples...
      
  - type: checkboxes
    id: checklist
    attributes:
      label: Pre-submission Checklist
      description: Please confirm you have completed these steps
      options:
        - label: I have searched for existing feature requests before creating this one
          required: true
        - label: I have provided a clear description of the proposed feature
          required: true
        - label: I have explained my use case for this feature
          required: true
```

## 3. question.yml
```yaml
name: ❓ Question
description: Ask a question about using HackerCookies
title: "[QUESTION] "
labels: ["question", "needs-response"]
assignees: []
body:
  - type: markdown
    attributes:
      value: |
        Have a question about using HackerCookies? We're here to help! Please provide as much context as possible.
        
  - type: textarea
    id: question
    attributes:
      label: Your Question
      description: What would you like to know?
      placeholder: I'm trying to understand how to...
    validations:
      required: true
      
  - type: dropdown
    id: category
    attributes:
      label: Question Category
      description: What category does your question fall under?
      options:
        - General Usage
        - Cookie Management
        - Import/Export
        - Security & Privacy
        - Technical Issues
        - Development & Contributing
        - Other
    validations:
      required: true
      
  - type: textarea
    id: context
    attributes:
      label: Additional Context
      description: Provide any additional context that might be helpful
      placeholder: I'm working with... and trying to achieve...
      
  - type: textarea
    id: attempted
    attributes:
      label: What Have You Tried?
      description: Have you tried anything to solve this yourself?
      placeholder: I have tried... but...
      
  - type: checkboxes
    id: checklist
    attributes:
      label: Pre-submission Checklist
      description: Please confirm you have completed these steps
      options:
        - label: I have searched the documentation and existing issues
          required: true
        - label: I have provided sufficient context for my question
          required: true
```

## 4. security.yml
```yaml
name: 🔒 Security Issue
description: Report a security vulnerability (use this for non-sensitive issues only)
title: "[SECURITY] "
labels: ["security", "needs-immediate-attention"]
assignees: []
body:
  - type: markdown
    attributes:
      value: |
        ⚠️ **IMPORTANT**: Only use this template for non-sensitive security issues that can be discussed publicly.
        
        For sensitive security vulnerabilities, please email security@hackercookies.dev instead.
        
  - type: textarea
    id: vulnerability
    attributes:
      label: Security Issue Description
      description: Describe the security concern (avoid sensitive details)
      placeholder: General description of the security issue...
    validations:
      required: true
      
  - type: dropdown
    id: severity
    attributes:
      label: Estimated Severity
      description: How severe do you think this issue is?
      options:
        - Low - Minor security concern
        - Medium - Moderate security risk
        - High - Significant security vulnerability
        - Critical - Immediate action required
    validations:
      required: true
      
  - type: textarea
    id: impact
    attributes:
      label: Potential Impact
      description: What could happen if this issue is exploited?
      placeholder: This could potentially lead to...
    validations:
      required: true
      
  - type: checkboxes
    id: responsible-disclosure
    attributes:
      label: Responsible Disclosure
      description: Please confirm your understanding
      options:
        - label: I understand this is for non-sensitive security issues only
          required: true
        - label: I have not included sensitive exploit details in this public report
          required: true
        - label: I will follow responsible disclosure practices
          required: true
```

## Instructions for Setup

1. Create the directory structure in your repository:
```
.github/
└── ISSUE_TEMPLATE/
    ├── bug_report.yml
    ├── feature_request.yml
    ├── question.yml
    └── security.yml
```

2. Copy each YAML content into the respective files

3. Customize the assignees, labels, and options as needed for your project

4. Commit and push to your GitHub repository

These templates will automatically appear when users click "New Issue" in your GitHub repository, providing them with structured forms that collect all the necessary information for effective issue triage and resolution.
      