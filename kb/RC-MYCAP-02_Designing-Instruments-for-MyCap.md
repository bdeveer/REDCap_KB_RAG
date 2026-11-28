

**Designing Instruments for MyCap**

| **Article ID** | [RC-MYCAP-02 — MyCap: Designing Instruments for MyCap](RC-MYCAP-02_Designing-Instruments-for-MyCap.md) |
|---|---|
| **Domain** | MyCap Mobile App |
| **Applies To** | Projects with MyCap enabled |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — MyCap server-side behaviour checked against source code; app behaviour and pages not re-captured |
| **Prerequisite** | [RC-MYCAP-01 — MyCap: Overview & Enabling](RC-MYCAP-01_MyCap-Overview-and-Enabling.md) |
| **Version** | 1.4 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-MYCAP-03 — MyCap: Task Scheduling](RC-MYCAP-03_Task-Scheduling.md); [RC-MYCAP-07 — MyCap: Advanced Features — FDL, MLM, and Survey Links](RC-MYCAP-07_Advanced-Features-FDL-MLM-Survey-Links.md); [RC-FD-01 — Form Design Overview](RC-FD-01_Form-Design-Overview.md); [RC-AT-11 — Action Tags: Mobile App Action Tags](RC-AT-11_Action-Tags-Mobile-App.md) |
| **Synonyms** | how do i design an instrument for mycap; which field types are supported in mycap; mycap action tags and annotations; enable an instrument for the mycap app; configure a baseline date for mycap; publish a mycap instrument; mycap task metadata fields; mobile-specific field constraints for mycap forms |

---

## 1. Overview

This article covers how to prepare REDCap instruments for use in the MyCap mobile app. Topics include which field types are supported, MyCap-specific action tags (annotations), task metadata fields, the form status REDCap stores on responses from the app, how to enable instruments as MyCap tasks, how to configure a baseline date, and the publishing workflow. Instrument design for MyCap follows the same Online Designer or Data Dictionary workflow as standard REDCap instruments, with additional mobile-specific constraints and annotations.

---

## 2. Key Concepts & Definitions

**MyCap Instrument**

A REDCap instrument that has been enabled for display in the MyCap app. Also called a MyCap task (instrument type). The instrument appears in the participant's task list according to the project-defined schedule.

**MyCap Annotation**

A mobile-specific action tag applied to a field in a MyCap-enabled instrument. Annotations override or extend default REDCap field behavior when the instrument is displayed in the MyCap app. They are entered in the field's Action Tags / Field Annotation column.

**Task Metadata Field**

A hidden field on a MyCap task that captures MyCap-generated data about when a task was started, completed, or scheduled. These fields use special annotations (prefixed `@MC-TASK-`), do not appear to participants, and are created and maintained by REDCap itself.

**Form Status for MyCap Responses**

The form status (Incomplete, Unverified or Complete) that REDCap stores on every new response submitted from the app. It is one project-level setting and labels the data in REDCap; it is not a threshold that decides whether the app treats a task as done.

**Baseline Date**

An optional reference date used to schedule tasks relative to a meaningful event (e.g., a treatment start date or enrollment date). If not using baseline date, tasks are scheduled relative to the participant's install date.

**Install Date**

The date and time a participant first joins the MyCap project on their device. Used as the default scheduling reference when no baseline date is configured.

**Publish**

The action of pushing the current MyCap configuration (task settings and schedules, App Settings, Additional settings) to participants' devices, using the **Publish new MyCap version** button. Required after most task and schedule changes.

---

## 3. Field Type Compatibility

Not all REDCap field types are supported in MyCap. The following table lists compatibility:

