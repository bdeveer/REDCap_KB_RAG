

**MyCap: Task Scheduling**

| **Article ID** | [RC-MYCAP-03 — MyCap: Task Scheduling](RC-MYCAP-03_Task-Scheduling.md) |
|---|---|
| **Domain** | MyCap Mobile App |
| **Applies To** | Projects with MyCap enabled |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — MyCap server-side behaviour checked against source code; app behaviour and pages not re-captured |
| **Prerequisite** | [RC-MYCAP-02 — MyCap: Designing Instruments for MyCap](RC-MYCAP-02_Designing-Instruments-for-MyCap.md)|
| **Version** | 1.2 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-MYCAP-01 — MyCap: Overview & Enabling](RC-MYCAP-01_MyCap-Overview-and-Enabling.md); [RC-MYCAP-06 — MyCap: Active Tasks & Mobile Toolbox](RC-MYCAP-06_Active-Tasks-and-Mobile-Toolbox.md); [RC-LONG-01 — Longitudinal Project Setup](RC-LONG-01_Longitudinal-Project-Setup.md) |
| **Synonyms** | how do i set up mycap task scheduling; control when tasks appear in the mycap app; one-time repeating and fixed schedule types; anchor tasks to install date or baseline date; delay onset and end conditions for mycap tasks; schedule tasks in a longitudinal mycap project; why isn't a mycap task showing up on schedule; mycap schedule reference date |

---

## 1. Overview

This article covers how to configure the schedule that controls when MyCap tasks appear in a participant's app. Topics include the four schedule types (One Time, Infinite, Repeating, Fixed), delay, end conditions, retroactive completion, how Active Tasks and Mobile Toolbox tasks are scheduled, and the additional considerations for scheduling in longitudinal projects. The schedule is set on each task's MyCap task settings page, which you open from the **Online Designer** (see Section 8).

---

## 2. Key Concepts & Definitions

**Schedule Reference Date**

The anchor date used to calculate when tasks appear. By default, this is the participant's **install date** (when they first joined the project in the app). If the project uses a baseline date, each task can be scheduled relative to that date instead. See [RC-MYCAP-02 — MyCap: Designing Instruments for MyCap](RC-MYCAP-02_Designing-Instruments-for-MyCap.md) for baseline date configuration.

**Install Date**

The date and time a participant first joins the MyCap project on their device. MyCap records it automatically and it cannot be overwritten. It is the default scheduling reference.

**Baseline Date**

An optional study-defined reference date (e.g., surgery date, enrollment date). When the baseline date is turned on for the project, tasks can be anchored to this date rather than the install date. In multi-arm projects the baseline date is configured per arm, so the **Baseline Date** option only appears for an event whose arm has a baseline date set up. See [RC-MYCAP-02 — MyCap: Designing Instruments for MyCap](RC-MYCAP-02_Designing-Instruments-for-MyCap.md) for setup.

**Delay (Number of days to delay)**

The number of whole days (0 or more) after the schedule reference date before the task first becomes available. A delay of 0 means the task is available from the reference date itself.

**End Condition**

A rule that determines when a task stops appearing. A task either ends **Never** or **When any of the below conditions are TRUE**: after it has been completed N times, after N days, or at an exact date. The conditions can be combined; the task ends as soon as any one of them is met.

**Retroactive Completion**

The **Allow retroactive completion?** setting lets a participant complete task occurrences that were scheduled for a previous date. It is **off by default**, and it is not available for One Time or Infinite schedules.

**Task Notification**

A push notification sent to the participant's device on days a task is due. MyCap sends one "task due" notification per day at the project's notification time (8:00 AM local device time by default), not one notification per task. The notification time is set on the MyCap **App Settings** page in 17.6 (called **Notification Settings** in REDCap 16 LTS and 17.3 LTS); see [RC-MYCAP-05 — MyCap: App Settings & Participant Management](RC-MYCAP-05_App-Settings-and-Participant-Management.md).

**Overdue Task**

