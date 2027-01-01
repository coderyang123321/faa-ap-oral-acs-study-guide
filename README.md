# FAA A&P Oral & Practical (O&P) Study Guide — 2027 `FAA-S-ACS-1` Reference

A concise, citation-backed technical reference for U.S. FAA Airframe & Powerplant (`A&P`) mechanic applicants preparing for their Designated Mechanic Examiner (`DME`) Oral & Practical (`O&P`) checkride under **`FAA-S-ACS-1`** (Aviation Mechanic General, Airframe, and Powerplant Airman Certification Standards).

> **Interactive Tools & Full Code Bank**
> - **Free PSI AKTR & ACS Code Decoder** (upload photo/PDF or paste missed written codes): https://aporaltest.com/acs-code-decoder
> - **Oral Question Count & 70% Pass Calculator** (MTG formula): https://aporaltest.com/oral-exam-calculator
> - **All 40 FAA-S-ACS-1 Chapter Oral Hubs** (cited questions + live DME grading): https://aporaltest.com/subjects · [`FAA-S-ACS-1-40-SUBJECTS.md`](./FAA-S-ACS-1-40-SUBJECTS.md)
> - **All 31 Hands-On Practical Project Guides & 62 Bench Verbals**: https://aporaltest.com/practical-projects · [`FAA-S-ACS-1-31-PRACTICAL-PROJECTS.md`](./FAA-S-ACS-1-31-PRACTICAL-PROJECTS.md) · https://aporaltest.com/practical-verbal-questions
> - **Post-Written O&P Study Guides**:
>   - https://aporaltest.com/how-to-study-for-ap-oral-and-practical-exam (7-Day vs. 30-Day Post-Prepware Plan)
>   - https://aporaltest.com/jeppesen-vs-asa-ap-oral-study-guide (Jeppesen vs. ASA 2027 Comparison)
>   - https://aporaltest.com/ap-oral-exam-non-native-english-esl-guide (ESL & Spoken Confidence Guide)
>   - https://aporaltest.com/8610-2-ap-oral-prep (Military & FAA Form 8610-2 Experience Route)
> - **Part 147 Free 5-Min Classroom Projector Warm-Up (No Login + Live QR Code)**: https://aporaltest.com/schools/class-activity
> - **General / Airframe / Powerplant Oral Question Banks**:
>   - https://aporaltest.com/general-oral-questions
>   - https://aporaltest.com/airframe-oral-questions
>   - https://aporaltest.com/powerplant-oral-questions
> - **Free Printable 1-Page High-Yield Numbers & 14 CFR Trap Sheet**: https://aporaltest.com/study-guide

---

## 1. How the FAA Mechanic Test Generator (`MTG`) Builds Your Oral Exam

Under the current `FAA-S-ACS-1` oral testing system, a DME does **not** invent a random oral test from scratch. Instead, the FAA Mechanic Test Generator produces a unique closed-book oral deck for each section (**General**, **Airframe**, **Powerplant**) using a deterministic formula:

```text
Section Oral Questions = 4 Baseline Questions + 1 Question per Distinct Missed Written AKTR Code
```

### Key Rules Candidates Often Misunderstand
1. **Even a 100% written score still gets 4 baseline oral questions** per rating section.
2. **Minimum passing bar is 70%** per section (rounded up for required correct answers).
3. **Practical projects are open-book, EXCEPT for 2 mandatory verbal questions per project** asked at the bench across the 31 practical areas (9 General, 11 Airframe, 11 Powerplant = 62 total bench verbal checks). Failing the verbal checks can fail a clean hands-on project.

### Quick 70% Pass-Bar Table (Per Section)

| Distinct Missed AKTR Codes | Total Oral Questions | Minimum Correct (70%) | Max Allowed Misses |
|---:|---:|---:|---:|
| 0 | 4 | 3 | 1 |
| 2 | 6 | 5 | 1 |
| 4 | 8 | 6 | 2 |
| 6 | 10 | 7 | 3 |
| 8 | 12 | 9 | 3 |
| 10 | 14 | 10 | 4 |
| 12 | 16 | 12 | 4 |
| 15 | 19 | 14 | 5 |
| 18 | 22 | 16 | 6 |
| 21 | 25 | 18 | 7 |

Need to parse your exact PSI Airman Knowledge Test Report (`AKTR`) codes? Paste the raw text into the free calculator at https://aporaltest.com/oral-exam-calculator.

