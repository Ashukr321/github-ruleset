# 💪 Block Force Pushes — Rule Explanation

## Ye Rule Kya Karta Hai?

**"Block Force Pushes"** ka matlab hai ki **koi bhi user `git push --force` ya `git push --force-with-lease` nahi kar sakta** matching branches pe. Ye git history ko tamper hone se bachata hai.

> 🎯 **Simple bhasha mein:** Socho ek diary hai jismein sab ne likha hai. Force push matlab koi ek page faad ke nayi page chipka de — baakiyon ka likha hua gayab! Ye rule us page faadne ko rokta hai!

---

## ⚙️ Kaise Kaam Karta Hai?

```
Developer runs: git push --force origin main
        │
        ▼
  Is "Block Force Pushes" enabled?
        │
   ┌────┴────┐
   │ YES     │ NO
   ▼         ▼
Is user in    ⚠️ Force push
bypass list?   allowed (DANGEROUS!)
   │
┌──┴──┐
│ YES │ NO
▼     ▼
✅    ❌
Force  Force push
push   BLOCKED
OK     "Protected branch
       update rejected"
```

### Force Push Kya Hota Hai?
```bash
# Normal push (safe):
git push origin main
# → Sirf nayi commits add hoti hain ✅

# Force push (dangerous):
git push --force origin main
# → Poori remote history OVERWRITE ho jaati hai ❌
# → Doosron ki commits GAYAB ho sakti hain 😱
```

---

## 🛠️ Kaise Set Karna Hai?

### Step 1: Settings → Rules → Rulesets
### Step 2: Branch ruleset create/edit karo
### Step 3: ☑️ **"Block force pushes"** enable karo (by default checked hota hai!)
### Step 4: Bypass list set karo (CAREFULLY — usually kisi ko bhi mat do!)
### Step 5: Save karo ✅

---

## 📝 Important Points

| Point | Detail |
|-------|--------|
| **Default state** | ✅ By default ENABLED |
| **Kya block hota hai** | `git push --force` aur `git push --force-with-lease` |
| **Error message** | `remote: error: Cannot force-push to this protected branch` |
| **Bypass list** | Usually nobody — extreme emergency ke liye admin |
| **Feature branches pe** | Usually block nahi karte feature branches pe |

---

## 🔥 Real Danger of Force Push

```
Before force push (main branch):
A → B → C → D → E  (Team ka kaam)

Developer force pushes his local branch:
A → B → X → Y  (Sirf apna kaam)

After force push:
A → B → X → Y  (C, D, E GAYAB! 😱)
```

C, D, E commits — jo doosre developers ne push kiya tha — wo **permanently missing** ho gaye!

---

## ⚠️ Dhyan Rakhne Wali Baatein

1. **KABHI disable mat karo** important branches pe — ye sabse dangerous action hai git mein
2. **Bypass list EMPTY rakho** — Kisi ko bhi force push ki zarurat nahi honi chahiye
3. **Feature branches pe allowed** — Sirf personal feature branches pe force push karna ok hai (apni local history clean karne ke liye)
4. **`--force-with-lease` bhi blocked** — Ye "safer" version bhi block hota hai
5. **Emergency mein** — Agar zaroori hai toh temporarily rule disable karo, kaam karo, phir wapas enable karo

---

## 🔗 Related Rules
- [Restrict Updates](./../_02_restrict_updates/rule_explanation.md) — Push access control
- [Require Linear History](./../_04_require_linear_history/rule_explanation.md) — Clean history without force push
- [Restrict Deletions](./../_03_restrict_deletions/rule_explanation.md) — Branch deletion protection
