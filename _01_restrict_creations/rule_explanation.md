# 🔒 Restrict Creations — Rule Explanation

## Ye Rule Kya Karta Hai?

**"Restrict Creations"** ka matlab hai ki **sirf wahi log new branches ya tags create kar sakte hain** jo bypass list mein hain. Baaki sab ke liye branch banana blocked ho jaata hai (jo matching refs mein aate hain).

> 🎯 **Simple bhasha mein:** Socho ki tumhare ghar ka main gate hai. Restrict Creations matlab — sirf jinke paas key hai (bypass list wale) wahi andar aa sakte hain (nayi branch bana sakte hain). Baaki log bahar hi rahenge!

---

## ⚙️ Kaise Kaam Karta Hai?

```
Step 1: Tum ek ruleset banate ho
Step 2: Target branches define karte ho (jaise `main`, `release/*`)
Step 3: "Restrict Creations" checkbox enable karte ho
Step 4: Bypass list mein authorized log add karte ho
Step 5: Save karo ✅
```

### Flow Diagram:
```
Developer tries to create branch
        │
        ▼
  Does it match target pattern?
        │
   ┌────┴────┐
   │ YES     │ NO
   ▼         ▼
Is user in    ✅ Allowed
bypass list?  (no restriction)
   │
┌──┴──┐
│ YES │ NO
▼     ▼
✅    ❌
Allow Block
```

---

## 🛠️ Kaise Set Karna Hai? (Step by Step)

### Step 1: Settings mein jaao
Repository → **Settings** → **Rules** → **Rulesets**

### Step 2: New Ruleset banao
Click on **"New ruleset"** → Select **"New branch ruleset"**

### Step 3: Basic info fill karo
- **Ruleset Name:** `protect-main-creation` (ya kuch bhi meaningful)
- **Enforcement status:** `Active` (ya pehle test ke liye `Disabled`)

### Step 4: Target branches set karo
- **Add target** → Choose pattern like:
  - `Default branch` (main)
  - `Include by pattern` → `release/*`

### Step 5: Rule enable karo
- ☑️ **Restrict creations** checkbox pe tick karo

### Step 6: Bypass list set karo (optional but recommended)
- **Add bypass** → Roles/Teams/Apps add karo:
  - `Repository admin`
  - `Organization admin`
  - Specific teams like `release-managers`

### Step 7: Save karo
**"Create"** button pe click karo → Done! 🎉

---

## 📝 Important Points

| Point | Detail |
|-------|--------|
| **Default state** | Disabled (tum manually enable karte ho) |
| **Kya affect hota hai** | Sirf matching branch patterns |
| **Bypass list** | Admin, org admin, specific teams/apps |
| **Rollback** | Easily disable ya delete kar sakte ho |
| **Impact** | Non-bypass users ko `403 Forbidden` milega create pe |

---

## ⚠️ Dhyan Rakhne Wali Baatein

1. **Bypass list zarur set karo** — Warna tum bhi locked ho jaoge!
2. **Pehle `Disabled` mode mein test karo** — Taaki kisi ka kaam na ruke
3. **Wildcard patterns samajho** — `release/*` matlab sab branches jo `release/` se shuru hoti hain
4. **Ye rule sirf creation block karta hai** — Existing branches pe koi effect nahi

---

## 🔗 Related Rules
- [Restrict Updates](./../_02_restrict_updates/rule_explanation.md) — Branch mein push block karna
- [Restrict Deletions](./../_03_restrict_deletions/rule_explanation.md) — Branch delete hone se rokna