---

## 2. Top 15 High-Frequency DME Oral & Bench Verbal Traps

| # | Area | Exact DME Question / Concept | High-Yield Answer & Reference | Common Fail Trap |
|---:|---|---|---|---|
| 1 | **14 CFR § 91.417** | Who is legally responsible for retaining aircraft maintenance records? | The **aircraft owner or operator** (`14 CFR § 91.417`). The mechanic only makes/signs the entry (`§ 43.9`). | Answering *"the A&P mechanic"* or *"the repair station."* |
| 2 | **14 CFR § 43.9** | What 4 items must appear in a maintenance logbook return-to-service entry? | Description of work (or approved data ref), completion date, name of person performing work, and signature + certificate type & number of approver. | Forgetting **certificate type** (`A&P`) or **completion date**. |
| 3 | **14 CFR § 21.181** | What is FAA Form 8100-2 and when does it expire? | **Standard Airworthiness Certificate**. Remains valid **indefinitely** while maintained per Parts 43 & 91 and U.S.-registered. | Saying *"every 12 months"* or *"at each annual inspection."* |
| 4 | **14 CFR § 65.81 / § 65.95** | Can an A&P without an IA perform a 100-hour inspection? An annual inspection? | **100-hour: Yes (A&P).** **Annual: No — requires an IA** (`§ 65.95`). An A&P also cannot approve a major repair/alteration for return to service without an IA (`Form 337`). | Mixing up 100-hour vs. annual privileges or major vs. minor repairs. |
| 5 | **Weight & Balance (`FAA-H-8083-1B`)** | How do you calculate CG when adding or removing equipment? | `New CG = (Old Total Moment ± Added/Removed Moment) / (Old Weight ± Weight)`. Moment = `Weight × Arm`. | Forgetting negative arm signs ahead of the datum. |
| 6 | **Sheet Metal (`AC 43.13-1B`)** | Decode rivet **`AN470AD5-6`**. | `AN470` = Universal head; `AD` = 2117-T4 aluminum alloy (dimple on head); `5` = `5/32"` diameter; `-6` = `6/16"` (`3/8"`) grip/shank length. | Mixing `1/32"` (diameter) with `1/16"` (length), or confusing flush `AN426` overall length vs. `AN470` under-head length. |
| 7 | **Rivet Layout (`AC 43.13-1B`)** | Minimum edge distance, rivet pitch, and transverse pitch? | Edge distance: **`2D` min** (`2D–4D`); Rivet pitch: **`3D` min** (`4D–6D` typical); Transverse pitch: **`75%` of rivet pitch** (`≥ 2.5D`); Shop head: **`1.5D` width × `0.5D` height**. | Reversing `2D` edge distance and `3D` pitch. |
| 8 | **Hydraulics (`AM.II.E.S10`)** | Why do aircraft brakes feel spongy, and how do you bleed them? | **Trapped air** in the hydraulic lines. Pressure-bleed **bottom-to-top** (caliper bleed valve up to reservoir) because air rises. | Bleeding top-down or missing **fluid/seal compatibility** (`MIL-PRF-5606` mineral = Buna-N/Neoprene; `Skydrol` phosphate ester = EPR/Butyl). |
| 9 | **Fluid Lines (`AC 43.13-1B`)** | What flare angle is used on AN aircraft rigid tubing, and how are rigid vs. flex hoses sized? | **`37°` AN flare** (never `45°` automotive!). **Rigid tubing = Outside Diameter (`OD`) in `1/16"` increments**; **Flexible hose = Inside Diameter (`ID`) in `1/16"` increments**. | Mixing `37°` vs `45°` or sizing flexible hose by OD. |
| 10 | **Airframe Structures (`AM.II.A.K2`)** | Name the 5 basic stresses acting on aircraft structures. | **Tension, compression, torsion, shear, and bending** (plus **bearing** at riveted joints). | Hesitating with *"I think..."* or omitting torsion/shear. |
| 11 | **Magneto Safety (`AM.III.F.K10`)** | If a magneto P-lead wire breaks or disconnects, is the magneto dead or hot? | **HOT (live)!** Aircraft magnetos are self-contained and only shut off when the P-lead grounds the primary circuit. | Applying automotive battery-ignition intuition. |
| 12 | **Magneto Run-Up Follow-Up** | Switching BOTH → LEFT shows **zero RPM drop**. Which mag has an open P-lead, and how do you shut down? | The **RIGHT** magneto failed to ground (stays live). Shut down strictly with **idle cutoff (mixture)** — never trust the key switch! | Picking the wrong side or trying to shut off with the ignition switch. |
| 13 | **Turbine Engines (`FAA-H-8083-32B`)** | What happens to EGT, EPR, and fuel flow with a fouled axial-flow compressor? | **EGT rises** (higher temp), **EPR drops**, **RPM drops**, and fuel control adds more fuel to hold speed — risking hot section damage. | Guessing EGT drops because less air enters. |
| 14 | **Constant-Speed Propellers** | What blade angle (pitch) is used for takeoff, and why? | **Low pitch / High RPM** so the engine develops maximum rated horsepower and thrust for takeoff. | Confusing high pitch (cruise) with high RPM (takeoff). |
| 15 | **NDT Dye Penetrant (`AM.I.K.S5`)** | Why is dwell time critical before wiping excess dye penetrant? | Allows capillary action enough time to draw penetrant deep into surface-opening cracks; wiping early or washing aggressively removes dye from flaws. | Using dye penetrant to look for **subsurface** cracks (it only detects surface-open discontinuities). |

