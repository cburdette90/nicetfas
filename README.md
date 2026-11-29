# NICET Fire Alarm Systems Level I Practice Exam

Practice app for NICET Fire Alarm Systems (FAS) Level I, built like the nicet3, ENSLD, ISSAP, AZ-900, and NGFW apps. Weighted to the current Level I content outline (exams released March 25, 2024).

| Domain | Outline weight | Bank | Per full exam |
|---|---|---|---|
| 1.1 Installation | 44-54% | 138 | 42 |
| 1.2 Maintenance | 40-50% | 90 | 38 |
| 1.3 Submittal Preparation and System Layout | 1-11% | 30 | 5 |

- **Full exam**: 85 questions, 110 minutes, like the real one. NICET style by default: timed, move back and forth, flag, scored at the end. Switch to Study for no timer and answers as you go.
- **Calculations**: 30 worked problems (voltage drop, max NAC run length, battery sizing with 20% margin, NAC and amplifier loading, strobe candela, corridor strobe count, heat detector spacing, audibility, dB math, conduit fill, scale reading, Ohm's law).
- **5-question test, quick practice, domain drills, missed questions**: 5, 10, 20, 50, or all, unseen first.
- Offline PWA with backup/restore of progress.

References the exam is built on: NFPA 72 (2022) and NFPA 70 (2020) on screen, Ugly's Electrical References (2020) allowed in the test center, plus OSHA 29 CFR 1910 and 1926, Red Cross First Aid/CPR/AED, and Bukowski's Fire Alarm Signaling Systems as study references.

Heads up: NICET is moving FAS to NFPA 72 (2025) with updated exams on April 19, 2027. Level I stays 85 questions / 110 minutes and the draft outline keeps the same weights, but code-specific answers may need a pass after that.

## Files

- `index.html`: the app
- `bank/d1a.js`, `bank/d1b.js`, `bank/d2a.js`, `bank/d2b.js`, `bank/d3.js`: questions (`{id, d, c, q, o, a, e}`; `c:1` marks calculation items, `a` is an array of correct option indexes, match items use `t:"m"`, `items`, `cats`)
- `sw.js`, `manifest.webmanifest`, `icon-*.png`: offline support and install

Host with GitHub Pages (Settings > Pages > deploy from branch `main`, root).

Questions are original study material, not exam dumps. Check anything critical against the code books.
