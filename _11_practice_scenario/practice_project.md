# 🎯 Practice Scenario — Real-World Project Case Study

## 📋 Project: "ShopKaro" E-Commerce Platform

### Team Structure (5 Developers)

```
┌──────────────────────────────────────────────────────────────┐
│                    ShopKaro Development Team                  │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  👑 Ashutosh (Team Lead / Admin)                             │
│     ├── Role: Repository Admin                               │
│     ├── Can: Merge PRs, Push to main, Create releases        │
│     └── Bypass: YES (all rules)                              │
│                                                              │
│  🧑‍💻 Rahul (Senior Full-Stack Developer)                     │
│     ├── Role: Maintainer                                     │
│     ├── Can: Merge PRs, Review code                          │
│     └── Bypass: YES (limited — PR merge only)                │
│                                                              │
│  👩‍💻 Priya (Mid-Level Frontend Developer)                    │
│     ├── Role: Write access                                   │
│     ├── Can: Create branches, Push to feature branches, PR   │
│     └── Bypass: NO                                           │
│                                                              │
│  👨‍💻 Amit (Junior Backend Developer)                         │
│     ├── Role: Write access                                   │
│     ├── Can: Create branches, Push to feature branches, PR   │
│     └── Bypass: NO                                           │
│                                                              │
│  👩‍🎓 Neha (Intern)                                           │
│     ├── Role: Write access (limited)                         │
│     ├── Can: Create branches, Push to feature branches, PR   │
│     └── Bypass: NO                                           │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 🏗️ Branch Strategy

```
main (production)
 │
 ├── develop (integration branch)
 │    │
 │    ├── feature/user-auth      (Priya working)
 │    ├── feature/payment-api     (Amit working)
 │    ├── feature/dashboard-ui    (Neha working)
 │    └── bugfix/cart-total-fix   (Rahul working)
 │
 ├── release/v1.0
 ├── release/v2.0
 │
 └── hotfix/critical-security-fix (Ashutosh only)
```

---

## 🛡️ Ruleset Configuration — Step by Step

### Ruleset 1: "Production Protection" (for `main` branch)

```
Ruleset Name: production-protection
Enforcement: Active ✅
Target: Default branch (main)

Bypass List:
  ✅ Ashutosh (Repository Admin)
  ✅ Rahul (Maintainer role — limited)

Rules Enabled:
  ☑️ Restrict creations          → Koi nayi `main` jaisi branch na bana sake
  ☑️ Restrict updates            → Direct push block  
  ☑️ Restrict deletions          → `main` delete nahi hoga
  ☑️ Require linear history      → Clean git log
  ☑️ Require PR before merging   → Code review mandatory
     └── Required approvals: 2
     └── Dismiss stale reviews: Yes
     └── Require code owner review: Yes
  ☑️ Require status checks       → CI tests pass hone chahiye
     └── Required checks: test, lint, build
  ☑️ Block force pushes          → History tamper nahi hogi
  ☑️ Require code scanning       → Security check
```

### Ruleset 2: "Develop Branch Protection" (for `develop`)

```
Ruleset Name: develop-protection
Enforcement: Active ✅
Target: Include by pattern → develop

Bypass List:
  ✅ Ashutosh (Admin)
  ✅ Rahul (Senior Dev)

Rules Enabled:
  ☑️ Restrict deletions          → develop delete nahi hoga
  ☑️ Require PR before merging   → PR zaroori hai
     └── Required approvals: 1
  ☑️ Require status checks       → Tests pass hone chahiye
     └── Required checks: test, lint
  ☑️ Block force pushes          → History safe rahegi
