---
name: Bug Report
about: Create a report to help us improve N8N Automation Secure
title: '[BUG] Brief description of the issue'
labels: bug
assignees: ''

---

## 🐛 Bug Description

<!-- Clear and concise description of the bug -->

## 🔁 Reproduction Steps

<!-- Steps to reproduce the bug -->

1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

## 📸 Screenshots/Logs

<!-- If applicable, add screenshots or logs -->

## 🎯 Expected Behavior

<!-- What you expected to happen -->

## 🚨 Actual Behavior

<!-- What actually happened -->

## 🌍 Environment

- **OS:** [Linux/macOS/Windows]
- **Node version:** [Run `node --version`]
- **OpenClaw version:** [Run `openclaw --version`]
- **N8N version:** [From your n8n instance]
- **Skill version:** [From _meta.json]

## ⚙️ Configuration

```bash
# Permission mode
echo $N8N_PERMISSION_MODE

# N8N URL (masked)
echo $N8N_URL | sed 's/https.*\/\/.*\//https:\/\/***\//'

# Rate limits (if custom)
echo $N8N_RATE_LIMIT
echo $N8N_EXECUTION_LIMIT
```

## 🔍 Debug Information

<!-- Paste relevant audit logs, error messages, or debug output -->

```bash
# Recent audit logs
tail -50 /data/.openclaw/logs/n8n-audit.log

# Validation script output
cd /data/.openclaw/workspace/skills/n8n-automation-secure
./scripts/validate-setup.sh
```

## 🔐 Security Impact

- [ ] Critical - Immediate risk to all users
- [ ] High - Significant risk to many users
- [ ] Medium - Limited risk or requires user action
- [ ] Low - Minor impact or edge cases
- [ ] None - No security impact

## 🤔 Additional Context

<!-- Add any other context about the problem here -->

## ✅ Workaround

<!-- Is there a workaround? Describe it if yes -->

## 📚 Related Issues

<!-- Any related issues or PRs -->

---

**Thank you for reporting!** We'll investigate and respond as soon as possible.
