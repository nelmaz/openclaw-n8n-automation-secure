---
name: Security Vulnerability Report
about: Report a security vulnerability (PRIVATE - do not use for general bugs)
title: '[SECURITY] Brief description'
labels: security
assignees: ''

---

## 🚨 IMPORTANT

**This is for SECURITY VULNERABILITIES ONLY.**

For general bugs, use the "Bug Report" template.

**All security reports are treated as confidential.**

## 🔐 Vulnerability Description

<!-- Clear description of the security issue -->

## 📋 Affected Versions

- **Skill Version:** [From _meta.json]
- **N8N Version:** [From your n8n instance]
- **OpenClaw Version:** [From `openclaw --version`]
- **Node Version:** [From `node --version`]

## 🎯 Vulnerability Type

Select all that apply:

- [ ] Credential theft/exposure
- [ ] Unauthorized access
- [ ] Code injection
- [ ] Man-in-the-middle
- [ ] Denial of service
- [ ] Data leakage
- [ ] Privilege escalation
- [ ] Information disclosure
- [ ] Other (specify)

## 📍 Affected Component

- [ ] Credential management
- [ ] Input validation
- [ ] Permission system
- [ ] Audit logging
- [ ] Rate limiting
- [ ] Network communication
- [ ] API integration
- [ ] Other (specify)

## 🔁 Proof of Concept

<!-- Steps to reproduce the vulnerability -->

1. Step 1
2. Step 2
3. Step 3

## 💥 Impact Assessment

### Severity

- [ ] Critical - Immediate risk to all users
- [ ] High - Significant risk to many users
- [ ] Medium - Limited risk or requires user action
- [ ] Low - Minor impact or edge cases

### Impact Description

<!-- Describe the potential impact -->

**Example:** An attacker could steal API keys and execute unauthorized workflows.

## 🛡️ Current Mitigations

<!-- Are there any mitigations already in place? -->

## 💡 Proposed Fix

<!-- Do you have a suggested fix? -->

## 🔍 Additional Information

<!-- Any additional context, screenshots, logs -->

## 📧 Environment

- **OS:** [Linux/macOS/Windows]
- **Permission Mode:** [readonly/restricted/full]
- **Configuration:** [Any custom settings]

## 📞 Contact for Follow-up

<!-- Preferred contact method for follow-up questions -->

- [ ] Email: [your email]
- [ ] GitHub: [your username]
- [ ] PGP: [your key fingerprint]

---

## 🔒 Confidentiality Agreement

By submitting this report, you agree to:

- Keep the vulnerability confidential until fixed
- Not exploit the vulnerability
- Give reasonable time for patching before disclosure
- Coordinate public disclosure timeline

**We will acknowledge receipt within 24 hours and provide a timeline for investigation and patching.**

---

**Thank you for helping keep N8N Automation Secure safe!** 🔒
