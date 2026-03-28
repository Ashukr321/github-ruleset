# 🔄 Restrict Updates — Rule Explanation

## Ye Rule Kya Karta Hai?

**"Restrict Updates"** ka matlab hai ki **sirf wahi log matching branches mein code push (update) kar sakte hain** jo bypass list mein hain. Baaki developers ke liye push blocked ho jaata hai.

> 🎯 **Simple bhasha mein:** Socho tumhare office ka important document hai — sirf manager hi edit kar sakta hai. Baaki log sirf padh sakte hain. Ye rule branches ke liye same kaam karta hai!

---

## ⚙️ Kaise Kaam Karta Hai?

```
Developer pushes code to protected branch
        │
        ▼
  Does branch match target pattern?
        │
   ┌────┴────┐
   │ YES     │ NO
   ▼         ▼
Is user in    ✅ Push allowed
bypass list?  (no restriction)
   │
┌──┴──┐
│ YES │ NO
▼     ▼
✅    ❌
Push  Push
OK    Blocked
```

---

## 🛠️ Kaise Set Karna Hai?

### Step 1: Settings → Rules → Rulesets
### Step 2: New branch ruleset create karo
### Step 3: Target branch set karo (e.g., `main`, `release/*`)
### Step 4: ☑️ **"Restrict updates"** enable karo
### Step 5: Bypass list mein authorized users/teams add karo
### Step 6: Save karo ✅

---

## 📝 Important Points

| Point | Detail |
|-------|--------|
| **Kya block hota hai** | `git push` to matching branches |
| **Bypass list** | Admins, specific teams, CI/CD apps |
| **Non-bypass users** | `403 Forbidden` error milega push pe |
| **Existing code** | Koi effect nahi, sirf new pushes block hote hain |
| **Feature branches** | Usually ye rule feature branches pe nahi lagate |

---

## ⚠️ Dhyan Rakhne Wali Baatein

1. **CI/CD bots ko bypass list mein add karo** — Warna automated deployments fail honge!
2. **"Restrict Updates" aur "Require PR before merging" saath mein use karo** — Best combination hai
3. **Individual commit push block hota hai** — PR merge alag handle hota hai
4. **Emergency access ke liye Admin ko bypass mein rakho** — Kabhi kabhi urgent fix push karna padta hai

---

## 🔗 Related Rules
- [Restrict Creations](./../_01_restrict_creations/rule_explanation.md) — Branch creation block karna
- [Require PR Before Merging](./../_07_require_pull_request_before_merging/rule_explanation.md) — PR required karna
- [Block Force Pushes](./../_09_block_force_pushes/rule_explanation.md) — Force push block karna
