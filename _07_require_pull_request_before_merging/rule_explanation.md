# 🔀 Require Pull Request Before Merging — Rule Explanation

## Ye Rule Kya Karta Hai?

**"Require a pull request before merging"** ka matlab hai ki **koi bhi directly protected branch mein code merge nahi kar sakta. Pehle ek Pull Request (PR) banana padega, review lena padega, aur approval ke baad hi merge hoga.**

> 🎯 **Simple bhasha mein:** Socho office mein koi important decision lena hai — tum seedha implement nahi kar sakte. Pehle proposal (PR) likhna padega, boss (reviewer) se approval lena padega, tab jaake kaam hoga!

---

## ⚙️ Kaise Kaam Karta Hai?

```
Developer finishes feature code
        │
        ▼
Creates Pull Request (PR)
        │
        ▼
Assigned reviewers review the code
        │
        ▼
  Required approvals received?
        │
   ┌────┴────┐
   │ YES     │ NO
   ▼         ▼
   ✅ Merge  ❌ Merge
   Allowed   Blocked
```

---

## 🛠️ Kaise Set Karna Hai?

### Step 1: Settings → Rules → Rulesets
### Step 2: Branch ruleset create karo
### Step 3: ☑️ **"Require a pull request before merging"** enable karo
### Step 4: Additional settings configure karo:

#### Required Approvals:
```
Required approving reviews: 1  (ya 2, 3... team size ke hisaab se)
```

#### Other Important Options:
| Option | Kya Karta Hai | Recommendation |
|--------|--------------|:--------------:|
| **Dismiss stale reviews** | Naya code push hone pe purane approvals hat jaate hain | ✅ Enable |
| **Require review from code owners** | CODEOWNERS file ke hisaab se specific log review karein | ✅ Enable |
| **Require approval of most recent push** | Last push ke baad nayi approval chahiye | ✅ Enable |
| **Require conversation resolution** | Sab review comments resolve hone chahiye | ✅ Enable |

### Step 5: Save karo ✅

---

## 📋 CODEOWNERS File Kaise Set Karo?

Root directory mein `.github/CODEOWNERS` file banao:

```
# Default owners for all files
*       @team-lead @senior-dev

# Specific path owners
/frontend/   @frontend-team
/backend/    @backend-team
/infra/      @devops-team

# Specific file owners  
package.json @team-lead
```

---

## 📝 Important Points

| Point | Detail |
|-------|--------|
| **Minimum approvals** | 1 se lekar 6 tak set kar sakte ho |
| **Self-approval** | By default allowed nahi — khud ki PR khud approve nahi kar sakte |
| **Stale reviews** | New push ke baad purane approvals invalid ho jaate hain |
| **CODEOWNERS** | Specific log ko specific files ke reviewer bana sakte ho |
| **Draft PRs** | Draft PR ko review ke liye mark karna padta hai |

---

## 🎓 Team Setup Example (5 Developers)

```
Team Structure:
┌─────────────────────────────────────────┐
│  Ashutosh (Team Lead)  — Can Merge ✅   │
│  Rahul (Senior Dev)    — Can Merge ✅   │
│  Priya (Mid Dev)       — PR Only 📝    │
│  Amit (Junior Dev)     — PR Only 📝    │
│  Neha (Intern)         — PR Only 📝    │
└─────────────────────────────────────────┘

Workflow:
1. Priya creates PR: feature/user-auth
2. Ashutosh reviews → Requests changes
3. Priya fixes → Pushes again
4. Ashutosh approves ✅
5. Ashutosh merges to main ✅
```

---

## ⚠️ Dhyan Rakhne Wali Baatein

1. **Minimum 1 approval** toh rakhna hi chahiye team mein
2. **"Dismiss stale reviews"** ZARUR enable karo — Security ke liye important
3. **CODEOWNERS use karo** — Automatic reviewer assignment hota hai
4. **Emergency bypass** — Admin ko bypass list mein rakho urgent fixes ke liye
5. **PR template banao** — `.github/pull_request_template.md` file se standardize karo

---

## 🔗 Related Rules
- [Require Status Checks](./../_08_require_status_checks_to_pass/rule_explanation.md) — PR + CI checks = complete protection
- [Require Linear History](./../_04_require_linear_history/rule_explanation.md) — Clean merge history
- [Require Signed Commits](./../_06_require_signed_commits/rule_explanation.md) — Verified commits