| Field Type | Supported in MyCap |
|---|---|
| Text — no validation, or validation set to Email, Integer, Number, Phone, Zipcode, Date (D-M-Y, M-D-Y, Y-M-D), Datetime and Datetime with seconds, or Time (HH:MM and HH:MM:SS) | Yes |
| Text — any other validation type | **No** — other validation types are not supported in the app |
| Notes | Yes |
| Radio button | Yes |
| Dropdown | Yes |
| Checkbox | Yes |
| Slider (Visual Analog Scale) | Yes — no annotation required |
| Yes/No | Yes |
| True/False | Yes |
| Calculated field | **No** — left out of the app entirely |
| Dynamic SQL field | **No** — left out of the app entirely |
| File upload (generic) | No |
| File upload (image capture) | Yes — use `@MC-FIELD-FILE-IMAGECAPTURE` |
| File upload (video capture) | Yes — use `@MC-FIELD-FILE-VIDEOCAPTURE` |
| Signature | **Yes** — from 15.4.1. Earlier versions could not receive Signature field data from the app |
| Descriptive text | Yes — including media attachments and embedded media from 17.4.3 |
| Section header | Yes |
| Matrix (Grid of radio buttons) | Yes |

> **Version caveat (17.3 LTS and REDCap 16 LTS):** These LTS lines do not send a descriptive field's attached or embedded media to the app; participants see the descriptive text only. On an LTS instance, put anything essential into the label text itself, or move image or video content into a REDCap survey reached through a Survey Link.

> **Important:** Calculated fields do not evaluate within MyCap; REDCap leaves them out of the task the app receives. Text fields using `@CALCTEXT` or `@CALCDATE` are sent as ordinary text fields, so the calculation does not run in the app either. If you need to display a computed value to a participant, use the Survey Links feature to embed a REDCap survey. See [RC-MYCAP-07 — MyCap: Advanced Features — FDL, MLM, and Survey Links](RC-MYCAP-07_Advanced-Features-FDL-MLM-Survey-Links.md) — Advanced Features: FDL, MLM, and Survey Links.

---

## 4. MyCap Annotations

MyCap annotations are action tags specific to the MyCap app. Apply them in the **Action Tags / Field Annotation** column of the Online Designer or Data Dictionary. Standard REDCap action tags are generally not honored in MyCap with the exception of `@HIDDEN`, and of `@DEFAULT` on slider fields, where the default value is passed to the app as the slider's starting value.

### 4.1 Field Display Annotations

| Annotation | Field type | Effect |
|---|---|---|
| `@MC-FIELD-HIDDEN` | Any | Hides the field from the participant in MyCap (equivalent to `@HIDDEN` for the mobile context) |

Slider fields need no annotation. They render in MyCap using the choice range defined on the field itself.

> **Version caveat (removed in 15.7.2 Standard; reaches LTS with the 16.0.x line):** Two slider annotations — `@MC-FIELD-SLIDER-BASIC` and `@MC-FIELD-SLIDER-CONTINUOUS` — were removed as valid action tags because they worked only in the now-retired MyCap Classic app, never in the current one. If you find either tag on an existing instrument, it is no longer supported and is best deleted; the slider renders without it. Because this was a *change* rather than a fix, it did not reach LTS as a patch — LTS instances on the 15.5.x line still list the tags as valid even though they are not supported in the current app.

### 4.2 Data Capture Annotations

| Annotation | Field type | Effect |
|---|---|---|
| `@MC-FIELD-FILE-IMAGECAPTURE` | File upload | Opens the device camera to capture a photo; saves the image to the field |
| `@MC-FIELD-FILE-VIDEOCAPTURE` | File upload | Opens the device camera to capture a video; saves the video to the field |
| `@MC-FIELD-TEXT-BARCODE` | Text | Opens the device camera in barcode/QR-code scanning mode; saves the scanned value as text |

REDCap also recognises a `@MC-FIELD-TEXT-BARCODE-SCANDIT` variant of the barcode annotation. It is not described in REDCap's action tag help, so test it on a device before relying on it; `@MC-FIELD-TEXT-BARCODE` is the documented choice.

### 4.3 Geolocation Annotations

| Annotation | Field type | Effect |
|---|---|---|
| `@LONGITUDE` | Text | Captures the participant's GPS longitude at task submission |
| `@LATITUDE` | Text | Captures the participant's GPS latitude at task submission |

The `@LONGITUDE` and `@LATITUDE` annotations require the participant to grant location permissions to the MyCap app on their device.

> **Requires 15.4.5 or higher.** Support for latitude and longitude fields inside MyCap tasks was added in that release. On earlier versions these annotations have no effect in the app.

### 4.4 Task Metadata Annotations