A task occurrence whose scheduled date has passed without being completed. Whether the participant can still submit it depends on the task's **Allow retroactive completion?** setting (Section 6). With the setting off (the default), past occurrences cannot be completed.

**Active Task**

A sensor-based assessment built into MyCap (e.g., Tapping Speed, Tone Audiometry). Active Tasks use the same schedule types and the same task settings page as instrument-based tasks. See [RC-MYCAP-06 — MyCap: Active Tasks & Mobile Toolbox](RC-MYCAP-06_Active-Tasks-and-Mobile-Toolbox.md).

**Mobile Toolbox (MTB)**

Cognitive assessment tasks provided by the NIH Toolbox, available in MyCap as of REDCap v14.3.8. MTB tasks are scheduled like standard instruments. See [RC-MYCAP-06 — MyCap: Active Tasks & Mobile Toolbox](RC-MYCAP-06_Active-Tasks-and-Mobile-Toolbox.md) for details.

---

## 3. Schedule Types

Every MyCap task uses one of four schedule types, chosen under **Schedule it how many times?** on the task settings page. The schedule is set per task (and per event in longitudinal projects). A newly created task defaults to **Infinite** with an end condition of **Never**, so check the schedule before you publish.

| Schedule type | Delay | End conditions | Retroactive completion |
|---|---|---|---|
| One Time | Yes | Yes in 17.6 (see caveat in Section 5) | No |
| Infinite | Yes | Yes | No |
| Repeating | Yes | Yes | Yes |
| Fixed | No: hidden in 17.6 (see caveat in Section 4); days are counted from the reference date | No | Yes |

### 3.1 One Time

The task appears once, on the reference date plus the delay. The participant completes it once and it is done.

**Use when:** Baseline assessments, enrollment surveys, single-timepoint measures.

### 3.2 Infinite

The task is always available once its delay has passed. Participants can complete it at any time, as often as they like. Infinite tasks still have a **Number of days to delay** and end conditions, so you can, for example, open an as-needed diary on day 7 and close it after 90 days or on a set date.

**Use when:** Diaries where participants self-initiate, PRN (as-needed) symptom capture, or testing (set to Infinite during development to test without waiting for scheduled windows).

### 3.3 Repeating

The task appears on a regular cadence. Under **Repeats**, choose one of three frequencies:

| Frequency | What you set |
|---|---|
| **Daily** | Nothing further: the task repeats every day. There is no "every N days" interval. |
| **Weekly** | One or more days of the week (checkboxes), every 1–24 weeks. |
| **Monthly** | One or more days of the month (1–31), every 1–12 months. |

Repeating tasks also take a delay and end conditions.

**Use when:** Weekly questionnaires, monthly assessments, daily symptom tracking.

> **Tip:** For a task every N days (e.g., every third day), use a **Fixed** schedule listing the day numbers, since Daily has no interval.

### 3.4 Fixed

The task appears on a list of **day numbers**, entered as a comma-separated list under **On Day(s):** (for example `1,7,14,28`). The days are counted from the task's reference date (install date or baseline date), so each participant gets the task on their own timeline. Fixed is not a list of calendar dates.

**Use when:** Irregular protocol timepoints, such as days 1, 7, 30 and 90 after enrollment or surgery.

---

## 4. Delay

The **Number of days to delay** sets how many whole days must pass after the schedule reference date before the task first appears. It applies to One Time, Infinite and Repeating schedules.

- Delay of **0**: the task is available from the reference date (the day the participant joins, or the baseline date).
- Delay of **7**: the task appears 7 days after the reference date.
- Delay can be any whole number of days, 0 or more.

In longitudinal projects, the delay is **pre-filled with the event's Day Offset** when you first set up the task for that event (Section 9).

For Fixed tasks, the day numbers already define the timing, so delay does not apply. From 17.5.3 the **Number of days to delay** input is hidden on the task settings page for Fixed schedules.

