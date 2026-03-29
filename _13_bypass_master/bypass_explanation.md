# 🔓 Bypass Master — Everything about Bypass List

## Bypass Kya Hai? (What is Bypass?)

**Bypass** ka simple matlab hai — **Rule todne ki permission**. 
Jab aap koi ruleset lagate ho, toh woh sab pe apply hota hai. Lekin kuch log (jaise Admins ya CI/CD bots) aise hote hain jinhe urgent changes karne padte hain ya automation chalani padti hai. Unhe hum **Bypass List** mein daalte hain.

---

## 👥 Kaun Bypass Kar Sakta Hai? (Actors)

Bypass list mein aap in actors ko add kar sakte ho:

1.  **Repository Admin:** (Sabse common) Repo ke admins ko full control hota hai.
2.  **Organization Admin:** Poore organization ke admins.
3.  **Specific Teams:** Jaise `devops-team` ya `release-managers`.
4.  **GitHub Apps:** Jaise `github-actions` ya `dependabot`. Automation ke liye ye zaruri hai.
5.  **Specific Users:** Kisi individual developer ko access dena.

---

## ⚙️ Bypass Modes (The Real Magic)

Bypass set karte waqt, aapko 2 main modes milte hain:

### 1. **Always** (Hamesha ke liye)
-   **Meaning:** Yeh actor kabhi bhi rules ko ignore kar sakta hai.
-   **Use Case:** Emergency fixes ke liye ya CI bots ke liye jo directly commit karte hain.
-   **Risk:** Bahut high! Sirf trusted logo/apps ko hi ye mode dein.

### 2. **Pull Requests Only** (Sirf PR ke liye)
-   **Meaning:** Yeh actor rules ko bypass kar sakta hai, lekin **sirf PR ke through**. Woh direct push nahi kar payega, par PR create karke bina status checks ya bina reviews ke merge kar sakta hai.
-   **Use Case:** Senior developers jo code review karte hain lekin kabhi-kabhi bina wait kiye merge karna chahte hain.

---

## ❓ Bypass options ke actual meaning (Deep Dive)

Aapko ruleset dashboard pe ye options dikhenge:

| Option Name | Actual Meaning (Simple Bhasha Mein) |
| :--- | :--- |
| **Maintainer** | Jiske paas repo ka `Maintain` role hai. Woh rules bypass kar sakta hai. |
| **Write** | Jiske paas `Write` access hai. Inhe bypass dena thoda risky ho sakta hai. |
| **Admin** | Repo ka `Admin` role holder. Inhe sabse zyada permissions hoti hain. |
| **Enterprise Admin** | Agar aapki repo kisi Enterprise account mein hai, toh wahan ke admins. |

---

## 🛠️ Kaise Add Karein? (Step by Step)

1.  Apne **Ruleset** edit mode mein jaao.
2.  Niche scroll karke **"Bypass list"** section dhoondo.
3.  **"Add bypass"** button pe click karo.
4.  **Search** karo (Role, Team, ya App).
5.  Select karne ke baad, right side mein **Bypass mode** choose karo (`Always` ya `Pull requests only`).
6.  **Update** ya **Save** button dabao. ✅

---

## ⚠️ Expert Tips for Bypass Mastery

-   **Don't over-use:** Sabko bypass mat do, warna ruleset lagane ka fayda hi kya?
-   **Use Teams over Users:** Hamesha individual users ke bajaye Teams ko bypass do. Isse access manage karna asaan rehta hai.
-   **Actions/Apps are Important:** Agar aapke ruleset mein "Require status checks" enabled hai, toh GitHub Actions ko bypass list mein daalne ki zarurat ho sakti hai (agar woh code update karta hai).
-   **Review the Bypass List regularly:** Time-to-time check karo ki kaun-kaun bypass list mein hai. Agar koi team chhod gaya hai toh use hata do.

---

## 🔗 Related Concepts
- [Restrict Creations](./../_01_restrict_creations/rule_explanation.md) — Jahan bypass sabse zyada use hota hai.
- [Require Status Checks](./../_08_require_status_checks_to_pass/rule_explanation.md) — Is rule ko bypass karna common requirement hai.