Every MyCap task needs all seven of the fields below, and **REDCap creates them for you**. They are added as hidden fields under a section header labelled **MyCap App Fields - Do Not Modify**. If any are missing (for example after a Data Dictionary upload that dropped them), the Online Designer flags the instrument and offers a **Fix MyCap Issues** button; any still missing are added automatically when you publish a new MyCap version. In production, fixing these issues requires Draft Mode. Do not rename, delete or re-annotate these fields.

| Annotation | Data captured |
|---|---|
| `@MC-TASK-UUID` | Unique identifier for the task instance |
| `@MC-TASK-STARTDATE` | Date and time the participant opened the task |
| `@MC-TASK-ENDDATE` | Date and time the participant submitted the task |
| `@MC-TASK-SCHEDULEDATE` | Date the task was scheduled to appear |
| `@MC-TASK-STATUS` | Task status reported by the app: Completed, Incomplete or Deleted |
| `@MC-TASK-SUPPLEMENTALDATA` | Supplemental data from Active Tasks (structured JSON) |
| `@MC-TASK-SERIALIZEDRESULT` | Serialized result data from Active Tasks |

`@MC-TASK-SUPPLEMENTALDATA` and `@MC-TASK-SERIALIZEDRESULT` are primarily used with Active Tasks (sensor-based assessments). For standard instrument-based tasks, `@MC-TASK-STARTDATE`, `@MC-TASK-ENDDATE`, and `@MC-TASK-SCHEDULEDATE` are the most commonly useful metadata fields for analysis.

### 4.5 Other Design Behaviours

| Behaviour | Version |
| --- | --- |
| The **field validation drop-down is disabled** on MyCap-specific fields in the Edit Field dialog. Changing validation on these fields could cause sync issues when the app saves task results | 15.4.5 |
| The `[survey-link]` smart variable can be used **in a field label inside a MyCap task**, rendering as a hyperlink in the app. Tapping it opens the device's default browser | 15.8.4 |
| **Rich text editor** available for MyCap task Intro page and Capture page instructions, for the Audio Recording and Selfie Capture active tasks | 16.1.5 |
| Where a task's selected **chart field is not marked Required**, the task settings now warn that it should be, so the chart renders correctly in the app | 15.7.5 |
| A notice appears in the Online Designer for projects with MyCap enabled for **more than 30 days but no MyCap tasks enabled** | 15.7.5 |
| MTB Active Tasks show their **version — English or Spanish** — in the instrument label on the instrument-level Online Designer view | 15.0.3 |

> **Note — "Allow retroactive completion?" gained a day limit (17.3.1).** Selecting that option now reveals a field for the **exact number of days past the scheduled date** a participant may still complete the task. On earlier versions retroactive completion was open-ended, so a participant could complete a long-overdue task with no bound on how late.

> **Version caveat (REDCap 16 LTS):** There is no day limit; retroactive completion is open-ended. If lateness matters for your analysis, compare each response's `@MC-TASK-ENDDATE` with its `@MC-TASK-SCHEDULEDATE` and exclude late completions, or leave retroactive completion off.

---

## 5. Form Status for MyCap Responses

REDCap stores every new response that arrives from the app with one form status, which you choose once for the whole project. It is not set per instrument, and it is not a completion threshold: it only decides how app responses appear in REDCap (on the Record Status Dashboard, the Record Home Page, reports and exports).

### 5.1 Configuration

1. In the **Online Designer**, open **Additional settings** for MyCap.
2. Under **Form completion status**, use **Set Status as:** to choose **Incomplete**, **Unverified** or **Complete**.
3. Save, then publish a new MyCap version.

> **Note:** The default is **Incomplete**. With the default, app responses show the red Incomplete icon even when the participant finished the task, and any report or Alert filtered on a Complete status will miss them. Many teams choose **Unverified** (so staff can review and then mark the form Complete) or **Complete**.

### 5.2 Effect on Task Availability

The form status setting does not decide whether a task stays in the participant's task list. That depends on the task's schedule and options: One-time tasks are done once submitted, while Infinite, Repeating and Fixed schedules make the task available again by design, and **Allow retroactive completion?** controls whether overdue occurrences can still be completed. See [RC-MYCAP-03 — MyCap: Task Scheduling](RC-MYCAP-03_Task-Scheduling.md).

