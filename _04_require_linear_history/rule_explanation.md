# 📏 Require Linear History — Rule Explanation

## Ye Rule Kya Karta Hai?

**"Require Linear History"** ka matlab hai ki **merge commits ko prevent karta hai**. Matlab `git merge` se jo extra merge commit banta hai, wo allowed nahi hoga. Sirf `squash merge` ya `rebase merge` se code merge ho sakta hai.

> 🎯 **Simple bhasha mein:** Socho tumhari notebook hai — Linear History matlab sab notes ek line mein likhe hain, neatly. Bina linear history ke notes idhar-udhar chippde hain aur confusing hain!

---

## ⚙️ Kaise Kaam Karta Hai?

### Normal Merge (WITHOUT Linear History):
```
main:    A → B → C → M (merge commit) → E
                   ↗
feature: D → E
```
Extra merge commit `M` banta hai — messy!

### Linear History (WITH Rule Enabled):
```
main: A → B → C → D → E
```
Sab commits ek line mein — clean! ✨

### Allowed Merge Types:
| Merge Type | Allowed? | Kya hota hai |
|------------|:--------:|------|
| Regular merge | ❌ | Merge commit create hota hai |
| Squash merge | ✅ | Sab commits ek mein squash ho jaate hain |
| Rebase merge | ✅ | Commits ko rebase karke linear rakhta hai |

---

## 🛠️ Kaise Set Karna Hai?

### Step 1: Settings → Rules → Rulesets
### Step 2: New branch ruleset create karo
### Step 3: Target branch set karo (usually `main`)
### Step 4: ☑️ **"Require linear history"** enable karo
### Step 5: Save karo ✅

> 💡 **Tip:** Iske saath repository settings mein jaake merge options mein sirf "Squash merging" enable karo aur "Merge commits" disable karo for best results!

---

## 📝 Important Points

| Point | Detail |
|-------|--------|
| **Kya block hota hai** | Merge commits (non-linear history) |
| **Kya allowed hai** | Squash merge, rebase merge |
| **Git command affected** | `git merge` with merge commit |
| **PR merge pe effect** | Sirf squash/rebase button dikhega |
| **Bypass possible?** | Haan, bypass list wale ke liye |

---

## ⚠️ Dhyan Rakhne Wali Baatein

1. **Team ko train karo** — Sab ko squash/rebase merge samajhna padega
2. **Existing history affect nahi hoti** — Ye rule sirf future merges pe lagta hai
3. **PR description important** — Squash merge mein sab commits ek mein merge hote hain, toh PR description detailed hona chahiye
4. **Conflict resolution** — Rebase mein conflicts zyada aa sakte hain, team prepare rakho

---

## 🔗 Related Rules
- [Require PR Before Merging](./../_07_require_pull_request_before_merging/rule_explanation.md) — PR ke saath squash merge enforce karna
- [Block Force Pushes](./../_09_block_force_pushes/rule_explanation.md) — Rebase ke baad force push ke liye rule
