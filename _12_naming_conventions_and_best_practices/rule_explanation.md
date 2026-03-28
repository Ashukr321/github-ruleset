# 📛 Ruleset Naming Conventions & Best Practices — Complete Guide

## 🎯 Part 1: Naming Conventions

### Recommended Naming Pattern

```
[environment]-[target-branch]-[protection-level]
```

| Component | Options | Example |
|-----------|---------|---------|
| **Environment** | `prod`, `dev`, `staging`, `release`, `hotfix` | `prod` |
| **Target Branch** | `main`, `develop`, `all-branches`, `feature` | `main` |
| **Protection Level** | `full-protection`, `basic-checks`, `strict`, `minimal` | `full-protection` |

### ✅ Good Naming Examples

```
prod-main-full-protection          → Production main branch, all rules enabled
dev-develop-basic-checks           → Development branch, basic CI checks only
release-branches-strict            → Release branches, strict freeze rules
staging-preview-deploy-check       → Staging branch, deployment verification
hotfix-emergency-minimal           → Hotfix branches, minimal rules for speed
org-default-security-baseline      → Organization-wide baseline security rules
feature-branches-ci-required       → Feature branches, CI must pass
```

### ❌ Bad Naming Examples

```
ruleset1                  ❌ Kya hai? Samajh nahi aata
my rules                  ❌ Kiske? Kaunse branch ke?
test                      ❌ Testing ke liye hai ya test branch ka?
protection                ❌ Konsa branch? Konsa level?
new ruleset               ❌ Naya toh hai, lekin kya karta hai?
asdf                      ❌ ...seriously? 😅
```

---

## 🏆 Part 2: Best Practices

### 1. 📋 Layered Protection Strategy

```
Layer 1: Organization-level ruleset (baseline for ALL repos)
  └── Basic security: restrict deletions, block force pushes

Layer 2: Repository-level ruleset (repo-specific)
  └── CI checks, PR requirements, code review

Layer 3: Branch-specific ruleset (critical branches)
  └── Strict rules for main, release branches
```

**Example Setup:**
```
Org Level:  "org-baseline-security"
  ☑️ Restrict deletions
  ☑️ Block force pushes

Repo Level: "repo-ci-quality-gates"
  ☑️ Require status checks (test, lint, build)
  ☑️ Require PR before merging (1 approval)

Branch Level: "prod-main-full-protection"
  ☑️ Require PR (2 approvals)
  ☑️ Require code scanning
  ☑️ Require signed commits
  ☑️ Require deployments to succeed
```

---

### 2. 🎯 Enforcement Status Strategy

| Phase | Status | Kab Use Karo |
|-------|--------|-------------|
| **Testing** | `Disabled` | Nayi rule try kar rahe ho, impact dekhna hai |
| **Evaluation** | `Evaluate` | Rule active nahi but log hota hai ki kya block hota |
| **Production** | `Active` | Fully enforced, violations blocked |

**Best Practice Flow:**
```
Disabled (1 week) → Evaluate (1 week) → Active ✅
```
> 💡 Pehle test karo, phir evaluate karo, phir active karo — kabhi seedha Active mat karo naye rule ke liye!

---

### 3. 🛡️ Bypass List Management

#### DO ✅
```
- Repository admins ko bypass mein rakho (emergency ke liye)
- CI/CD bots ko bypass mein rakho (GitHub Actions, Deploy bots)
- Bypass list CHOTI rakho — minimum log
- Document karo ki kyu kisi ko bypass diya hai
```

#### DON'T ❌
```
- Sab developers ko bypass mat do (toh rule ka kya fayda?)
- Organization owners ko unnecessary bypass mat do
- Bypass ko "shortcut" ki tarah use mat karo
- Bina reason ke bypass mat do kisi ko
```

#### Ideal Bypass List:
```
Bypass List:
  ✅ Repository Admin (1-2 people max)
  ✅ GitHub Actions bot (CI/CD ke liye)
  ❌ Regular developers (KABHI NAHI)
  ❌ Interns (BILKUL NAHI)
```

---

### 4. 📐 Branch Targeting Patterns

| Pattern | Matches | Use Case |
|---------|---------|----------|
| `Default branch` | `main` | Production protection |
| `refs/heads/release/*` | `release/v1.0`, `release/v2.0` | Release branches |
| `refs/heads/feature/*` | `feature/login`, `feature/dashboard` | Feature branches |
| `refs/heads/hotfix/*` | `hotfix/security-fix` | Hotfix branches |
| `~DEFAULT_BRANCH` | Default branch (dynamic) | Org-level rules |
| `refs/heads/**` | ALL branches | Nuclear option ⚠️ |

