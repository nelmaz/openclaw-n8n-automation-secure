---
name: Pull Request Template
about: Propose changes to N8N Automation Secure
title: '[TYPE] Brief description'
labels: ''
assignees: ''

---

## 📋 Type of Change

- [ ] Bug fix
- [ ] Security improvement
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement
- [ ] Refactoring
- [ ] Breaking change

## 🔐 Security Analysis

**CRITICAL:** All changes must include security analysis.

### What Security Implications Does This Change Have?

<!-- Describe security impact -->

### What Validations Are Added/Updated?

<!-- List input validations, sanitizations, checks -->

### What Is Logged for Audit?

<!-- Describe audit logging changes -->

### Does This Change Any Security Defaults?

<!-- If yes, explain why and include risk assessment -->

## 📝 Description

<!-- Clear description of what you're changing and why -->

## 🔄 Related Issues

<!-- Closes #123 -->
<!-- Fixes #456 -->
<!-- Related to #789 -->

## ✅ Testing

### How Did You Test This?

<!-- Describe testing approach -->

### Test Cases Covered

- [ ] Security tests (credential handling, validation, sanitization)
- [ ] Functional tests (core functionality)
- [ ] Edge cases (invalid inputs, failures)
- [ ] Permission tests (each permission level)
- [ ] Audit tests (logs created correctly)

### Test Results

<!-- Paste test output or describe results -->

## 📚 Documentation Changes

- [ ] SKILL.md updated
- [ ] README.md updated (if user-visible)
- [ ] security.md updated (if security changes)
- [ ] Changelog updated
- [ ] Examples added/updated

## 🚨 Breaking Changes

<!-- Describe any breaking changes and migration path -->

## 📦 Checklist

- [ ] Code follows project style
- [ ] Security analysis completed
- [ ] Self-review completed
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No hardcoded credentials
- [ ] No unsafe functions (eval, etc.)
- [ ] Input validation added
- [ ] Audit logging updated
- [ ] Permissions respected
- [ ] HTTPS enforced
- [ ] Confirmation required for dangerous ops

## 🎯 Additional Context

<!-- Any additional context, screenshots, or links -->