### 5.3 Save and Complete Later — "Partial MyCap Response" *(17.5.0+)*

When a task has **Allow save and complete later?** enabled, a participant can leave a task part-way through. From 17.5.0 (Standard), such a submission is saved under a dedicated **Partial MyCap Response** status rather than an ordinary form status, so partial and finished tasks can be told apart in REDCap. The record shows an informational banner with the start and entry dates, which stays until the participant performs a complete sync.

How the setting behaves in the app depends on the task's schedule; the help popup beside the setting on the task settings page explains the differences (clarified in 17.4.3).

> **Version caveat (below 17.5.0 Standard; 17.3 LTS and REDCap 16 LTS):** There is no Partial MyCap Response status. A partial submission is stored with the project's normal form status for app responses and is indistinguishable from other data, so check the data itself (and `@MC-TASK-STATUS`) before treating a task as finished.

---

## 6. Enabling Instruments for MyCap

Instruments are enabled as MyCap tasks from the Online Designer, not from a separate menu page:

1. Open the **Online Designer**. The instrument list has an **Enabled as MyCap task** column.
2. Click **Enable** for the instrument. The task settings page opens.
3. Set the task title, optional settings and the **schedule** on that same page, then save. Scheduling options are covered in [RC-MYCAP-03 — MyCap: Task Scheduling](RC-MYCAP-03_Task-Scheduling.md).
4. Publish a new MyCap version so participants receive the task.

To change a task later, use the **Edit** link in the same column.

For longitudinal projects, the instrument must first be designated to at least one event on the instrument–event mapping page; until then the **Enable** button is unavailable. Task settings and schedules are kept per event.

**What enabling changes in the project:**

- The instrument becomes a **repeating instrument** (per event in longitudinal projects), since each task occurrence is stored as a new instance.
- A task must sit on a non-repeating event. If the event is set as a repeating event, REDCap changes it to non-repeating.

**Instruments that cannot be MyCap tasks:**

- The instrument that holds the randomization field.
- The instrument that holds the baseline date field.
- An instrument with no fields other than MyCap fields (add at least one regular field).
- PROMIS measures that MyCap does not support.
- Later instruments in a multi-instrument measure (battery): enable the first instrument, and the rest follow automatically.

---

## 7. Baseline Date Configuration

The baseline date is an optional project-level feature that allows tasks to be scheduled relative to a meaningful date (e.g., surgery date, enrollment date, treatment start) rather than the participant's install date.

### 7.1 Requirements

- The baseline date field must reside in a **non-MyCap instrument** (an instrument not enabled for MyCap). Participants cannot set their own baseline date through a MyCap task.
- The baseline date field must be a **text field with date or datetime validation**.

> **From 15.5.6 REDCap warns you if you break it.** Renaming the baseline date field's variable, or changing its validation to a non-date/datetime type, now raises an error in the **MyCap errors popup** in the Online Designer. On earlier versions either change would silently break scheduling for every task tied to the baseline date.

### 7.2 Enabling Baseline Date

1. In the **Online Designer**, open **Additional settings** for MyCap and go to the baseline date settings.
2. Check **Use baseline date?**
3. Select the instrument and field that will store the baseline date.
4. Configure the three participant-facing questions that appear in the app when participants are asked about their baseline date:
   - **Title**: label shown at the top of the baseline date screen (e.g., "Your Surgery Date")
   - **Yes/No today question**: asks the participant whether the baseline event happened today (e.g., "Did you have surgery today?")
   - **Past date question**: shown if the participant answers No — asks them to enter the date (e.g., "When did you have surgery?")
5. Save, then publish a new MyCap version.

### 7.3 Behavior

- When a participant joins, MyCap checks whether a baseline date exists for their record.
- If no baseline date is recorded, the app prompts the participant with the configured questions.
- If a baseline date has already been entered by the study team in REDCap, the participant is not prompted.
- Tasks scheduled relative to the baseline date appear in the participant's app according to the delay defined in the schedule (e.g., "Day 7 after baseline").
- If a participant's baseline date is later updated in REDCap (e.g., corrected by a coordinator), the schedule updates on the participant's next app open.

