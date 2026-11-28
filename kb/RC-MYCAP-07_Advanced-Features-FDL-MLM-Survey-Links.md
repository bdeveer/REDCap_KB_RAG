

**MyCap: Advanced Features — Form Display Logic, MLM, and Survey Links**

| **Article ID** | [RC-MYCAP-07 — MyCap: Advanced Features — FDL, MLM, and Survey Links](RC-MYCAP-07_Advanced-Features-FDL-MLM-Survey-Links.md) |
|---|---|
| **Domain** | MyCap Mobile App |
| **Applies To** | Projects with MyCap enabled; feature-specific version requirements noted per section |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — MyCap behaviour checked against source code; pages not re-captured |
| **Prerequisite** | [RC-MYCAP-02 — MyCap: Designing Instruments for MyCap](RC-MYCAP-02_Designing-Instruments-for-MyCap.md)|
| **Version** | 1.3 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-FDL-01 — Form Display Logic](RC-FDL-01_Form-Display-Logic.md); [RC-MLM-01 — Multi-Language Management](RC-MLM-01_Multi-Language-Management.md); [RC-MYCAP-03 — MyCap: Task Scheduling](RC-MYCAP-03_Task-Scheduling.md)|
| **Synonyms** | use form display logic in mycap; show or hide mycap tasks conditionally; translate the mycap app with multi-language management; embed a redcap survey link inside a mycap task; mycap advanced features fdl mlm survey links; conditional task display in the mycap app; combine translations and survey links in mycap; enable fdl support for the mycap app |

---

## 1. Overview

This article covers three advanced MyCap features that extend the base task-and-schedule model: Form Display Logic (FDL) for conditional task display, Multi-Language Management (MLM) for translating the app experience, and Survey Links for embedding REDCap surveys inside a MyCap task. Each feature has its own version requirements, configuration steps, and limitations specific to the MyCap context. These features can be combined — for example, an MLM-translated project can use Survey Links to return results, with FDL controlling when the results task appears.

---

## 2. Feature 1: Form Display Logic (FDL) in MyCap

#### 2.1 Overview

Form Display Logic (FDL) controls which tasks appear in a participant's MyCap task list based on conditions evaluated from the REDCap project data. FDL is a project-level feature — not MyCap-specific — but MyCap has additional constraints and limitations on how FDL behaves in the app context.

- **Minimum REDCap version:** v15.5.1
- **Configuration:** per condition, in the Form Display Logic dialog — tick **MyCap Tasks** under "Apply to" (see §2.5). There is no separate project-wide MyCap switch for FDL.

> **Note:** A condition affects the app only if **MyCap Tasks** is ticked for it. Conditions without that box ticked apply to data entry and surveys only.

#### 2.2 How FDL Works in MyCap

When FDL is enabled for MyCap, each instrument can have display logic that evaluates conditions from the REDCap project (e.g., responses to earlier tasks, data entered by study staff). If the condition is true, the task appears in the participant's app; if false, the task is hidden.

FDL conditions can reference:
- Fields in any instrument in the project (not just MyCap-enabled instruments).
- Data entered by the study team in REDCap (e.g., a flag set by a coordinator after reviewing data).
- Responses the participant has submitted through MyCap.

**Example use cases:**
1. Show a follow-up symptom task only if the participant reported a specific symptom in an earlier task.
2. Display a results task only after the study team has entered a score in REDCap.
3. Show a supplementary questionnaire only for participants in a specific study arm.
4. Use baseline responses to customize which tasks a participant sees throughout the study.
5. Gate the release of subsequent assessments until an earlier one is submitted.

#### 2.3 MyCap-Specific FDL Limitations

FDL behavior in MyCap differs from standard REDCap FDL in the following ways:

| Limitation | Details |
|---|---|
| Requires internet connection to evaluate | FDL conditions are evaluated against the REDCap server. The participant must be online when the app checks for available tasks. Offline evaluation is not supported. |
| Repeating instruments: use `[last-instance]` | When referencing a repeating instrument in an FDL condition, use the `[last-instance]` qualifier to reference the most recent instance. Without it, the logic may evaluate incorrectly. |
| Longitudinal projects: include arm name | In longitudinal projects, FDL expressions must include the event's arm name in the field reference syntax to correctly identify the event. |
| No Retroactive Completion for FDL-triggering tasks | Instruments that trigger FDL conditions cannot use the Retroactive Completion feature. If your workflow requires retroactive completion, do not use that instrument as an FDL trigger. |
| Infinite schedules on FDL-controlled tasks: test first | MyCap guidance discourages the Infinite schedule type on tasks governed by FDL. If you use one (for example, a results task — see §4.5), test it on a device with a test participant before launch. Otherwise prefer a One-Time, Repeating, or Fixed schedule. |
| Avoid user-based smart variables | The app, not a REDCap user, triggers the evaluation, so conditions using `[user-name]`, `[user-role-name]` and similar `[user-*]` smart variables are not meaningful for MyCap. Base MyCap conditions on record data. |