> **Version caveat (below 17.5.3 Standard, including REDCap 16 LTS and 17.3 LTS):** The **Number of days to delay** input is still shown for Fixed schedules, and a value entered there **overrides** the listed days. Leave it at 0 on Fixed tasks.

---

## 5. End Conditions

Under **End this task**, choose one of:

- **Never**: the task keeps appearing for as long as the participant is in the project.
- **When any of the below conditions are TRUE:** tick one or more of the conditions below. The task ends as soon as any ticked condition is met.

| End condition | Description |
|---|---|
| After it has been completed N times | The task stops once the participant has **completed** it N times. |
| After N days | The task stops after N days from the first occurrence. |
| At exact date | The task stops on a specific calendar date. Useful for a study-wide end date. |

End conditions apply to One Time, Infinite and Repeating schedules. Fixed schedules end after the last listed day.

> **Version caveat (REDCap 16 LTS and 17.3 LTS):** End conditions are hidden for **One Time** schedules. Present in 17.6, they are shown for One Time too, with the "completed N times" option greyed out (a one-time task ends when completed anyway). On the LTS lines, use the delay alone for One Time tasks; if you need a one-time task to close on a date, upgrade or use a Repeating schedule with an end condition.

---

## 6. Retroactive Completion and Other Task Options

The task settings page has a few optional settings above the schedule that affect how scheduled occurrences behave in the app.

**Allow retroactive completion?** — "Allow participant to complete tasks that were scheduled for a previous date." Off by default. Without it, a participant who misses a scheduled occurrence cannot go back and complete it. The setting is greyed out for One Time and Infinite schedules, so it applies to Repeating and Fixed tasks.

When retroactive completion is on, you can also limit how long a missed occurrence stays completable: **A task can be completed up to N days past the scheduled date.** Leave it blank for no limit.

> **Version caveat (REDCap 16 LTS):** The "up to N days past the scheduled date" limit is not available; retroactive completion, when on, has no time limit. It is present in 17.3 LTS and 17.6. On 16 LTS, if late entries should be refused after a window, review submission dates in your data instead.

**Allow save and complete later?** — Lets participants leave a task and come back to finish it. Recommended for lengthy instruments.

The same page also offers optional **instruction** and **completion** steps (screens shown before and after the task).

---

## 7. Task Notifications

On a day a task is due, MyCap sends a push notification to the participant's device.

- MyCap sends **one** "task due" notification per day at the notification time, however many tasks are due that day.
- The notification time is **8:00 AM local device time** by default and applies to the whole project. Change it under **MyCap App Settings**: on the **Additional settings** tab in 17.6, or the **Notification Settings** tab in REDCap 16 LTS and 17.3 LTS (see [RC-MYCAP-05 — MyCap: App Settings & Participant Management](RC-MYCAP-05_App-Settings-and-Participant-Management.md)).
- Notifications are not sent retroactively if the participant has not opened the app — the task will appear the next time they open the app, but no additional notification is sent for overdue tasks.
- MLM (Multi-Language Management) does not affect notification content independently — notification text is not translated separately.

---

## 8. Setting Up the Schedule

MyCap has no separate "Schedule Tasks" page. Each task's schedule lives on its task settings page, which you open from the Online Designer.

1. Go to **Project Setup → Online Designer**.
2. In the **Enabled as MyCap task** column, click the button next to the instrument (to create the task, or to open the settings of an existing task).
3. Set the optional settings if needed (Section 6).
4. Under **Schedule it how many times?**, select a schedule type and fill in its settings (delay, frequency, day numbers, end condition).
5. If the project uses a baseline date, choose whether the schedule is relative to **Install Date** or **Baseline Date**.
6. Save the task settings.
7. When all schedules are set, click **Publish new MyCap version** (see [RC-MYCAP-02 — MyCap: Designing Instruments for MyCap](RC-MYCAP-02_Designing-Instruments-for-MyCap.md)).

> **Note:** Creating a MyCap task makes the instrument a **repeating instrument** (each completed occurrence is saved as a new instance). In longitudinal projects this is set per event; if the event was a repeating event, REDCap changes it to non-repeating.

