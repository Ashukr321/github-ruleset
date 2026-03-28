# ✍️ Require Signed Commits — Rule Explanation

## Ye Rule Kya Karta Hai?

**"Require Signed Commits"** ka matlab hai ki **har commit pe GPG ya SSH signature hona zaroori hai.** Bina signed commits ko push nahi kar sakte matching branches pe.

> 🎯 **Simple bhasha mein:** Jaise koi official document pe sign karna padta hai taaki verify ho ki tumne hi likha hai — waise hi git commits pe digital sign karna padta hai!

---

## ⚙️ Kaise Kaam Karta Hai?

```
Developer pushes commit to protected branch
        │
        ▼
  Is commit signed with GPG/SSH key?
        │
   ┌────┴────┐
   │ YES     │ NO
   ▼         ▼
Is signature  ❌ Push
verified?     Rejected
   │
┌──┴──┐
│ YES │ NO
▼     ▼
✅    ❌
Push  Push
OK    Rejected
```

### Signature Types:
| Type | Tool | Difficulty |
|------|------|------------|
| **GPG** | GnuPG | Medium |
| **SSH** | SSH Key | Easy ⭐ |
| **S/MIME** | Certificate | Hard |

---

## 🛠️ Kaise Set Karna Hai?

### Part 1: Rule Enable Karo (GitHub pe)
1. Settings → Rules → Rulesets
2. Branch ruleset create/edit karo
3. ☑️ **"Require signed commits"** enable karo
4. Save karo ✅

### Part 2: GPG Key Setup Karo (Local machine pe)

#### Step 1: GPG key generate karo
```bash
gpg --full-generate-key
```
- RSA and RSA select karo
- 4096 bits
- Email wahi daalo jo GitHub pe hai

#### Step 2: GPG key ID find karo
```bash
gpg --list-secret-keys --keyid-format=long
```

#### Step 3: Git ko configure karo
```bash
git config --global user.signingkey YOUR_KEY_ID
git config --global commit.gpgsign true
```

#### Step 4: Public key GitHub pe add karo
```bash
gpg --armor --export YOUR_KEY_ID
```
Output copy karo → GitHub → Settings → SSH and GPG keys → New GPG key → Paste karo

#### Step 5: Signed commit karo
```bash
git commit -S -m "feat: signed commit example"
```

---

## 📝 Important Points

| Point | Detail |
|-------|--------|
| **Kya check hota hai** | GPG/SSH signature on each commit |
| **Verified badge** | GitHub pe ✅ "Verified" dikhta hai |
| **Setup required** | Har developer ko GPG/SSH key setup karni padegi |
| **CI/CD commits** | GitHub Actions ka bot automatically sign karta hai |
| **Old commits** | Purane unsigned commits pe koi effect nahi |

---

## ⚠️ Dhyan Rakhne Wali Baatein

1. **Team training zaroori** — Sab developers ko GPG key setup karna sikhao
2. **SSH signing easier hai** — GPG se zyada simple setup hai
3. **`git config commit.gpgsign true`** — Global set karo taaki har commit auto-sign ho
4. **CI/CD bots** — Unke liye bhi signing configure karo
5. **Key expiry** — GPG keys expire hoti hain, renew karna mat bhoolna!

---

## 🔗 Related Rules
- [Require PR Before Merging](./../_07_require_pull_request_before_merging/rule_explanation.md) — PR + signed commits = double security
- [Require Status Checks](./../_08_require_status_checks_to_pass/rule_explanation.md) — Code quality + authenticity
