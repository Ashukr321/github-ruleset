# 🗑️ Restrict Deletions — Rule Explanation

## Ye Rule Kya Karta Hai?

**"Restrict Deletions"** ka matlab hai ki **koi bhi matching branches ya tags ko delete nahi kar sakta** — sirf bypass list wale log hi delete kar sakte hain.

> 🎯 **Simple bhasha mein:** Ye ek locker hai tumhare important branches ke liye. Bina chaabi (bypass permission) ke koi bhi andar ka cheez (branch) nahi nikal sakta!

---

## ⚙️ Kaise Kaam Karta Hai?

```
Developer tries to delete a branch
        │
        ▼
  Does branch match target pattern?
        │
   ┌────┴────┐
   │ YES     │ NO
   ▼         ▼
Is user in    ✅ Delete allowed
bypass list?  (no restriction)
   │
┌──┴──┐
│ YES │ NO
▼     ▼
✅    ❌
Can   Cannot
Delete Delete
```

---

## 🛠️ Kaise Set Karna Hai?

### Step 1: Settings → Rules → Rulesets
### Step 2: New branch ruleset create karo ya existing edit karo
### Step 3: Target branch select karo (e.g., `Default branch`)
### Step 4: ☑️ **"Restrict deletions"** enable karo (ye by default checked hota hai!)
### Step 5: Bypass list set karo (agar zarurat ho)
### Step 6: Save karo ✅

---

## 📝 Important Points

| Point | Detail |
|-------|--------|
| **Default state** | ✅ By default ENABLED aata hai |
| **Kya block hota hai** | `git push origin --delete branch-name` |
| **GitHub UI se bhi** | Delete button disabled ho jaata hai |
| **Bypass list** | Repo admin, org admin |
| **Recovery** | Branch ek baar delete ho gaya toh recovery complex hai |

---

## ⚠️ Dhyan Rakhne Wali Baatein

1. **Ye rule HAMESHA enable rakho** important branches pe — koi reason nahi hai disable karne ka
2. **Bypass list choti rakho** — Jitne kam log delete kar sakte hain utna accha
3. **Ye sirf branch/tag deletion rokta hai** — Code update ya push se koi lena dena nahi
4. **Accidental delete** se bachne ke liye ye sabse important rule hai

---

## 🔗 Related Rules
- [Restrict Creations](./../_01_restrict_creations/rule_explanation.md) — Branch creation block karna
- [Restrict Updates](./../_02_restrict_updates/rule_explanation.md) — Push block karna