> **Note:** If the project has the baseline date turned on but the baseline date is not entered in REDCap for a participant, the app asks the participant for the baseline date (as a first task) before baseline-relative tasks can be scheduled.

---

## 9. Scheduling in Longitudinal Projects

### 9.1 Prerequisites

In longitudinal projects, an instrument must be designated to at least one arm and event on the instrument–event mapping page before it can be enabled for MyCap and given a schedule. Enabling for MyCap and scheduling are per event, not per instrument globally.

> **Note:** The **Day Offset** of a longitudinal event is used only as a starting value. When you first set up a task for an event, its **Number of days to delay** is pre-filled with that event's Day Offset. After that the two are independent: changing the event's Day Offset later does not change the MyCap schedule, and you can edit the delay to any value.

### 9.2 Schedule Setup for Longitudinal Projects

1. Open the task settings from the **Enabled as MyCap task** column in the Online Designer (Section 8).
2. The page shows a schedule section for each event the instrument is designated to.
3. Set the schedule for each event independently. Check the pre-filled delay in each event.
4. Use **Copy below settings To:** to copy one event's configuration to other events, reducing repetitive data entry.
5. Save, then **Publish new MyCap version**.

### 9.3 Active Tasks and Longitudinal Projects

Active Tasks (sensor-based assessments) must be designated to events on the instrument–event mapping page **before** being set up as MyCap Active Tasks. The Active Task setup step comes after event designation, not before.

---

## 10. Active Tasks and Mobile Toolbox Scheduling

Active Tasks (motor, cognition, speech, hearing assessments) and Mobile Toolbox (MTB) tasks are scheduled using the same four schedule types as instrument-based tasks. After an Active Task is created, its schedule is set on the same task settings page as any other MyCap task, opened from the Online Designer.

For full details on Active Task types and configuration, see [RC-MYCAP-06 — MyCap: Active Tasks & Mobile Toolbox](RC-MYCAP-06_Active-Tasks-and-Mobile-Toolbox.md).

For MTB tasks, REDCap v14.3.8 or later is required.

---

## 11. Common Questions

**Q: What is the difference between install date and baseline date for scheduling?**

**A:** Install date is when the participant first joins the project in the app — it is automatically recorded. Baseline date is a study-defined date you configure (e.g., surgery date, enrollment date) that may be different from when the participant downloads the app. Using baseline date allows tasks to be anchored to a clinically meaningful event. Each task is scheduled relative to the install date unless you choose **Baseline Date** for it.

**Q: A participant joined late. Will they get all the tasks they missed?**

**A:** Only if the task allows it. Occurrences scheduled before the participant joined (for example, with a baseline date in the past) count as past occurrences. With **Allow retroactive completion?** off (the default), the participant cannot complete them. With it on, they can complete them as overdue tasks, within the "up to N days" limit if you set one. One Time and Infinite tasks do not use this setting.

**Q: Can I schedule a task every 3 days?**

**A:** Not with a Repeating schedule: **Daily** repeats every day and has no interval. Use a **Fixed** schedule and list the day numbers (e.g., `3,6,9,12`).

**Q: Can I change a task's schedule after participants have already joined?**

**A:** Yes, but do it carefully. Update the schedule, then publish a new MyCap version; participants get it on their next sync. REDCap warns that existing participants' schedules are updated and tasks they already completed may become available again — test in development first.

**Q: What does "Infinite" schedule mean — does the task never end?**

**A:** An Infinite task is always available, and participants can complete it as often as they like. It does not have to run forever: Infinite tasks have a delay and end conditions (after N completions, after N days, or at an exact date). Infinite is also useful during testing because you do not need to wait for scheduled windows.

**Q: Does the Day Offset in the longitudinal event setup affect when MyCap tasks appear?**

**A:** Only at setup. When you first set up a task for an event, its delay is pre-filled with the event's Day Offset. After that the MyCap schedule is independent: what counts is the delay saved in the task settings, not the event's Day Offset.