```

### Ruleset 3: "Release Branch Protection" (for `release/*`)

```
Ruleset Name: release-protection
Enforcement: Active ✅
Target: Include by pattern → release/*

Bypass List:
  ✅ Ashutosh (Admin only)

Rules Enabled:
  ☑️ Restrict creations          → Sirf Ashutosh nayi release branch bana sake
  ☑️ Restrict updates            → Release pe koi push nahi kar sakta
  ☑️ Restrict deletions          → Release branches preserve rahein
  ☑️ Block force pushes          → History safe
  ☑️ Require deployments         → Staging deployment pass hona chahiye
```

---

## 📖 Practice Scenarios — Kya Hoga In Situations Mein?

### Scenario 1: Neha (Intern) Tries to Push to Main ❌
```bash
# Neha apne laptop pe:
git checkout main
git add .
git commit -m "feat: add footer"
git push origin main

# Output:
# remote: error: GH003: Not allowed to update refs/heads/main
# To github.com:team/shopkaro.git
# ! [remote rejected] main -> main (protected by ruleset)
# error: failed to push some refs
```
**Result:** ❌ BLOCKED! Neha ko pehle feature branch banana padega aur PR create karni padegi.

---

### Scenario 2: Neha Creates PR (Correct Way) ✅
```bash
# Step 1: Feature branch banao
git checkout -b feature/footer-design
git add .
git commit -m "feat: add responsive footer"
git push origin feature/footer-design

# Step 2: GitHub pe PR create karo → target: develop

# Step 3: CI checks automatically run honge:
# ✅ test    — All 45 tests passed
# ✅ lint    — No errors
# ❌ build   — TypeScript error found!

# Step 4: Neha fixes the error
git add .
git commit -m "fix: resolve typescript error in footer"
git push origin feature/footer-design

# Step 5: All checks pass now:
# ✅ test
# ✅ lint  
# ✅ build

# Step 6: Rahul reviews and approves ✅
# Step 7: Rahul merges the PR ✅
```
**Result:** ✅ Code safely merged after review and checks!

---

### Scenario 3: Amit (Junior) Tries Force Push to Develop ❌
```bash
# Amit galti se:
git push --force origin develop

# Output:
# remote: error: Cannot force-push to this protected branch
# ! [remote rejected] develop -> develop (protected by ruleset)
```
**Result:** ❌ BLOCKED! Force push not allowed. Team ki history safe hai!

---

### Scenario 4: Priya Ka PR — Stale Review Problem
```bash
# Step 1: Priya ne PR create kiya → feature/user-auth
# Step 2: Ashutosh ne review kiya aur approved ✅
# Step 3: Priya ne nayi changes push kiye (ek aur commit)
# Step 4: Purana approval automatically DISMISSED ho gaya! ⚠️
# Step 5: Priya ko dubara approval lena padega
# Step 6: Rahul ne review kiya aur approved ✅
# Step 7: 2 approvals complete → Merge allowed ✅
```
**Result:** ✅ "Dismiss stale reviews" ensured ki purani approval se nayi code blindly merge na ho!

---

### Scenario 5: Rahul Creates Release Branch
```bash
# Rahul tries to create release/v3.0:
git checkout -b release/v3.0
git push origin release/v3.0

# Output:
# remote: error: GH003: Not allowed to create refs/heads/release/v3.0
# (Restrict creations is enabled, Rahul not in bypass list for releases)
```
**Result:** ❌ BLOCKED! Sirf Ashutosh (Admin) hi release branch create kar sakta hai.

```bash
# Ashutosh creates the release:
git checkout -b release/v3.0
git push origin release/v3.0
# ✅ SUCCESS! Ashutosh is in bypass list.
```

---

### Scenario 6: Critical Hotfix in Production 🚨
```bash
# Step 1: Ashutosh detects critical bug in production
# Step 2: Ashutosh creates hotfix branch
git checkout main
git checkout -b hotfix/critical-security-fix

# Step 3: Fix the issue
git add .
git commit -m "hotfix: fix SQL injection vulnerability"
git push origin hotfix/critical-security-fix

# Step 4: Creates PR → target: main
# Step 5: Rahul emergency review → Approved ✅
# Step 6: CI checks run and pass ✅
# Step 7: Ashutosh merges (bypasses 2nd approval in emergency)
# Step 8: Deploy to production immediately! 🚀

# Step 9: Back-merge hotfix to develop
git checkout develop
git merge hotfix/critical-security-fix
git push origin develop
```
**Result:** ✅ Emergency handled! Admin bypass used responsibly.

---

## 🏋️ Practice Exercises — Khud Try Karo!

### Exercise 1: Basic Ruleset Setup
> Apne GitHub repo pe jaao aur `main` branch ke liye ek ruleset create karo with:
> - Restrict deletions ✅
> - Block force pushes ✅
> - Require PR with 1 approval ✅

### Exercise 2: CI Pipeline + Status Checks
> GitHub Actions mein ek simple test workflow create karo aur usse required status check banao.

### Exercise 3: Team Simulation
> 2 GitHub accounts se practice karo:
> 1. Account 1 = Admin (bypass list mein)
> 2. Account 2 = Developer (normal)
> 3. Account 2 se `main` pe direct push try karo → Block hona chahiye
> 4. Account 2 se PR banao → Account 1 se approve karo → Merge karo

### Exercise 4: CODEOWNERS Setup
> `.github/CODEOWNERS` file banao aur specific paths ke liye specific reviewers assign karo.

### Exercise 5: Full Production Setup
> Sab 10 rules simultaneously enable karke ek complete production-grade ruleset banao:
```
☑️ Restrict creations
☑️ Restrict updates
☑️ Restrict deletions
☑️ Require linear history
☑️ Require deployments to succeed
☑️ Require signed commits
☑️ Require PR before merging (2 approvals)
☑️ Require status checks to pass
☑️ Block force pushes
☑️ Require code scanning results
```

---

## 📊 Permission Matrix — Quick Reference

| Action | Ashutosh (Admin) | Rahul (Senior) | Priya (Mid) | Amit (Junior) | Neha (Intern) |
|--------|:---:|:---:|:---:|:---:|:---:|
| Push to `main` | ✅ | ❌ | ❌ | ❌ | ❌ |
| Push to `develop` | ✅ | ❌ | ❌ | ❌ | ❌ |
| Push to `feature/*` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Create PR | ✅ | ✅ | ✅ | ✅ | ✅ |
| Approve PR | ✅ | ✅ | ❌ | ❌ | ❌ |
| Merge PR to develop | ✅ | ✅ | ❌ | ❌ | ❌ |
| Merge PR to main | ✅ | ✅ | ❌ | ❌ | ❌ |
| Create release branch | ✅ | ❌ | ❌ | ❌ | ❌ |
| Delete any branch | ✅ | ❌ | ❌ | ❌ | ❌ |
| Force push | ❌ | ❌ | ❌ | ❌ | ❌ |
| Bypass rules | ✅ | ⚠️ Limited | ❌ | ❌ | ❌ |

---

## 🎓 Key Takeaways

1. **Rule #1:** `main` branch pe KABHI direct push mat karo — hamesha PR banao
2. **Rule #2:** Minimum 1 reviewer approval zaroori chahiye
3. **Rule #3:** CI/CD tests pass hone chahiye merge se pehle
4. **Rule #4:** Force push KABHI mat karo protected branches pe
5. **Rule #5:** Admin bypass responsibly use karo — sirf emergencies mein
6. **Rule #6:** Branch naming conventions follow karo (`feature/*`, `bugfix/*`, `hotfix/*`)
7. **Rule #7:** Code review ek learning opportunity hai — seriously lo!

---

**Happy Collaborating! 🎉👨‍💻👩‍💻**
