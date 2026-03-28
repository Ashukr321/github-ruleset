# 🔍 Require Code Scanning Results — Rule Explanation

## Ye Rule Kya Karta Hai?

**"Require Code Scanning Results"** ka matlab hai ki **code merge hone se pehle automated security scanning tools ko run hona chahiye aur unke results certain threshold meet karne chahiye.** Agar critical/high severity issues milte hain toh merge blocked rahega.

> 🎯 **Simple bhasha mein:** Jaise airport pe luggage scan hota hai suspicious cheez check karne ke liye — waise hi tumhara code bhi "scan" hota hai suspicious/dangerous code check karne ke liye!

---

## ⚙️ Kaise Kaam Karta Hai?

```
Developer creates/updates PR
        │
        ▼
Code Scanning tools run automatically:
├── CodeQL (GitHub's own tool)
├── Secret scanning
├── Dependency review
└── Third-party tools (SonarQube, Snyk)
        │
        ▼
  Any critical/high alerts?
        │
   ┌────┴────┐
   │ NO      │ YES
   ▼         ▼
✅ Merge    ❌ Merge
   Allowed   Blocked
             "Fix security
              issues first"
```

---

## 🛠️ Kaise Set Karna Hai?

### Part 1: CodeQL Scanning Setup (`.github/workflows/codeql.yml`)

```yaml
name: "CodeQL Analysis"

on:
  pull_request:
    branches: [main]

jobs:
  analyze:
    name: Analyze
    runs-on: ubuntu-latest
    permissions:
      security-events: write

    strategy:
      matrix:
        language: ['javascript']  # ya 'python', 'java', etc.

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Initialize CodeQL
        uses: github/codeql-action/init@v3
        with:
          languages: ${{ matrix.language }}

      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v3
```

### Part 2: Ruleset mein rule enable karo
1. Settings → Rules → Rulesets
2. ☑️ **"Require code scanning results"** enable karo
3. Configure alert thresholds:
   - **Security alerts:** `High` or `Critical` block merge
   - **Other alerts:** Customizable

### Part 3: Save karo ✅

---

## 📝 Important Points

| Point | Detail |
|-------|--------|
| **Scanning tools** | CodeQL (free), Snyk, SonarQube, Checkmarx |
| **Languages supported** | JavaScript, Python, Java, C++, Ruby, Go, etc. |
| **Free for public repos** | GitHub Advanced Security free hai public repos ke liye |
| **Private repos** | GitHub Advanced Security license chahiye |
| **Alert levels** | Note → Warning → Error (configurable threshold) |

---

## 🔧 Common Security Issues Code Scanning Detects

| Issue Type | Example | Severity |
|-----------|---------|----------|
| **SQL Injection** | `query = "SELECT * FROM users WHERE id=" + userId` | 🔴 Critical |
| **XSS** | Unescaped user input in HTML | 🔴 Critical |
| **Hardcoded Secrets** | `const API_KEY = "sk-abc123"` | 🔴 Critical |
| **Path Traversal** | `fs.readFile(userInput)` | 🟠 High |
| **Insecure Dependency** | Using package with known CVE | 🟠 High |
| **Weak Crypto** | Using MD5 for passwords | 🟡 Medium |

---

## ⚠️ Dhyan Rakhne Wali Baatein

1. **Free for public repos** — Private repos ke liye GitHub Advanced Security license chahiye
2. **False positives** — Kabhi kabhi tool galat alert deta hai, review carefully
3. **CodeQL best hai** — GitHub ka own tool hai, deeply integrated hai
4. **Multiple tools combine karo** — CodeQL + Dependabot + Secret scanning = best security
5. **Fix karo, dismiss mat karo** — Alerts ko fix karo, bas dismiss mat karo blindly

---

## 🔗 Related Rules
- [Require Status Checks](./../_08_require_status_checks_to_pass/rule_explanation.md) — CI checks + security scanning
- [Require PR Before Merging](./../_07_require_pull_request_before_merging/rule_explanation.md) — Review + scanning = double safety