> **Note:** Only one baseline date field is supported per project. In a multi-arm project this means one baseline date per participant in their arm, and only arms that contain the baseline date field can schedule tasks from it. Projects requiring multiple different reference dates (e.g., multiple treatment cycles) cannot use a single baseline date for all scheduling purposes.

---

## 8. Publishing

Publishing pushes the current MyCap configuration — task settings and schedules, App Settings and Additional settings — to all participants' devices.

### 8.1 When to Publish

Publish is required after any of the following changes:
- Enabling or disabling an instrument as a MyCap task
- Changing task settings or the task schedule
- Changing **MyCap App Settings** (About pages, Contacts, Links, Theme, and the daily notification time) or the Online Designer's MyCap **Additional settings** popup (form completion status, baseline date)

> **Version caveat (tab names):** In 17.6 the daily notification time (and the participant messaging option) is on the **Additional settings** tab of **MyCap App Settings**. Don't confuse it with the Online Designer's MyCap **Additional settings** popup, which holds the form completion status and baseline date settings. On REDCap 16 LTS and 17.3 LTS the same tab is called **Notification Settings**; look for it there on an LTS instance.

Changes to the fields of an instrument that is already a task do **not** need a publish: in development they reach the app immediately, and in production once the draft-mode changes are approved.

> **Note:** Form Display Logic changes and Multi-Language Management (MLM) changes do **not** require publishing — they apply immediately on the participant's next sync.

### 8.2 How to Publish

1. Click **Publish new MyCap version**. The button is on both the **Online Designer** and the **MyCap App Settings** page; you only need to publish from one of them. It becomes active when there are MyCap changes to publish.
2. Confirm the publish.

If REDCap has flagged MyCap task warnings (for example, missing task fields), it fixes them automatically as part of the publish. Review the warnings in the Online Designer before you publish, so you know what will be changed, and re-check the affected task settings afterwards.

Participants receive the updated configuration the next time they open the app with internet connectivity.

---

## 9. Common Questions

**Q: Can I use piping inside a MyCap instrument?**

**A:** It depends on the REDCap version. In 17.6, REDCap pipes record values into field labels, field notes, section headers, choice labels, instruction and completion steps, About pages, contacts, links and the baseline date questions when the app downloads its project configuration. The values therefore reflect the record as of that sync, not answers given earlier in the same task. REDCap's own help text still says piping is not supported, so test on a device before relying on it. Where you need live piping, use a Survey Link to direct participants to a standard REDCap survey (see [RC-MYCAP-07 — MyCap: Advanced Features — FDL, MLM, and Survey Links](RC-MYCAP-07_Advanced-Features-FDL-MLM-Survey-Links.md)).

> **Version caveat (17.3 LTS and REDCap 16 LTS):** Only the `[survey-link]` smart variable in a field label is piped. Any other piping (e.g., `[first_name]`) appears as raw text in the app. On these versions, remove piping from MyCap instruments or move that content into a Survey Link.

**Q: How do I capture a participant's photo in MyCap?**

**A:** Add a File Upload field to the instrument and apply the `@MC-FIELD-FILE-IMAGECAPTURE` annotation. When the participant reaches that field in the app, the device camera opens automatically.

**Q: What happens if a participant submits a task but it stays in their task list?**

**A:** The form status does not control this. Check the task's schedule (Infinite, Repeating and Fixed tasks come back by design) and whether the participant left the task part-way with **Allow save and complete later?** enabled. See [RC-MYCAP-03 — MyCap: Task Scheduling](RC-MYCAP-03_Task-Scheduling.md).

**Q: Why do responses from the app show as Incomplete in REDCap?**

**A:** That is the default form status REDCap stores on app responses. Change it under **Form completion status** in the Online Designer's MyCap **Additional settings**, then publish. The setting applies to new responses; it does not change existing ones.

**Q: Can I use the same instrument for both MyCap and standard web data entry?**

**A:** Yes. Enabling an instrument for MyCap does not prevent it from also being used in the browser-based REDCap interface by the study team. Be aware that calculated fields work in the browser but not in MyCap, and piping is limited in the app (see the piping question above).

