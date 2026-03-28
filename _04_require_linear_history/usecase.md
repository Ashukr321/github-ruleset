# 📏 Require Linear History — Use Cases

## Kab Use Karna Hai Ye Rule?

### ✅ Use Case 1: Clean Git History Chahiye
**Scenario:** Tumhari team ka git log dekhne mein aise lagta hai:
```
*   Merge branch 'feature/A' into main
|\
| * feat: add login
| * fix: typo
|/
*   Merge branch 'feature/B' into main
|\
| * feat: add dashboard
|/
```
Bahut cluttered aur confusing! Tum chahte ho ki history aise dikhe:
```
* feat: add dashboard
* feat: add login
* fix: typo
```

**Solution:** `Require Linear History` enable karo — ab merge commits allowed nahi honge, sirf squash merge ya rebase merge hoga.

---

### ✅ Use Case 2: Bisect Karna Easy Banana
**Scenario:** Production mein bug aaya — `git bisect` se find karna hai ki konse commit ne bug introduce kiya. Linear history mein ye bahut fast hota hai, merge commits mein confusing ho jaata hai.

---

### ✅ Use Case 3: Code Review Mein Clarity
**Scenario:** PR review ke time reviewer ko samajhna hai ki exactly kya changes aaye. Squash merge se ek clean commit aata hai jo easy to review hai.

---

### ✅ Use Case 4: CI/CD Pipeline Simplification
**Scenario:** Linear history se CI/CD pipelines simple rehte hain kyunki har commit independently test ho sakta hai bina merge conflict ke.

---

## ⚡ Quick Summary

| Situation | Require Linear History? |
|-----------|:------------------------:|
| Clean readable git log chahiye | ✅ Haan |
| Git bisect frequently use karte ho | ✅ Haan |
| Open source project with many contributors | ✅ Haan |
| Legacy project jahan merge commits already hain | ⚠️ Socho phir |
| Solo developer | ❌ Optional |
