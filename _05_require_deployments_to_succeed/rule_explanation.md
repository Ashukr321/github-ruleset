# 🚀 Require Deployments to Succeed — Rule Explanation

## Ye Rule Kya Karta Hai?

**"Require Deployments to Succeed"** ka matlab hai ki **jab tak specified environments mein deployment successfully complete nahi hoti, tab tak code ko protected branch mein merge ya push nahi kar sakte.**

> 🎯 **Simple bhasha mein:** Jaise exam pass karna zaroori hai class mein promote hone ke liye — waise hi deployment pass hona zaroori hai code merge hone ke liye!

---

## ⚙️ Kaise Kaam Karta Hai?

```
Developer creates PR → main
        │
        ▼
CI/CD triggers deployment to staging
        │
        ▼
  Deployment result?
        │
   ┌────┴────┐
   │ SUCCESS │ FAILED
   ▼         ▼
✅ Merge     ❌ Merge
   Allowed      Blocked
```

---

## 🛠️ Kaise Set Karna Hai?

### Step 1: Settings → Rules → Rulesets
### Step 2: Branch ruleset create/edit karo
### Step 3: ☑️ **"Require deployments to succeed"** enable karo
### Step 4: **"Add environments"** pe click karo
### Step 5: Required environments select karo:
- `staging`
- `production`
- `preview`
- Ya koi custom environment

### Step 6: Save karo ✅

> 💡 **Pre-requisite:** Tumhare repo mein GitHub Environments configured hone chahiye (Settings → Environments)

---

## 📝 Important Points

| Point | Detail |
|-------|--------|
| **Kya check hota hai** | GitHub Environment deployment status |
| **Environments** | Pehle se configure hone chahiye repo settings mein |
| **Multiple environments** | Sab specified environments pass hone chahiye |
| **Deployment tools** | GitHub Actions, Vercel, Netlify, etc. se integrate hota hai |
| **Time limit** | Koi fix time nahi, jab tak deployment complete nahi hota wait karta hai |

---

## ⚠️ Dhyan Rakhne Wali Baatein

1. **Environments pehle set karo** — Bina environment ke ye rule kaam nahi karega
2. **CI/CD pipeline chahiye** — Ye rule manually deployment check nahi karta
3. **Deployment slow hai toh** — PR merge karne mein time lagega, team ko patience rakhna padega
4. **Preview deployments** — Vercel/Netlify ke saath bahut accha kaam karta hai for preview URLs

---

## 🔗 Related Rules
- [Require Status Checks](./../_08_require_status_checks_to_pass/rule_explanation.md) — CI tests pass karna
- [Require PR Before Merging](./../_07_require_pull_request_before_merging/rule_explanation.md) — PR enforce karna