**Q: Do I need to publish after every small change?**

**A:** Publish is required for task and schedule changes, newly enabled tasks, App Settings and Additional settings changes. It is not required for edits to the fields of an existing task, Form Display Logic or MLM changes. Publish when you're ready for participants to receive changes — not for every individual edit.

**Q: Can a participant set their own baseline date?**

**A:** The baseline date can be entered by the study team in REDCap, or the app can prompt the participant to provide it on first launch (via the three configured questions). It cannot reside in a MyCap-enabled instrument that the participant completes as a task.

**Q: Do I have to add the task metadata fields myself?**

**A:** No. Every MyCap task needs all seven `@MC-TASK-*` fields, and REDCap adds them as hidden fields under the **MyCap App Fields - Do Not Modify** header. If some go missing, use **Fix MyCap Issues** in the Online Designer, or publish and REDCap adds them automatically. Leave these fields unchanged.

---

## 10. Common Mistakes & Gotchas

**Including calculated fields in MyCap instruments.** Calculated fields are left out of the app entirely, so participants never see them and they do not compute from app answers. `@CALCTEXT` and `@CALCDATE` fields do not calculate in the app either. If the calculated value must be shown to participants, use a Survey Link ([RC-MYCAP-07 — MyCap: Advanced Features — FDL, MLM, and Survey Links](RC-MYCAP-07_Advanced-Features-FDL-MLM-Survey-Links.md)).

**Applying standard REDCap action tags expecting them to work in MyCap.** Most standard action tags (e.g., `@NOW`, `@CHARLIMIT`) are not honored in MyCap. Only `@HIDDEN`, `@DEFAULT` on slider fields, and the MyCap-specific annotations listed in Section 4 of this article apply in the app context.

**Using unsupported text validation.** Only the validation types listed in Section 3 work in the app. A text field with any other validation type is not supported in MyCap; switch it to a supported type or to no validation.

**Forgetting to designate instruments to events before enabling for MyCap (longitudinal projects).** In longitudinal projects, the **Enable** button in the **Enabled as MyCap task** column is unavailable until the instrument is designated to at least one event on the instrument–event mapping page. If you cannot enable an instrument, check event designations first.

**Expecting the form status setting to control task completion.** The **Form completion status** setting only labels app responses in REDCap. Leaving it at the default Incomplete makes finished app responses look incomplete in dashboards, reports and Alerts. Choose Unverified or Complete if that suits your workflow.

**Forgetting to publish after enabling tasks or changing the schedule.** The most common reason participants do not see a new task is that a new MyCap version was not published after the change. Always publish after task, schedule, App Settings or Additional settings changes.

**Editing or deleting the "MyCap App Fields - Do Not Modify" fields.** These task metadata fields are required. Leave them as REDCap created them; if they get removed, use **Fix MyCap Issues** or publish to restore them.

**Placing the baseline date field inside a MyCap-enabled instrument.** The baseline date field must be in a non-MyCap instrument. The instrument holding the baseline date field cannot be enabled as a MyCap task.

---

## 11. Related Articles

- [RC-MYCAP-01 — MyCap: Overview & Enabling](RC-MYCAP-01_MyCap-Overview-and-Enabling.md)
- [RC-MYCAP-03 — MyCap: Task Scheduling](RC-MYCAP-03_Task-Scheduling.md)
- [RC-MYCAP-07 — MyCap: Advanced Features — FDL, MLM, and Survey Links](RC-MYCAP-07_Advanced-Features-FDL-MLM-Survey-Links.md)
- [RC-MYCAP-08 — MyCap: Testing](RC-MYCAP-08_Testing-MyCap.md)
- [RC-AT-11 — Action Tags: Mobile App Action Tags](RC-AT-11_Action-Tags-Mobile-App.md)
- [RC-FD-01 — Form Design Overview](RC-FD-01_Form-Design-Overview.md)
- [RC-FD-02 — Online Designer](RC-FD-02_Online-Designer.md)
- [RC-FD-03 — Data Dictionary](RC-FD-03_Data-Dictionary.md)
