# ✅ Require Status Checks to Pass — Rule Explanation

## Ye Rule Kya Karta Hai?

**"Require Status Checks to Pass"** ka matlab hai ki **PR merge karne se pehle specified CI/CD checks (tests, linting, builds) successfully pass hone chahiye.** Agar koi bhi check fail hai toh merge blocked rahega.

> 🎯 **Simple bhasha mein:** Jaise exam mein pass mark laana zaroori hai — waise hi code ke "exams" (tests) pass hone chahiye tab hi code "promote" (merge) hoga!

---

## ⚙️ Kaise Kaam Karta Hai?

```
Developer creates/updates PR
        │
        ▼
CI/CD Pipeline triggers automatically
        │
        ▼
Multiple checks run:
├── Unit Tests
├── Lint Check
├── Build Check
└── Security Scan
        │
        ▼
  All checks passed?
        │
   ┌────┴────┐
   │ ALL ✅  │ ANY ❌
   ▼         ▼
Merge btn   Merge btn
ENABLED     DISABLED
```

---

## 🛠️ Kaise Set Karna Hai?

### Step 1: Pehle CI/CD Pipeline Set Karo

`.github/workflows/ci.yml` file banao:

```yaml
name: CI Pipeline

on:
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm test

  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run lint

  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run build
```

### Step 2: Ruleset mein rule enable karo
1. Settings → Rules → Rulesets
2. ☑️ **"Require status checks to pass"** enable karo
3. **"Add checks"** pe click karo
4. Available checks select karo:
   - `test`
   - `lint`
   - `build`

### Step 3: Additional Settings

| Setting | Kya Karta Hai | Recommendation |
|---------|--------------|:--------------:|
| **Require branches to be up to date** | PR branch `main` ke latest changes ke saath up-to-date honi chahiye | ✅ Enable |
| **Do not require status checks on creation** | New branch create hone pe checks skip | ⚠️ Situational |

### Step 4: Save karo ✅

---

## 📝 Important Points

| Point | Detail |
|-------|--------|
| **Checks kahan se aate hain** | GitHub Actions, third-party CI (Jenkins, CircleCI) |
| **Required checks** | Specific checks jo MUST pass hone chahiye |
| **Pending checks** | Jab tak check complete nahi hota, merge blocked |
| **Failed checks** | ❌ Merge blocked until fixed |
| **Skipped checks** | Skipped bhi pass maana jaata hai (be careful!) |

---

## 🔧 Common Status Checks Examples

```
✅ ci / test         — Unit tests passed
✅ ci / lint         — No linting errors  
✅ ci / build        — Build successful
✅ security / audit  — No vulnerabilities
✅ coverage          — Code coverage > 80%
❌ ci / e2e          — End-to-end test failed → MERGE BLOCKED!
```

---

## ⚠️ Dhyan Rakhne Wali Baatein

1. **CI/CD pehle setup karo** — Bina pipeline ke ye rule kaam nahi karega
2. **"Require branches to be up to date"** — Important hai, enable karo
3. **Flaky tests fix karo** — Agar tests randomly fail hote hain toh developers frustrate honge
4. **Check names exact match** — Required check ka naam EXACTLY same hona chahiye jo CI mein define hai
5. **Third-party integrations** — Vercel, Netlify, etc. bhi status checks report karte hain

---

## 🔗 Related Rules
- [Require PR Before Merging](./../_07_require_pull_request_before_merging/rule_explanation.md) — PR + checks = best combo
- [Require Deployments](./../_05_require_deployments_to_succeed/rule_explanation.md) — Deployment success check
- [Require Code Scanning](./../_10_require_code_scanning_results/rule_explanation.md) — Security scanning
