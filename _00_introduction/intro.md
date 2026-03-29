# 📖 Introduction to GitHub Rulesets

## Ruleset Kya Hai? (What is Ruleset?)

**Ruleset** GitHub ka ek naya aur powerful feature hai jo purane "Branch Protection Rules" ko replace aur upgrade karta hai. Ruleset ka matlab hai — **ek group of rules** jo aap ek saath multiple branches ya poore repository pe apply kar sakte ho.

> 🛡️ **Asaan bhasha mein:** Ruleset ek "Security Guard" ki tarah hai jo aapke code ko galat changes, accidental deletion, ya bina review ke merge hone se rokta hai.

---

## Humein Rulesets Kyun Samajhna Chahiye? (Why Understand Rulesets?)

Rulesets ko samajhna isliye zaruri hai kyunki:

1.  **Purana vs Naya:** GitHub ab Branch Protection se move hokar Rulesets pe focus kar raha hai. Rulesets zyada flexible aur manage karne mein asaan hain.
2.  **Scalability:** Agar aapke paas 100 branches hain, toh har branch ke liye alag protection rule lagana mushkil hai. Ruleset se aap ek hi baar mein pattern (jaise `release/*`) use karke sabko protect kar sakte ho.
3.  **Layered Protection:** Aap ek hi branch pe multiple rulesets laga sakte ho. Jaise ek ruleset "Signed Commits" ke liye aur doosra "PR Reviews" ke liye.
4.  **Dry Run (Evaluation Mode):** Ruleset ko "Active" karne se pehle aap use "Evaluate" mode mein daal sakte ho. Isse aap dekh sakte ho ki rule lagne ke baad kya impact hoga, bina kisi ka kaam roke.

---

## Yeh Humari Kaise Help Karega? (How it Helps Us?)

Rulesets use karne ke fayde:

-   **Code Quality:** Jab tak code review nahi hoga ya tests pass nahi honge, koi merge nahi kar payega.
-   **Accident Prevention:** Koi galti se `main` branch delete nahi kar payega ya force push karke history kharab nahi kar payega.
-   **Consistency:** Poori team ke liye same rules apply honge, jisse workflow smooth rehta hai.
-   **Bypass Control:** Aap decide kar sakte ho ki kaun rules ko bypass kar sakta hai (jaise Admins ya CI/CD bots).
-   **Audit Log:** Aapko pata chalega ki kisne rules ko bypass kiya ya kab rules change hue.

---

## Agle Steps?

Is repository mein humne har ek rule ko detail mein cover kiya hai. Aap `_01_` se shuru karke ek-ek karke saare rules samajh sakte hain. Har folder mein aapko milega:
1.  **Rule Explanation:** Rule kya hai aur kaise set karein.
2.  **Use Case:** Real-world scenario jahan woh rule kaam aata hai.

Chalo, ruleset master bante hain! 🚀