#### 2.4 FDL Publishing Behavior

**Most FDL changes do not require publishing.** Edits to the logic of existing MyCap conditions take effect the next time the participant's app syncs — no manual publish step is needed. The app refreshes its task list after each submission as well.

The exception: ticking **MyCap Tasks** on the first condition, or unticking it on the last one, switches FDL on or off for the app, and makes **Publish** active. Publish the MyCap version after that change.

For comparison: instrument changes (labels, choices, fields) do not need a MyCap publish either — they reach the app immediately in Development, or after the draft is approved in Production. MyCap task settings, schedules and App Settings changes do require publishing.

#### 2.5 Configuring FDL for MyCap

1. Open the **Online Designer** and click **Form Display Logic** (choose **Edit Form Display Logic**).
2. For each condition, tick **MyCap Tasks** under "Apply to". The option appears only when MyCap is enabled for the project. Once any condition applies to MyCap, MyCap uses only the conditions with MyCap ticked.
3. Configure the display conditions for each instrument. MyCap evaluates conditions at the first instance, so use `[last-instance]` when you need the latest repeating value. See [RC-FDL-01 — Form Display Logic](RC-FDL-01_Form-Display-Logic.md).
4. For MyCap-specific instruments, test using a test participant record (see [RC-MYCAP-08 — MyCap: Testing](RC-MYCAP-08_Testing-MyCap.md)

---

## 3. Feature 2: Multi-Language Management (MLM) in MyCap

#### 3.1 Overview

Multi-Language Management (MLM) allows projects to present MyCap content in multiple languages. Participants select their preferred language when they first join the app, and all translated content is displayed in their chosen language.

- **Minimum REDCap version:** v14.5.4
- **Minimum MyCap app version:** v2.1.0
- **Languages with a translated app interface:** 18 in REDCap 16.0.x; 21 in REDCap 17.x (see §3.2)

#### 3.2 Supported Languages

These are the languages for which the MyCap app itself (buttons, menus, built-in screens) has a translation:

| Language | Language ID |
|---|---|
| English | en-US |
| Italian | it-IT |
| Chinese (Simplified) | zh-CN |
| Hindi | hi-IN |
| Spanish | es-ES |
| Arabic | ar-SA |
| French | fr-FR |
| Bengali | bn-BD |
| Portuguese (Brazil) | pt-BR |
| Urdu | ur-PK |
| Japanese | ja-JP |
| Punjabi | pa-IN |
| German | de-DE |
| Korean | ko-KR |
| Filipino | fil-PH |
| Vietnamese | vi-VN |
| Haitian Creole | ht-HT |
| Ukrainian | uk-UA |
| Zulu *(17.x only)* | zu-ZA |
| Afrikaans *(17.x only)* | af-ZA |
| Czech *(17.x only)* | cs-CZ |

> **Note:** REDCap matches your MLM language ID to this list on the part before the hyphen (for example, `es` in `es-MX` matches Spanish). A language that is not on the list can still be used: your question and MyCap-tab translations are sent to the app, but the app's own interface stays untranslated.

> **Version caveat (≤16.0.x LTS):** **Zulu** (`zu-ZA`), **Afrikaans** (`af-ZA`) and **Czech** (`cs-CZ`) were added in 17.0.4, so a 16.0.x instance lists 18 languages. On 16.0.x you can still translate content into these languages, but the app interface will not be translated; upgrade to 17.x if a translated app interface matters for your study.

#### 3.3 All-or-Nothing Language Enabling for MyCap

In the standard REDCap MLM interface, you can enable different languages for different instruments. For MyCap, language enabling is **all-or-nothing**: when you enable a language for MyCap, it applies to all MyCap-enabled instruments in the project. You cannot enable a language for some MyCap tasks but not others.

#### 3.4 What Needs to Be Translated for MyCap

MLM translation for a MyCap project requires translating content in two tabs in the MLM interface:

**Forms/Surveys tab:**
- All field labels, options, and descriptive text for MyCap-enabled instruments.
- Standard REDCap MLM translation workflow applies.

**MyCap tab:**
- **App Title:** The project name displayed in the app.
- **Baseline Date Task:** The text shown to participants when they are prompted to enter their baseline date (if the project uses baseline date).
- **About pages:** Translated About page content.
- **Contacts:** Translated contact names and roles.
- **Links:** Translated link names and URLs (so a link can point to a language-specific page).
- **Tasks:** Task titles and instruction/completion step text, including the intended-use and instruction text of Active Tasks.

#### 3.5 Participant Language Selection

When a participant joins a MyCap project that has MLM enabled:
1. The app presents the list of available languages.
2. The participant selects their preferred language.
3. All translated content (instruments, App Settings content) is displayed in the chosen language.

The participant's language selection is stored in their record and persists across sessions. The participant can change their language from the app's settings.

> **Preventing language switching (15.6.0+).** A MyCap setting can **stop participants switching languages in the app**. It applies where MLM is active and MTB measures are available in both English and Spanish. The reason is measure comparability: a participant who completes some Mobile Toolbox measures in one language and some in another produces results that may not be directly comparable, so a study can lock the choice made at join time. The option sits in MyCap's additional settings, is on by default, appears only when the project has MTB tasks in both English and Spanish, and needs a publish after you change it.

#### 3.6 MLM Publishing Behavior

**MLM changes do not require publishing.** Saved translations reach the app automatically — immediately in Development, or after the draft is approved in Production — and participants see the updated content on their next app sync. No manual MyCap publish step is needed for MLM changes.

---

## 4. Feature 3: Survey Links in MyCap

#### 4.1 Overview

Survey Links allow you to embed a REDCap survey link inside a MyCap task. When a participant opens the task in the app, they are directed to a standard REDCap survey in their mobile browser, complete it, and return to MyCap. This feature enables capabilities that are not available natively in MyCap instruments.

- **Minimum REDCap version:** v15.8.4
- **Minimum MyCap app version:** v2.6.0

#### 4.2 Use Cases

**Use case 1: Data collection with calculated fields or piping**
MyCap instruments do not support calculated fields (all versions) and, before REDCap 17.6, do not support piping. By embedding a Survey Link in a MyCap task, you can direct participants to a standard REDCap survey where calculated fields and piping work normally. The survey collects the data; the participant returns to MyCap after completing it.

> **Version caveat (piping in MyCap):** In REDCap 16.0.x and 17.3.x LTS, the only piping a MyCap instrument resolves is `[survey-link:...]` in a field label; other field and smart-variable piping is not resolved in the app. REDCap 17.6 resolves piping and smart variables in MyCap field labels, field notes, choice labels, and instruction/completion steps. Check your version: on 17.6 you may not need a Survey Link just to show piped text; on LTS, use a Survey Link (or upgrade).

**Use case 2: Returning results to participants**
After the study team or an automated calculation generates a result (e.g., a composite score), that result can be piped into a REDCap survey and displayed to the participant via a Survey Link task. Because the REDCap survey supports piping, the participant sees their personalized result.

#### 4.3 Smart Variables for Survey Links

Two smart variables generate the link to include in the MyCap task:

| Smart Variable | Output |
|---|---|
| `[survey-link:instrument_name]` | Link to the specified survey; uses the survey's title as the link text |
| `[survey-link:instrument_name:Custom Text]` | Link to the specified survey with custom display text |

Replace `instrument_name` with the unique instrument name of the target survey.

Requirements:
- Put the smart variable in the **field label** of a MyCap field (REDCap 17.6 also resolves it in the field note).
- The target instrument must be **enabled as a survey**.
- The link is generated per participant when the app fetches its configuration, so it resolves only for participants who have joined the project in the app.

**Example:** To link to a survey named `results_display`:
```
[survey-link:results_display:View Your Results]
```

#### 4.4 Preventing Accidental Task Completion

When a participant opens a Survey Link task in MyCap, they may complete the survey and return to the task — then accidentally tap "Done" on the MyCap task before completing the survey. To prevent this:

**Add an Instruction Step** at the top of the MyCap instrument that contains the Survey Link. The Instruction Step reminds participants to complete the linked survey before marking the MyCap task as done.

Example instruction text:
```
Please tap the link below to complete your assessment. After the survey
opens in your browser and you submit it, return to this screen and tap Done.
```

#### 4.5 Configuring a Results Task

A common pattern for returning results to participants:

1. Create a REDCap survey instrument that displays the calculated result (using piping to pull the result into a descriptive text field or field note).
2. In MyCap, create a task that contains a field with the `[survey-link:results_instrument:View Your Results]` smart variable.
3. Choose a schedule that keeps the task available once released. An **Infinite** schedule is the obvious choice, but MyCap guidance discourages Infinite schedules on FDL-controlled tasks (see §2.3). If you use one, test it on a device with a test participant before launch.
4. Use **Form Display Logic** (see Section 2) to control when the results task becomes visible — for example, show it only after the study team has entered the final score in REDCap.

---

## 5. Common Questions

**Q: Does FDL in MyCap work when the participant is offline?**

**A:** No. FDL conditions are evaluated against the REDCap server and require an internet connection. When offline, the app displays the last known task state. The task list is re-evaluated the next time the participant syncs with an internet connection.

**Q: Can I translate Active Tasks with MLM?**

**A:** Partly. In the MLM MyCap tab you can translate an Active Task's title, its instruction and completion steps, and its intended-use and instruction text. The built-in screens inside the task itself (the app's own prompts during the activity) come from the MyCap app's localization, not from MLM, so they are translated only for languages the app supports (see §3.2).

