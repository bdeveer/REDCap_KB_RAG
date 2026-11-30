

**Data Entry — Computer Adaptive Tests (CAT)**

| **Article ID** | [RC-DE-07 — Computer Adaptive Tests (CAT)](RC-DE-07_Computer-Adaptive-Tests.md) |
|---|---|
| **Domain** | Data Entry |
| **Applies To** | Projects containing CAT or auto-scoring instruments; study staff and survey respondents |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — CAT and auto-scoring instrument behaviour checked against source code; pages not re-captured |
| **Prerequisite** | [RC-DE-02 — Basic Data Entry](RC-DE-02_Basic-Data-Entry.md) |
| **Version** | 1.1 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-DE-02 — Basic Data Entry](RC-DE-02_Basic-Data-Entry.md); [RC-SURV-01 — Surveys – Basics](RC-SURV-01_Surveys-Basics.md); [RC-DE-08 — Field Comment Log](RC-DE-08_Field-Comment-Log.md); [RC-MOB-01 — REDCap Mobile App](RC-MOB-01_REDCap-Mobile-App.md); [RC-CC-06 — Control Center: Modules & Services Configuration](RC-CC-06_Control-Center-Modules-and-Services.md) |
| **Synonyms** | what is a computer adaptive test in redcap; why do cat questions change every time; cat instrument read-only on data entry form; how do i administer a promis cat to a participant; adaptive questionnaire shows different questions; can i edit a submitted cat response; auto-scoring instrument promis t-score; computer adaptive test survey behavior; why does this measure ask different questions |

---

## 1. Overview

This article explains Computer Adaptive Tests (CATs) and auto-scoring instruments in REDCap — what they are, how they are administered, what they store, and what to expect from them. CATs are a special class of validated measurement instruments that dynamically adjust which questions are displayed based on the answers given. Two practical differences from a standard instrument matter most:

- **A CAT is completed only as a survey.** The respondent (or a staff member who opens the survey for them) answers it in survey mode. On the data entry form its fields are read-only.
- **A CAT presents a different set of questions on every administration.** This is by design and is not an error.

---

## 2. Key Concepts & Definitions

**Computer Adaptive Test (CAT)**

A validated psychometric instrument that selects and presents questions dynamically based on the respondent's previous answers. The algorithm identifies the most informative next question given current responses, allowing the instrument to estimate a score accurately with fewer total questions than a fixed-length form.

**Auto-Scoring Instrument**

A related type of PROMIS-style instrument with a fixed set of questions (no adaptive selection). Every respondent answers the same items, and the instrument is scored once, at the end. Auto-scoring instruments follow the same rules as CATs in REDCap: survey-only completion, read-only on the data entry form, and no per-item scores.

**PROMIS (Patient-Reported Outcomes Measurement Information System)**

A widely used framework for patient-reported outcome measures developed by the NIH. Many of the CAT instruments available in REDCap are from the PROMIS library, including measures of physical function, fatigue, pain, and emotional health.

**Adaptive Algorithm**

The scoring and question-selection logic that runs behind the scenes during a CAT administration. As each answer is recorded, the algorithm selects the next most informative question from the item bank. Respondents and staff do not interact with the algorithm directly — it operates automatically.

**Item Bank**

The full pool of questions from which the adaptive algorithm draws during a CAT administration. A respondent typically sees only a subset of the item bank in any given session.

---

## 3. What to Expect When a CAT Is Administered

#### 3.1 Survey-Only Completion

