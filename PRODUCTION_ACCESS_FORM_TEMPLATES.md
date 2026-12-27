# Google Play Production Access Form Templates (Day 14)

Once your closed testing track completes 14 continuous days with 12+ opted-in testers, Google Play unlocks **Apply for Production**. Generic one-liners are a common cause of `"More testing needed"` rejections.

Full web guide: [variablex.app/guides/google-play-production-access-form-answers](https://variablex.app/guides/google-play-production-access-form-answers)

## Weak vs. Specific Answers

| Question | Weak answer (often rejected) | Specific answer (what reviewers expect) |
| --- | --- | --- |
| How did you recruit testers? | Friends and family tested the app. | Recruited 19 external Android testers via a public Google Group across Samsung, Xiaomi, OnePlus, Vivo, and Pixel devices on Android 13 to 16. |
| What feedback did you receive? | Everyone liked it and found no bugs. | Testers reported clipped labels on 6.1-inch screens, a slow cold start on Android 14, and unclear permission copy during first launch. |
| What changes did you make? | Fixed minor bugs and improved UI. | Shipped v1.0.1 and v1.0.2 to fix responsive text wrapping, defer non-essential init work on startup, and clarify the storage prompt. |

## Copy-Paste Templates (Adapt to Your Actual Releases)

> Note: Keep each response concise (~250 to 300 characters) and make sure version numbers match your actual Play Console release history.

### 1. About your closed test

**Recruitment:**
> We recruited 19 external Android testers via our public Google Group (`yourapp-beta@googlegroups.com`) covering Samsung, Xiaomi, OnePlus, Vivo, Realme, and Pixel phones across Android 13 to 16.

**Tester engagement:**
> Testers installed the closed testing release from Google Play, opened the app across multiple days over a 15-day window, exercised onboarding and core workflows, and updated to our mid-test bug-fix release.

**Feedback summary & collection method:**
> Feedback was collected via Play Console private feedback and a structured feedback form. Testers flagged small-screen text truncation, slow initial screen load on mid-range devices, and unclear permission messaging.

### 2. About your app

**Target audience & value:**
> Describe the exact user type and primary task in two plain sentences (avoid marketing buzzwords).

### 3. Production readiness

**Changes made during closed testing:**
> Based on tester feedback, we shipped v1.0.1 (fixed button wrapping on 6.1-inch displays and clarified permission dialogs) and v1.0.2 (optimized cold-start initialization and resolved a null-state crash on Android 14).

**How you decided the app is ready for Production:**
> All reported UI and onboarding issues were verified fixed in v1.0.2 across 18+ physical devices, Android Vitals shows 0% crash and ANR rates over the final 7 days, and core flows passed end-to-end checks.

## If You Were Rejected ("More Testing Needed")

See the full recovery checklist: [variablex.app/guides/production-access-rejected-fix](https://variablex.app/guides/production-access-rejected-fix)