**Q: Can I use Survey Links for data entry instead of native MyCap tasks?**

**A:** Yes. Survey Links are a supported workaround for situations where MyCap's native instrument limitations (no calculated fields; no piping before REDCap 17.6) would prevent the needed data capture. The survey is a standard REDCap survey with all standard capabilities.

**Q: Do Survey Links work if the participant is offline?**

**A:** No. Survey Links open a REDCap survey in the device's browser and require internet connectivity. Survey Links are not suitable for offline data collection.

**Q: Does MLM require a separate publish step?**

**A:** No. MLM changes reach the app on save (Development) or draft approval (Production) and take effect on the participant's next app sync without a MyCap publish. Instrument changes and FDL logic edits also need no publish; MyCap task settings, schedules and App Settings changes do.

**Q: Can I use FDL to show different task sequences for different participants?**

**A:** Yes. FDL logic can reference any field in the project, including fields set by the study team in REDCap. This allows coordinators to set a flag in REDCap that triggers a different task sequence in the participant's app.

**Q: What happens if I set an Infinite schedule on an FDL-controlled task?**

**A:** MyCap guidance discourages Infinite schedules on FDL-controlled tasks. If you use one (such as a results task), test it on a device with a test participant before launch and confirm the task appears and hides as your logic intends. If you don't need Infinite, a One-Time, Repeating, or Fixed schedule avoids the question.