**Q: Can I have different schedules for the same instrument in different events (longitudinal)?**

**A:** Yes. Each instrument–event combination has its own independent schedule in longitudinal projects. **Copy below settings To:** makes it easy to replicate a schedule across events.

**Q: Can an overdue task still be completed?**

**A:** Only if **Allow retroactive completion?** is turned on for that task (it is off by default), and only within the "up to N days past the scheduled date" limit if one is set. The submission is recorded in REDCap with the actual submission date.

**Q: Can I end a task on a fixed calendar date for everyone?**

**A:** Yes. Under **End this task**, choose **When any of the below conditions are TRUE:** and tick **At exact date**. You can combine it with the other conditions.

---

## 12. Common Mistakes & Gotchas

**Assuming the event Day Offset keeps MyCap timing in sync.** The event's Day Offset only pre-fills the delay when a task is first set up for that event. If you change the Day Offset afterwards, or the pre-filled value was not what you wanted, the MyCap schedule does not follow. If tasks appear at unexpected times, check the delay in the task settings for each event.

**Expecting Fixed to mean calendar dates.** Fixed schedules take day numbers counted from each participant's install or baseline date. For a calendar cutoff shared by all participants, use the **At exact date** end condition.

**Expecting missed tasks to be completable.** **Allow retroactive completion?** is off by default. If participants should be able to catch up on missed Repeating or Fixed occurrences, turn it on (and set the "up to N days" limit if late data should be refused after a window).

**Leaving a new task on the default schedule.** A newly created task defaults to Infinite with no end. Set the intended schedule before you publish.

**Forgetting to publish after changing schedules.** Schedule changes are not visible to participants until a new MyCap version is published. Participants will continue to see the old schedule until then.

**Setting Active Tasks up before designating them to events (longitudinal).** Active Tasks must be designated to events on the instrument–event mapping page before you can configure them as MyCap tasks. Attempting to set up an Active Task before event designation will result in it not appearing for scheduling.

**Editing schedules of active tasks in production.** REDCap warns that existing participants' schedules are updated and tasks they already completed may become available again, and that edits in production cannot be previewed on a device before they are released. Test the change in development first — see [RC-MYCAP-08 — Testing MyCap](RC-MYCAP-08_Testing-MyCap.md).

> **Version caveat (REDCap 16 LTS and 17.3 LTS):** The production warning on the task settings page is not shown (it is present in 17.6, added in the 17.4.3 and 17.5.3 Standard releases). The risk is the same: on the LTS lines, test schedule changes in a development copy before editing a production project.

**Not setting an end condition when appropriate.** Without an end condition, a Repeating or Infinite task runs indefinitely. If the study has a defined endpoint, set an end condition (after N days, after N completions, or at an exact date) so tasks stop appearing after study completion.

---

## 13. Related Articles

- [RC-MYCAP-02 — MyCap: Designing Instruments for MyCap](RC-MYCAP-02_Designing-Instruments-for-MyCap.md) (baseline date setup, publishing)
- [RC-MYCAP-05 — MyCap: App Settings & Participant Management](RC-MYCAP-05_App-Settings-and-Participant-Management.md) (notification time settings)
- [RC-MYCAP-06 — MyCap: Active Tasks & Mobile Toolbox](RC-MYCAP-06_Active-Tasks-and-Mobile-Toolbox.md)
- [RC-MYCAP-07 — MyCap: Advanced Features — FDL, MLM, and Survey Links](RC-MYCAP-07_Advanced-Features-FDL-MLM-Survey-Links.md) (Form Display Logic with scheduling considerations)
- [RC-MYCAP-08 — MyCap: Testing](RC-MYCAP-08_Testing-MyCap.md) (schedule testing workflow)
- [RC-LONG-01 — Longitudinal Project Setup](RC-LONG-01_Longitudinal-Project-Setup.md)
- [RC-LONG-02 — Repeated Instruments & Events Setup](RC-LONG-02_Repeated-Instruments-and-Events-Setup.md)