CATs and auto-scoring instruments can only be completed as a survey. The respondent takes it through a survey link or invitation, or a staff member opens the survey for them on site (for example with **Open survey** from the data entry form's survey options). If you open the instrument as a normal data entry form, all of its fields are read-only and a banner explains that the instrument must be completed as a survey.

Other requirements:

- **The record must already exist.** Create the record (for example by completing an earlier instrument) before administering the CAT.
- **Not available in the REDCap Mobile App.** CATs cannot be completed in the app — see [RC-MOB-01 — REDCap Mobile App](RC-MOB-01_REDCap-Mobile-App.md). Plan an online survey administration instead.

#### 3.2 Variable Question Sets

Unlike a standard instrument, which presents the same questions in the same order every time, a CAT presents a personalized subset of questions determined in real time by the respondent's answers. As a result:

- The number of questions presented may differ across administrations for the same participant.
- The specific questions displayed may differ across administrations.
- Two different participants filling out the same instrument on the same day may see entirely different question sets.

This variability is intentional and is how the instrument achieves measurement efficiency. It is not an error, a display problem, or a sign that something has gone wrong.

#### 3.3 Answering a CAT

The respondent picks one answer per question, as with any single-choice question. The survey shows **one question per page**: select the answer, then click the button to go to the next page, and the algorithm chooses the next question. Continue until the instrument signals completion.

In the survey settings, **Allow participants to skip questions?** defaults to **No**, so each question must be answered before moving on.

> **Important:** A CAT survey has no **Back** button, and earlier answers cannot be changed. The adaptive algorithm has already used each answer to choose the questions that followed.

#### 3.4 Completion

The CAT instrument determines when enough information has been gathered to produce a reliable score. It will signal completion automatically. The respondent does not need to answer every question in the item bank — only the questions the algorithm presents.

#### 3.5 What Is Stored

| Data | Where it is stored |
|---|---|
| Final score | The first fields of the instrument hold the final **T-score** and its **standard error**. |
| Item responses (adaptive CATs) | Each question that was presented stores the response, together with item-level values: the score estimate and standard error after that item, and the position in which it was asked. Questions that were not presented stay blank. |
| Item responses (auto-scoring instruments) | Each response is stored; the instrument is scored once at the end, so there are no item-level scores. |

#### 3.6 After Submission

A submitted CAT cannot be edited. **Edit Response** is not offered for it, and data imports cannot change CAT fields. If an administration has a problem (for example the wrong participant answered, or the respondent misunderstood the questions), document it with a field comment (see [RC-DE-08 — Field Comment Log](RC-DE-08_Field-Comment-Log.md)) and follow your study protocol — for example, by re-administering the measure at a new event or instance.

---

## 4. Common Questions

**Q: The CAT instrument showed my participant different questions than it showed a previous participant. Is something broken?**

**A:** No. CAT instruments are designed to present different question sets to different respondents. The adaptive algorithm selects questions based on each individual's answers, so no two administrations are identical. This is the mechanism that makes the instrument efficient.

**Q: The CAT showed fewer questions today than it did last time for the same participant. Is that normal?**

**A:** Yes. The number of questions presented in a CAT administration varies depending on how the algorithm estimates the respondent's score as questions are answered. Fewer questions may be needed when responses are consistent and the algorithm reaches a reliable estimate quickly.

**Q: Why are the CAT fields greyed out when I open the instrument on the data entry form?**

**A:** CATs and auto-scoring instruments can only be completed as a survey, so on the data entry form their fields are read-only and a banner says so. To administer it in person, open the survey for the participant (for example with **Open survey**), or send them the survey link.

**Q: Can I go back and change an answer during a CAT administration?**

**A:** No. The CAT survey has no Back button, and a submitted CAT cannot be edited — Edit Response is not offered and data imports cannot change CAT fields. If an answer is known to be wrong, document the problem with a field comment and follow your protocol (for example, re-administer the measure).

**Q: Can I modify a CAT instrument in the Online Designer?**

**A:** No. CAT and auto-scoring instruments are validated measures; their questions and fields cannot be edited in the Online Designer.

**Q: What is PROMIS and why does the CAT reference it?**

**A:** PROMIS (Patient-Reported Outcomes Measurement Information System) is a collection of validated patient-reported outcome measures developed by the NIH. Many REDCap CAT instruments, including the ASCQ-Me and various physical and emotional health measures, are drawn from the PROMIS library.

**Q: Does a CAT instrument require an internet connection to function?**

**A:** Yes. CAT instruments rely on real-time communication with an external scoring server to run the adaptive algorithm. If the connection to that server is unavailable, the instrument will not function properly. Verify connectivity before beginning a session that includes a CAT. Note also that CATs cannot be completed in the REDCap Mobile App.

---

## 5. Common Mistakes & Gotchas

**Assuming something is wrong when the question set changes.** Staff unfamiliar with CATs sometimes report a "bug" when they notice different questions across administrations. This is expected behavior, not an error. Brief all study staff about CAT behavior before project launch.

**Trying to enter a CAT on the data entry form.** The fields are read-only there. Plan for survey administration — a survey invitation, a survey link, or opening the survey for the participant on site — and make sure the record exists first.

**Expecting to fix answers afterwards.** There is no Back button and no Edit Response for a CAT, and imports cannot change its fields. If a participant answers incorrectly, note the issue in the field comment log and follow your protocol (for example, re-administer).

**Attempting to complete a CAT without a reliable internet connection.** CAT instruments communicate with an external server in real time. Offline or restricted-network environments will prevent the instrument from working. Always confirm connectivity before beginning a CAT administration.

---

## 6. Administrator Configuration

CAT instruments require two system-level prerequisites configured by a REDCap administrator:

1. **Computer Adaptive Tests (CATs) and Auto-Scoring Instruments must be enabled** — This feature toggle is in the Control Center under System Configuration → Modules/Services Configuration (see **[RC-CC-06 — Control Center: Modules & Services Configuration](RC-CC-06_Control-Center-Modules-and-Services.md)**). When disabled, CAT instruments cannot be added to projects, and existing ones show as plain instruments that do not adapt or score.
2. **Outbound network access to the Assessment Center API** — The CAT scoring algorithm communicates with a third-party API hosted by Vanderbilt University at `https://www.redcap-cats.org/promis_api/`. The REDCap server must be able to reach this URL. Data sent to the service is de-identified and cannot be linked to individual respondents.

If CAT instruments are unavailable in your instance, or if a CAT fails to load or score correctly, contact your REDCap administrator to verify these system-level settings.

> **See also:** [RC-CC-06 — Control Center: Modules & Services Configuration](RC-CC-06_Control-Center-Modules-and-Services.md)

---

## 7. Related Articles

- [RC-DE-02 — Basic Data Entry](RC-DE-02_Basic-Data-Entry.md) (foundational data entry skills)
- [RC-SURV-01 — Surveys – Basics](RC-SURV-01_Surveys-Basics.md) (CATs are always completed as a survey)
- [RC-DE-08 — Field Comment Log](RC-DE-08_Field-Comment-Log.md) (how to document issues encountered during a CAT administration)
- [RC-MOB-01 — REDCap Mobile App](RC-MOB-01_REDCap-Mobile-App.md) (CATs are not available in the app)
- [RC-CC-06 — Control Center: Modules & Services Configuration](RC-CC-06_Control-Center-Modules-and-Services.md) (system-level CAT module enablement)