---

## 6. Common Mistakes & Gotchas

**Not ticking MyCap Tasks on the FDL condition.** A Form Display Logic condition affects the app only when **MyCap Tasks** is ticked under "Apply to" for that condition. If participants see tasks regardless of your FDL conditions, check that box on each condition meant for MyCap.

**Tasks disappearing after you tick MyCap Tasks on one condition.** Once any condition has **MyCap Tasks** ticked, MyCap uses only the MyCap-ticked conditions — and an instrument whose FDL conditions are all non-MyCap is hidden in the app. When you start using FDL for MyCap, review every condition and tick **MyCap Tasks** wherever the instrument should still be controlled (and shown) in the app.

**Referencing a repeating instrument in FDL without `[last-instance]`.** FDL expressions for repeating instruments that do not use the `[last-instance]` qualifier will evaluate against instance 1, not the most recent instance. This causes tasks to appear or not appear incorrectly. Always include `[last-instance]` when the referenced field is in a repeating context.

**Using a Language ID the app doesn't recognise.** REDCap matches the MLM language ID to the app's language list on the part before the hyphen (e.g. `es` in `es-MX`). If there is no match, your translated questions and MyCap-tab text still reach the app, but the app's own interface stays untranslated. Use an ID from the §3.2 list when you want the whole app experience in that language.

**Forgetting to translate the MyCap tab in MLM.** The MLM interface has a separate MyCap tab for translating App Title, Baseline Date Task text, About pages, Contacts, and Links. Studies that translate the Forms/Surveys tab but not the MyCap tab will have translated instruments but untranslated app interface content.

**Not adding an Instruction Step before a Survey Link task.** Without instructions, participants often complete the linked survey but fail to return to MyCap and submit the task. The task remains open indefinitely. Always include an Instruction Step explaining that the participant should return to the MyCap task after completing the survey.

**Releasing a results task before the results exist.** A results task that is always available (for example, on an Infinite schedule) shows participants the results link before there is any content. Gate it with FDL so it appears only after the result has been calculated and entered in REDCap. MyCap guidance discourages Infinite schedules on FDL-controlled tasks; if you combine them, test on a device before launch (see §2.3).

---

## 7. Related Articles

- [RC-MYCAP-02 — MyCap: Designing Instruments for MyCap](RC-MYCAP-02_Designing-Instruments-for-MyCap.md) (field design and annotations)
- [RC-MYCAP-03 — MyCap: Task Scheduling](RC-MYCAP-03_Task-Scheduling.md) (schedule types, Infinite schedules and FDL)
- [RC-MYCAP-08 — MyCap: Testing](RC-MYCAP-08_Testing-MyCap.md) (testing FDL, MLM, and Survey Links)
- [RC-FDL-01 — Form Display Logic](RC-FDL-01_Form-Display-Logic.md) (full FDL reference for standard REDCap use)
- [RC-MLM-01 — Multi-Language Management](RC-MLM-01_Multi-Language-Management.md) (full MLM reference)
- [RC-PIPE-16 — Smart Variables: MyCap](RC-PIPE-16_Smart-Variables-MyCap.md) (MyCap-specific smart variable reference)
