# RHEL-XXX – <Short imperative title>

| Field | Value |
|---|---|
| Type | Change / Incident / Request |
| Priority | P3 |
| Nodes | `rhel-dev` → `rhel-cont` |
| Skill area | <e.g. storage, security, automation, networking> |
| Date closed | YYYY-MM-DD |

## 📌 Problem / Requirement
<Describe the problem or requirement the way a requester would: who needs what, and why.>

## 🎯 Acceptance Criteria
- [ ] <A condition that can be tested>
- [ ] <A condition that can be tested>
- [ ] Change persists across reboot

## 🗺️ Change Plan
1. Snapshot both nodes
2. Implement on `rhel-dev` and verify
3. Promote to `rhel-cont` and verify
4. Rollback: <exact steps to undo>

## 🛠️ Implementation
```bash
# The real commands, in the order you ran them
```

Config files changed: [`configs/RHEL-XXX/`](../configs/RHEL-XXX/)

## 🧯 Troubleshooting
**Symptom:** <exact error text>
**Root cause:** <why it happened>
**Fix:** <what you changed>

<Leave this section in. A write-up where nothing went wrong is weaker. If nothing broke, break something on purpose (wrong SELinux context, typo in fstab) and fix it.>

## ✅ Verification
```bash
# Commands that prove each acceptance criterion, with their output
```
![verification](../assets/screenshots/RHEL-XXX/01-verification.png)

## 🔐 Security / Ops Impact
<One or two sentences on why a real environment cares about this change.>

## 🧰 Tools
- <tool>