---

## 3. Study Workflow That Eliminates Checkride Freeze-Ups

Most A&P candidates score 85–95% on Prepware multiple-choice tests and still freeze when a DME stares across the table and asks an open-ended question without A/B/C choices.

1. **Pull your exact PSI AKTR missed codes** and calculate your section oral length at https://aporaltest.com/oral-exam-calculator.
2. **Practice speaking answers out loud** (never start with *"I think..."* or *"maybe..."* — veteran DMEs immediately follow up on hedging).
3. **Review all 62 practical shop verbal checks** at https://aporaltest.com/practical-verbal-questions so a missed verbal check never fails clean hands-on wrenching.

---

## 4. Free 2027 `FAA-S-ACS-1` Flashcard Decks (Anki · Quizlet · Knowt) & Visual Cheat Sheets

All 222 high-yield oral and practical bench verbal flashcards below are free, public, and tagged by exact `FAA-S-ACS-1` code with `14 CFR` / `FAA-H-8083` citations:

| Deck | Cards | Direct Anki `.apkg` | AnkiWeb Shared Deck | Quizlet | Knowt |
|---|---:|---|---|---|---|
| **General Oral — Top 50 DME Traps** | 50 | [Download `.apkg`](https://aporaltest.com/anki/01_faa_ap_general_oral_top50.apkg) | [AnkiWeb](https://ankiweb.net/shared/info/1064218540) | [Quizlet](https://quizlet.com/1250525613/2026-faa-s-acs-1-ap-general-oral-exam-top-50-dme-traps-flash-cards/) | [Knowt](https://knowt.com/flashcards/275783b3-7c07-4a25-98e0-a2c0fcd50329) |
| **Airframe Oral — Top 55 DME Traps** | 55 | [Download `.apkg`](https://aporaltest.com/anki/02_faa_ap_airframe_oral_top55.apkg) | [AnkiWeb](https://ankiweb.net/shared/info/1992472778) | [Quizlet](https://quizlet.com/1250526009/2026-faa-s-acs-1-ap-airframe-oral-exam-top-55-dme-traps-flash-cards/) | [Knowt](https://knowt.com/flashcards/5cec9197-7da9-4ecb-8822-605c26512946) |
| **Powerplant Oral — Top 55 DME Traps** | 55 | [Download `.apkg`](https://aporaltest.com/anki/03_faa_ap_powerplant_oral_top55.apkg) | [AnkiWeb](https://ankiweb.net/shared/info/431969944) | [Quizlet](https://quizlet.com/1250526007/2026-faa-s-acs-1-ap-powerplant-oral-exam-top-55-dme-traps-flash-cards/) | [Knowt](https://knowt.com/flashcards/d9a4c02e-f9b5-4d12-99dc-843d6cdb7dd7) |
| **Practical Bench Verbal — All 62 Checks** | 62 | [Download `.apkg`](https://aporaltest.com/anki/04_faa_ap_62_practical_bench_verbal.apkg) | [AnkiWeb](https://ankiweb.net/shared/info/1378338681) | [Quizlet](https://quizlet.com/1250526555/2026-faa-s-acs-1-ap-practical-project-verbal-questions-all-62-shop-bench-checks-flash-cards/) | [Knowt](https://knowt.com/flashcards/14406012-b343-47e0-beda-674e30d06015) |

- **Visual 2027 A&P O&P Cheat Sheets (Pinterest Board)**: https://www.pinterest.com/yhq98111/2026-faa-ap-op-cheat-sheets-faa-s-acs-1/
- **Full Printable Trap Sheet + Direct `.apkg` Downloads**: https://aporaltest.com/study-guide

---

## Official FAA Source Documents
- `FAA-S-ACS-1`: [Aviation Mechanic General, Airframe, and Powerplant Airman Certification Standards (PDF)](https://www.faa.gov/sites/faa.gov/files/Aviation_Mechanic_Certification_Standards.pdf)
- `FAA MTG FAQs`: [Official FAA Mechanic Test Generator FAQs (PDF)](https://www.faa.gov/sites/faa.gov/files/Mechanic_Test_Generator_FAQs.pdf)
- `FAA AMT Companion Guide`: [Aviation Mechanic ACS Companion Guide (PDF)](https://www.faa.gov/sites/faa.gov/files/Amt_acs_companion_guide.pdf)
- `FAA-H-8083-30B`: Aviation Maintenance Technician Handbook — General
- `FAA-H-8083-31B`: Aviation Maintenance Technician Handbook — Airframe
- `FAA-H-8083-32B`: Aviation Maintenance Technician Handbook — Powerplant
- `AC 43.13-1B`: Acceptable Methods, Techniques, and Practices — Aircraft Inspection and Repair
- `14 CFR Parts 21, 39, 43, 65, and 91`

---

## 5. Complete 40-Subject `FAA-S-ACS-1` Index & TSV Flashcards in This Repo

- **All 40 FAA-S-ACS-1 Subjects & Handbook Chapters**: See [`FAA-S-ACS-1-40-SUBJECTS.md`](./FAA-S-ACS-1-40-SUBJECTS.md) (40 interactive chapter guides at https://aporaltest.com/subjects, or search all 1,184 live codes at https://aporaltest.com/acs)
- **All 31 Practical Shop Projects & 62 Mandatory Bench Verbals**: See [`FAA-S-ACS-1-31-PRACTICAL-PROJECTS.md`](./FAA-S-ACS-1-31-PRACTICAL-PROJECTS.md) (31 interactive guides at https://aporaltest.com/practical-projects)
- **Raw Importable Flashcard TSV Files** (Quizlet / Knowt / Anki compatible):
  - [`flashcards/01_faa_ap_general_oral_top50.tsv`](./flashcards/01_faa_ap_general_oral_top50.tsv) (50 General DME traps)
  - [`flashcards/02_faa_ap_airframe_oral_top55.tsv`](./flashcards/02_faa_ap_airframe_oral_top55.tsv) (55 Airframe DME traps)
  - [`flashcards/03_faa_ap_powerplant_oral_top55.tsv`](./flashcards/03_faa_ap_powerplant_oral_top55.tsv) (55 Powerplant DME traps)
  - [`flashcards/04_faa_ap_62_practical_bench_verbal.tsv`](./flashcards/04_faa_ap_62_practical_bench_verbal.tsv) (All 62 Practical Bench Verbal checks)
- **Full Structured Plain-Text Knowledge Corpus (`llms-full.txt`)**: https://aporaltest.com/llms-full.txt
- **ChatGPT for 2027 FAA A&P Oral Prep (5 Prompts & Hallucination Checklist)**: https://aporaltest.com/chatgpt-for-faa-ap-oral-exam
- **Full 2027 FAA A&P Simulator & Prep Comparison**: https://aporaltest.com/vs

---

## 6. 2027 FAA A&P Oral & Practical Prep Tools & Simulators Compared

Objective comparison of online AI oral simulators and traditional O&P study options under `FAA-S-ACS-1` (verified from public vendor documentation as of January 2027):

| Platform / Category | Pricing (USD) | Drill Modality | PSI AKTR Missed-Code Handling | Practical Bench Coverage | Best Fit |
|---|---|---|---|---|---|
| **APOralTest** (`aporaltest.com`) | Free (2 full mocks + 222 cards + 62 verbals, no login/card) · `$19.99`/7d or `$59`/60d one-time (no auto-renew) · `$39.99`/mo | Live AI voice DME (3 personas) + silent break-room typing mode (`0.9x` audio); 727 primary questions + 727 follow-ups (1,454 prompts), 1,749 rubric checkpoints, 100% of 484 K + 181 R codes (`1,184` total ACS) | Photo/PDF OCR upload or manual ACS code entry (`4 + missed codes` MTG builder) | All **62 mandatory practical project bench verbals** across 31 shop areas | Candidates 1–8 weeks out wanting spoken pressure, silent hangar drills, and a `$19.99` final-week all-ratings sprint pass |
| **DMEReady** (`dmeready.com`) | Free trial (3 short sessions) · `$29` single section or `$49` all 3 sections (60-day one-time pass; ~3 full-oral/day cap) | Dedicated browser AI voice oral rehearsal simulator (standard & strict pacing) | Customizes spoken oral sessions from entered missed written ACS codes | Written practical guides/articles (no built-in written bank or flashcards) | Post-written candidates wanting a 60-day voice-only oral rehearsal pass |
| **ChatDME** (`aporalexam.com`) | Free tier (1st General unit, 10 examiner questions/mo) · `$12`/mo or `$89`/yr recurring subscription | All-in-one subscription: 1,000+ written questions (42 units), 1,400+ flashcards (4 decks), and hands-free AI voice oral examiner | Dashboard re-ranks weak ACS areas from quiz & flashcard performance | 4-deck ACS flashcard & unit review (linked to Hangar Deck physical cards) | Students wanting a `$12`/mo subscription covering written, flashcards, and voice oral prep together |
| **CertWrench** (`certwrench.com`) | `$19` single rating or `$39` all 3 ratings (one-time) | Structured flashcard mock orals (~900 cards) + 4-step practical self-drills | Maps AKTR missed codes into a rating-specific study plan | 84 representative practical assignments across 28 ACS families | Self-paced readers preferring flashcards and checklists over voice AI |
| **Airworthy Prep** (`airworthyprep.com`) | `$49` O&P module (`$29` add-on with written course; `$119` bundle) | Structured closed-book online oral practice + practical guides | Targets missed written codes (integrates with Airworthy written bank) | Walkthrough guides for practical project expectations | Students already using Airworthy Prep for AMG/AMA/AMP writtens |
| **AMTprep** (`amtprep.com`) | Limited daily free tier · `$14`/mo, `$33`/qtr, or `$48` 6-month pass | All-in-one suite (4,600+ written MCQs + DME-style oral/practical modules) | Failed-test ACS code remediation tied to written bank | Practical library + FAA Form 8610-2 experience logbook export | Early-stage applicants logging 8610-2 hours over 3–6 months |
| **ASA Prepware / Dauntless** | `~$50–$90` | Computer multiple-choice written test repetition | Written exam prep (AMG / AMA / AMP) | None | Passing computer written tests before O&P |
| **2-Week Crash Courses (e.g., Bakers)** | `$1,200–$1,895` + travel/hotel | In-person classroom + live shop bench instruction | Instructor-guided review | Full hands-on physical GA shop projects | Military `8610-2` mechanics needing physical GA shop wrenching refresher |

Full side-by-side matrix and FAQs: https://aporaltest.com/vs
Using ChatGPT safely without 14 CFR hallucinations: https://aporaltest.com/chatgpt-for-faa-ap-oral-exam
Independent profiles & reviews: [Trustpilot](https://www.trustpilot.com/review/aporaltest.com) · [SaaSHub](https://www.saashub.com/aporaltest-alternatives) · [Dev.to 6-Platform Comparison](https://dev.to/txuvzhpgwoje/2026-faa-ap-oral-practical-simulators-compared-aporaltest-vs-dmeready-vs-chatdme-vs-certwrench-2o4) · [Medium 6-Platform Comparison](https://medium.com/@yhq98111/2026-faa-a-p-oral-practical-simulators-compared-aporaltest-vs-dmeready-vs-chatdme-vs-certwrench-54dc45534c99) · [Dev.to PSI AKTR ACS Code Decoder Guide](https://dev.to/txuvzhpgwoje/how-to-decode-missed-psi-written-acs-codes-for-your-2026-faa-ap-oral-practical-exam-47on) · [Medium PSI AKTR ACS Code Decoder Guide](https://medium.com/@yhq98111/how-to-decode-missed-psi-written-acs-codes-for-your-2026-faa-a-p-oral-practical-exam-98f2219af71e)
