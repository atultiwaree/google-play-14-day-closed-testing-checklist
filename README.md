# Google Play 14-Day Closed Testing Checklist (2027)

An open-source operational checklist and Day 14 Production form template for personal Google Play developer accounts facing the **12 opted-in testers for 14 continuous days** closed testing requirement.

Maintained by [VariableX](https://variablex.app/) — real-device Android closed testing and QA.

## Quick Rules Recap

Personal Google Play developer accounts created after November 2023 must complete a closed test before applying for Production access:

- **Minimum testers:** 12 distinct testers opted in continuously.
- **Duration:** 14 consecutive days without active opt-ins dropping below 12.
- **Recommended starting cohort:** 18 to 20 physical Android phones (a 6 to 8 device buffer so normal dropouts never reset your 14-day clock).
- **Review signals:** Real installs across physical Android devices, periodic opens across multiple days, at least one meaningful build update, clean Android Vitals, and specific answers on the Day 14 Production questionnaire.

---

## Day-by-Day Checklist

### Day 0: Track & Google Group Setup

- [ ] Build and upload your signed `.aab` to **Testing > Closed testing** in Google Play Console.
- [ ] Create a public Google Group (for example `yourapp-beta@googlegroups.com`) with spam-safe permissions — see [GOOGLE_GROUP_SETUP.md](./GOOGLE_GROUP_SETUP.md).
- [ ] Link the Google Group under **Closed testing > Manage track > Testers > Google Groups** and click **Save changes**.
- [ ] Enable target countries under **Countries / regions** (include every country where your testers are located).
- [ ] Open **Publishing overview** and click **Send changes for review** (wait until Play Console approves the track before onboarding testers).
- [ ] Test your **Join on the web** URL (`https://play.google.com/apps/testing/<your.package.name>`) on a separate personal Google account to confirm it does not return `"App not available"`.

### Day 1: Onboard a Buffered Real-Device Cohort

- [ ] Onboard **18 to 20 physical Android phones** across multiple OEMs (Samsung, Xiaomi/Redmi, OnePlus, Vivo, Realme, Pixel) and Android versions (Android 12 to 16).
- [ ] Confirm testers join the Google Group first, then opt in using the exact same Google account on the Play Web Opt-in link, and install from Google Play.
- [ ] Verify Play Console’s Closed Testing dashboard displays **12+ opted-in testers** and starts the 14-day countdown.

### Days 2 to 6: Early Feedback & First Build Update

- [ ] Have testers open core flows on multiple days (onboarding, main actions, settings, edge cases).
- [ ] Collect real UI, layout, copy, performance, or crash observations (Play Console private feedback, Google Form, or WhatsApp).
- [ ] Fix at least 2 to 3 real items (small-screen text clipping, cold-start latency, permission prompts, or minor bugs).
- [ ] Bump `versionCode` and ship an updated `.aab` (for example `v1.0.1`) to the Closed Testing track.
- [ ] Ask testers to update to the new build.

### Days 7 to 13: Retention & Stability Check

- [ ] Monitor Play Console active opt-in count daily; replace any dropout immediately so active devices stay safely above 12.
- [ ] Check **Android Vitals** for crashes, ANRs, or excessive wake-ups.
- [ ] Optional: Ship a second polish build (`v1.0.2`) if testers caught additional issues.
- [ ] Compile a plain device matrix (phone models, Android versions, issues reported, fixes shipped) for Day 14.

### Day 14: Apply for Production

- [ ] Confirm Play Console shows **14 continuous days** completed and unlocks **Apply for Production**.
- [ ] Fill out all three sections of the Production questionnaire using concrete specifics — see [PRODUCTION_ACCESS_FORM_TEMPLATES.md](./PRODUCTION_ACCESS_FORM_TEMPLATES.md).
- [ ] Submit for review and keep your closed testing cohort installed until Google Play approves Production.

---

## Testing Approaches Compared

| Approach | Dropout risk | Play review safety | Feedback quality |
| --- | --- | --- | --- |
| Reddit / Telegram swap groups | High (Days 7 to 10) | Medium | Rarely detailed |
| Emulator / virtual farms | Low | High rejection risk | None |
| Rotated physical Android cohort | Low (buffered at 18 to 20) | High | Device matrix + UI notes |

---

## Companion Guides in This Repo

- [GOOGLE_GROUP_SETUP.md](./GOOGLE_GROUP_SETUP.md) — Exact Google Group privacy settings and fixing `"App not available"`.
- [PRODUCTION_ACCESS_FORM_TEMPLATES.md](./PRODUCTION_ACCESS_FORM_TEMPLATES.md) — Side-by-side weak vs. specific answers for Google Play’s Day 14 Production questionnaire.

## Full Web Guides & Free Tools

- [Interactive Checklist (GitHub Pages)](https://atultiwaree.github.io/google-play-14-day-closed-testing-checklist/)
- [Get 12 Testers for 14 Days on Google Play (18–20 Physical Phones)](https://variablex.app/12-testers-for-14-days)
- [Play14 Free Tool: Google Play Day 14 Production Form Answer Builder](https://variablex.app/tools/production-form-generator)
- [Testers Community Alternative: Closed Testing Options Compared (2027)](https://variablex.app/guides/testers-community-alternative)
- [Google Play 12 Testers for 14 Days: Practical Checklist (2027)](https://variablex.app/guides/google-play-12-testers-14-days)
- [Google Play Production Access Rejected ("More Testing Needed"): How to Fix It](https://variablex.app/guides/production-access-rejected-fix)
- [Google Play Production Access Form Answers: Real Examples (2027)](https://variablex.app/guides/google-play-production-access-form-answers)
- [How to Set Up a Google Group for Google Play Closed Testing](https://variablex.app/guides/google-group-setup-closed-testing)

---

*Need 18 to 20 physical Android phones opted in within 24 hours without emulators, swap groups, or Play Console logins? See [variablex.app](https://variablex.app/).*