**Best Practice:**
```
✅ Specific patterns: release/*, feature/*
✅ Named branches: main, develop, staging
⚠️ Broad patterns: refs/heads/** (use carefully)
❌ No targeting: Rule applies to nothing (useless)
```

---

### 5. 📊 Recommended Ruleset Templates

#### Template A: Startup / Small Team (2-5 devs)
```
Ruleset: "small-team-essentials"
Target: main
Enforcement: Active

☑️ Restrict deletions
☑️ Require PR before merging (1 approval)
☑️ Require status checks (test, build)
☑️ Block force pushes
```

#### Template B: Mid-Size Team (5-15 devs)
```
Ruleset 1: "mid-team-main-protection"
Target: main
☑️ Restrict deletions
☑️ Require PR (2 approvals)
☑️ Dismiss stale reviews
☑️ Require status checks (test, lint, build)
☑️ Block force pushes
☑️ Require linear history

Ruleset 2: "mid-team-develop-checks"
Target: develop
☑️ Require PR (1 approval)
☑️ Require status checks (test)
☑️ Block force pushes
```

#### Template C: Enterprise (15+ devs)
```
Ruleset 1: "enterprise-prod-lockdown"
Target: main
☑️ ALL 10 rules enabled
☑️ 3 required approvals
☑️ CODEOWNERS review required
☑️ Signed commits required
☑️ Code scanning required

Ruleset 2: "enterprise-release-freeze"
Target: release/*
☑️ Restrict creations
☑️ Restrict updates
☑️ Restrict deletions
☑️ Require deployments
☑️ Block force pushes

Ruleset 3: "enterprise-develop-quality"
Target: develop
☑️ Require PR (2 approvals)
☑️ Require status checks (full suite)
☑️ Block force pushes

Ruleset 4: "enterprise-feature-ci"
Target: feature/*
☑️ Require status checks (test, lint)
```

---

### 6. 📝 Documentation Best Practice

Har ruleset ke saath ek internal doc maintain karo:

```markdown
## Ruleset: prod-main-full-protection

**Created by:** Ashutosh (Team Lead)
**Created on:** 2026-03-28
**Last updated:** 2026-03-28
**Purpose:** Protect main branch from unauthorized changes

### Rules Enabled:
- Restrict deletions ✅
- Require PR (2 approvals) ✅
- Require status checks (test, lint, build) ✅
- Block force pushes ✅

### Bypass List:
- Ashutosh (Admin) — Emergency fixes
- GitHub Actions Bot — CI/CD deployments

### Change Log:
- 2026-03-28: Initial creation
- 2026-04-01: Added code scanning requirement
```

---

### 7. ⚠️ Common Mistakes to Avoid

| Mistake | Problem | Fix |
|---------|---------|-----|
| Sab rules ek hi ruleset mein | Mushkil manage karna | Alag rulesets banao per branch type |
| Bypass list bohot badi | Rules ka koi matlab nahi | Minimum 1-2 log rakho |
| Seedha Active mode | Team ka kaam ruk jaayega | Pehle Disabled → Evaluate → Active |
| No documentation | Kisi ko nahi pata kyu lagaya | Har ruleset document karo |
| Inconsistent naming | Confusion org mein | Naming convention follow karo |
| No CODEOWNERS file | Random log review karte hain | CODEOWNERS set karo proper |
| Ignoring evaluate mode | Rule ka impact nahi pata | Evaluate mode 1 week use karo |

---

### 8. 🔄 Regular Review Checklist

Har month ye check karo:

```
[ ] Kya bypass list updated hai? (Jo log chale gaye unhe hatao)
[ ] Kya rules still relevant hain? (Project change hua toh rules bhi update karo)
[ ] Kya nayi branches add honi chahiye target mein?
[ ] Kya CI checks list updated hai? (Nayi tests add hue toh required checks mein daalo)
[ ] Kya enforcement status sahi hai? (Evaluate se Active karna bhool toh nahi gaye?)
[ ] Kya team ko rules pata hain? (Nayi join hui log ko brief karo)
```

---

## 🎓 Golden Rules Summary

```
1️⃣ Naam meaningful rakho         → prod-main-full-protection
2️⃣ Layered approach use karo     → Org → Repo → Branch
3️⃣ Bypass list choti rakho       → Minimum log, maximum security
4️⃣ Pehle test, phir deploy       → Disabled → Evaluate → Active
5️⃣ Document everything           → Har ruleset ka reason likhna
6️⃣ Regular review karo           → Monthly checklist follow karo
7️⃣ Team ko train karo            → Sab ko rules pata hone chahiye
8️⃣ Templates use karo            → Team size ke hisaab se template choose karo
```

---

**Ab jao aur apne repo ko BULLETPROOF banao! 🛡️💪**
