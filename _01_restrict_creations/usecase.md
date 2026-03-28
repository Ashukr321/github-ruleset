# 🔒 Restrict Creations — Use Cases

## Kab Use Karna Hai Ye Rule?

### ✅ Use Case 1: Main Branch Ko Protect Karna
**Scenario:** Tumhare team mein 10 developers hain. Tum nahi chahte ki koi bhi randomly nayi branch banaye jo `main` ya `production` ke naam se milti-julti ho.

**Problem bina rule ke:**
- Koi developer galti se `main-backup` ya `main-test` bana de
- Confusion ho jaata hai ki konsa `main` asli hai
- CD pipeline galat branch pe chal jaaye

**Solution:** `Restrict Creations` enable karo — ab sirf bypass list wale log hi matching branches bana payenge.

---

### ✅ Use Case 2: Release Branches Ko Control Karna
**Scenario:** Tumhara project release-based hai (jaise `release/v1.0`, `release/v2.0`). Tum chahte ho ki sirf Release Manager hi nayi release branch create kare.

**Kyu zaruri hai:**
- Agar koi junior developer `release/v1.1-test` bana de toh CI/CD pipeline confuse ho sakti hai
- Release process disciplined rehna chahiye

---

### ✅ Use Case 3: Feature Branch Naming Convention
**Scenario:** Team ne decide kiya ki branches ka naam `feature/*`, `bugfix/*`, `hotfix/*` pattern follow kare. Tum wildcard se matching branches pe restriction laga sakte ho.

---

### ✅ Use Case 4: Open Source Projects
**Scenario:** Agar tumhara repo public hai aur koi bhi fork karke contribute kar sakta hai, toh tum protected branch patterns define kar sakte ho taaki koi unauthorized branch na bana sake.

---

## ⚡ Quick Summary

| Situation | Restrict Creations Lagao? |
|-----------|:------------------------:|
| Team mein bahut log hain | ✅ Haan |
| Release process controlled chahiye | ✅ Haan |
| Solo project hai | ❌ Zaruri nahi |
| Open source repo | ✅ Haan |
| Branch naming enforce karna hai | ✅ Haan |
