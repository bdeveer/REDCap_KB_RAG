

**MyCap: Active Tasks & Mobile Toolbox**

| **Article ID** | [RC-MYCAP-06 — MyCap: Active Tasks & Mobile Toolbox](RC-MYCAP-06_Active-Tasks-and-Mobile-Toolbox.md) |
|---|---|
| **Domain** | MyCap Mobile App |
| **Applies To** | Projects with MyCap enabled; Active Tasks availability varies by device OS and app version |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — MyCap behaviour checked against source code; pages not re-captured |
| **Prerequisite** | [RC-MYCAP-03 — MyCap: Task Scheduling](RC-MYCAP-03_Task-Scheduling.md)|
| **Version** | 1.1 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-MYCAP-02 — MyCap: Designing Instruments for MyCap](RC-MYCAP-02_Designing-Instruments-for-MyCap.md); [RC-MYCAP-03 — MyCap: Task Scheduling](RC-MYCAP-03_Task-Scheduling.md)|
| **Synonyms** | what are mycap active tasks; sensor-based assessments using the phone hardware; gait analysis and audio recording in mycap; nih toolbox cognitive assessments in mycap; mobile toolbox mtb setup; which devices support mycap active tasks; capture accelerometer or microphone data; schedule an active task in mycap |

---

## 1. Overview

This article covers MyCap Active Tasks and the Mobile Toolbox (MTB). Active Tasks are sensor-based assessments built into the MyCap app that use the device's hardware (accelerometer, microphone, camera, gyroscope) to capture objective performance data. The Mobile Toolbox is a set of cognitive assessments from the NIH Toolbox available as a special Active Task type. This article describes the available task categories, individual tasks, device compatibility, configurable settings, and scheduling considerations. Active Tasks are distinct from instrument-based surveys — they are preconfigured assessments, not custom REDCap instruments.

---

## 2. Key Concepts & Definitions

**Active Task**

A preconfigured, sensor-based assessment in MyCap that uses device hardware to capture objective data. Active Tasks are not built from REDCap instruments — they are bundled capabilities of the MyCap app. Examples: gait analysis using the accelerometer, audio recording, tone audiometry using headphone output.

**Mobile Toolbox (MTB)**

A set of cognitive assessments from the NIH Toolbox (National Institutes of Health), integrated into MyCap. MTB tasks measure cognitive domains including processing speed, attention, memory, and executive function. Available as of REDCap v14.3.8.

**Supplemental Data**

General metadata about an Active Task result, stored as JSON in the field annotated with `@MC-TASK-SUPPLEMENTALDATA`. It does not hold the raw sensor readings: raw sensor, audio and image output goes into the task's own file upload fields.

**Serialized Result**

A zip file containing the raw result of an Active Task, stored in the file field annotated with `@MC-TASK-SERIALIZEDRESULT`. Used for advanced export and analysis.

**MyCap App Fields**

When you add an Active Task, REDCap creates all required fields for you: the task's own result fields plus seven MyCap fields (UUID, start date, end date, schedule date, status, supplemental data and serialized result) under a section header **MyCap App Fields - Do Not Modify**. These fields are hidden on surveys. Don't modify or delete them.

**Task Configuration**

Active Tasks have configurable parameters (e.g., duration, rest period, hand or limb side) that the study team sets during project setup. These parameters shape what the participant experiences during the task.

---

## 3. Device Compatibility

Active Task availability depends on the participant's device operating system and which version of MyCap they are using (Classic vs. current).

| Active Task | MyCap Classic — iOS | MyCap Classic — Android | MyCap (current) — iOS | MyCap (current) — Android |
|---|---|---|---|---|
| Tapping Speed | ✓ | ✓ | ✓ | ✓ |
| Selfie Capture | ✗ | ✓ | ✓ | ✓ |
| Audio Recording | ✗ | ✓ | ✓ | ✓ |
| Range of Motion | ✓ | ✗ | ✓ | ✓ |
| Gait and Balance (Short Walk) | ✓ | ✗ | ✓ | ✓ |
| Fitness | ✓ | ✗ | ✓ | ✓ |
| Timed Walk | ✓ | ✗ | ✓ | ✓ |
| Spatial Memory | ✓ | ✗ | ✓ | ✓ |
| Stroop Test | ✓ | ✗ | ✓ | ✓ |
| Trail Making Test | ✓ | ✗ | ✓ | ✓ |
| PSAT / PAVSAT | ✓ | ✗ | ✓ | ✓ |
| Tower of Hanoi | ✓ | ✗ | ✓ | ✓ |
| Sustained Phonation | ✓ | ✗ | ✓ | ✓ |
| Tone Audiometry | ✓ | ✗ | ✓ | ✓ |
| 9-Hole Peg Test | ✓ | ✗ | ✓ | ✓ |
| Amsler Grid | ✓ | ✗ | ✓ | ✓ |
| Speech in Noise | ✗ | ✗ | ✗ | ✗ |
| Environment SPL | ✗ | ✗ | ✗ | ✗ |
| dBHL Tone Audiometry | ✗ | ✗ | ✗ | ✗ |

Reaction Time and Speech Recognition also appear in REDCap's task list as partially implemented, like Speech in Noise, Environment SPL and dBHL Tone Audiometry. None of these five has an **Add** button, so you can't add them to a project.

> **Note:** MyCap Classic is retired as of August 2024. All new projects should direct participants to the current (purple) MyCap app. The Classic column is shown for reference only, for projects with participants still on legacy devices.

---

## 4. Active Task Categories

### 4.1 Motor and Fitness Tasks

Motor and fitness tasks assess physical function using the device's accelerometer, gyroscope, and touch screen. In the **Import Active Task** list, Range of Motion, Gait and Balance (Short Walk) and Tapping Speed sit under **Motor**; Fitness and Timed Walk sit under **Fitness**.

**Range of Motion**
Assesses shoulder or knee range of motion. The participant holds the phone on the body part being assessed and moves through a specified range of motion while the accelerometer tracks the angle.
- Configurable: body part (shoulder / knee), limb side (left / right). There is no repetitions setting.

**Tapping Speed**
Assesses hand-finger dexterity by having the participant alternately tap two on-screen buttons as fast as possible for a set duration.
- Configurable: duration (seconds), hand (left / right / both).
- Compatible: iOS and Android (all versions).

**Gait and Balance (Short Walk)**
Assesses gait and balance using the accelerometer. The participant walks while holding the phone, then stands still for a rest period.
- Configurable: number of steps per leg, rest duration.

**Fitness**
Assesses fitness through a timed walk followed by a rest period, while the app records motion data.
- Configurable: walk duration, rest duration. It is not a step test.

**Timed Walk**
Assesses walking speed over a defined distance. The participant walks a straight path while the app times the walk.
- Configurable: distance (metres), time limit.

### 4.2 Cognition Tasks

Cognition tasks assess cognitive function using on-screen interactive tests.

**Spatial Memory**
Assesses short-term spatial memory. A sequence of tiles lights up; the participant must reproduce the sequence by tapping the tiles in order.
- Configurable: number of rounds, memory span range.

**Stroop Test**
Assesses selective attention and cognitive flexibility. The participant identifies the ink color of color words (e.g., the word "RED" printed in blue ink).
- Configurable: number of trials.

**Trail Making Test**
Assesses processing speed and cognitive flexibility (analog of the neuropsychological paper-and-pencil test). The participant connects numbered (and lettered) dots in sequence.
- Configurable: trials (numbers only / numbers and letters).

**PSAT / PAVSAT (Paced Auditory/Visual Serial Addition Test)**
Assesses working memory and information-processing speed. The participant hears or sees numbers and must add each number to the previous one.
- Configurable: mode (Auditory and Visual, also called PAVSAT / Auditory only / Visual only), inter-stimulus interval, stimulus duration, series length.

**Tower of Hanoi**
Assesses problem-solving and planning. The participant moves disks between pegs to recreate a target configuration using the fewest moves.
- Configurable: number of disks.

### 4.3 Speech Tasks

Speech tasks use the device microphone to capture audio for acoustic analysis.

**Sustained Phonation (Vowel Phonation)**
Assesses vocal quality and respiratory function. The participant holds a sustained vowel sound ("ahhh") into the microphone for a set duration. The app records the audio.
- Configurable: duration (seconds).

**Audio Recording**
A general-purpose audio capture task. The participant speaks or reads aloud; the app records the audio.
- Configurable: duration, prompt text.
- Compatible: iOS and Android (current MyCap only for iOS).

### 4.4 Hearing Task

**Tone Audiometry**
Assesses hearing thresholds across frequency ranges. The participant listens through headphones and responds when they hear a tone. The app maps the hearing threshold curve.
- Configurable: tone duration, instruction text. There are no frequency or ear settings.
- Requires: headphones connected to the device.

### 4.5 Hand Dexterity and Vision Tasks

**9-Hole Peg Test**
Assesses fine motor dexterity. The participant places virtual pegs into holes on screen as quickly as possible.
- Configurable: dominant hand (left / right), number of pegs, threshold, time limit, rotated.
- Listed under **Hand Dexterity** in the task list.

**Amsler Grid**
Assesses central visual field for distortions (used in macular degeneration monitoring). The participant covers one eye and views the Amsler grid image, then marks any distorted areas.
- Configurable: intended-use text only. Both eyes are always captured.
- Amsler Grid and Selfie Capture are listed under **Vision** in the task list.

**Selfie Capture**
Captures a photo of the participant's face using the front-facing camera. Can be used for face-based assessments.
- Compatible: Android (MyCap Classic); iOS and Android (current MyCap).

---

## 5. Mobile Toolbox (MTB)

The Mobile Toolbox provides NIH Toolbox cognitive assessments within MyCap.

- **REDCap version required:** v14.3.8 or later.
- MTB tasks measure cognitive domains including processing speed, attention, memory, and executive function — the same domains assessed by standard NIH Toolbox instruments.
- MTB tasks are added in **Online Designer > Import Active Task**, on the **Mobile Toolbox** tab (separate from the **Active Tasks** tab for standard tasks).
- The tab lists 11 English tasks (one of them deprecated) and 8 Spanish tasks. A further 5 experimental tasks, marked as not yet validated, appear only if they have been turned on for your REDCap server.
- The **Mobile Toolbox - PROMs** tab imports PROMIS measures from the REDCap Shared Library (**Import from REDCap Library**), formatted for MyCap administration.
- MTB tasks run only in the current MyCap app, on both iOS and Android.
- MTB availability is set for the whole REDCap server, not per project. If the Mobile Toolbox tab is missing, ask your REDCap administrator.
- MTB tasks use the same four schedule types as other MyCap tasks (One-time, Infinite, Repeating, Fixed). See [RC-MYCAP-03 — MyCap: Task Scheduling](RC-MYCAP-03_Task-Scheduling.md)
- MTB scores are stored in the task's own fields. REDCap also creates the standard MyCap App Fields (including `@MC-TASK-SUPPLEMENTALDATA` and `@MC-TASK-SERIALIZEDRESULT`) and, on 17.3 and later, a **JSON Export** file field. REDCap creates all required fields; don't modify or delete them.

> **Version caveat (16.0 LTS):** MTB tasks don't get the extra **JSON Export** file field on 16.0 LTS. Use the score fields and the Serialized Result file instead, or upgrade to 17.3 LTS or later if you need the JSON export.

---

## 6. Setting Up Active Tasks

### 6.1 For Traditional (Non-Longitudinal) Projects

1. Open the **Online Designer** and click **Import Active Task**.
2. Choose the **Active Tasks**, **Mobile Toolbox** or **Mobile Toolbox - PROMs** tab.
3. Click **Add** next to the task you want.
4. Name the new instrument. REDCap creates the instrument with all required fields and opens the task settings page.
5. Configure the task-specific parameters.
6. Set the schedule (see [RC-MYCAP-03 — MyCap: Task Scheduling](RC-MYCAP-03_Task-Scheduling.md)). In non-longitudinal projects the new task starts with a default Infinite schedule.
7. Save the task.
8. Publish the project.

REDCap makes the new instrument repeating automatically.

### 6.2 For Longitudinal Projects

In longitudinal projects, import the task first, then designate it:

1. Follow steps 1–4 above to import the Active Task.
2. REDCap prompts you to designate the new instrument to one or more events. Complete the designation.
3. REDCap returns you to the task settings page; finish configuring and scheduling the task per event.
4. Publish after configuration.

> **Important:** You don't need to designate an Active Task to events before importing it. The instrument doesn't exist until you import it, and REDCap walks you through the event designation as part of setup.

---

## 7. Capturing Active Task Data

REDCap creates all the fields an Active Task needs when you import it:

- **Task result fields**: the task's own fields. Raw sensor, audio and image output is saved in task-specific file upload fields.
- **MyCap App Fields**: seven fields under the section header **MyCap App Fields - Do Not Modify** (UUID, start date, end date, schedule date, status, supplemental data and serialized result). They are hidden on surveys.
  - **`@MC-TASK-SUPPLEMENTALDATA`**: general metadata about the result, as JSON. It does not contain the raw sensor data.
  - **`@MC-TASK-SERIALIZEDRESULT`**: a zip file of the raw result, for external analysis tools.

REDCap creates all required fields; don't modify or delete them.

---

## 8. Common Questions

**Q: Can I use Active Tasks on both iOS and Android?**

**A:** Most Active Tasks are available on both iOS and Android in the current MyCap app (purple logo). See the compatibility table in Section 3. Speech in Noise, Environment SPL, dBHL Tone Audiometry, Reaction Time and Speech Recognition can't be added on either platform.

**Q: Do participants need any special equipment for Active Tasks?**

**A:** Most Active Tasks require only the participant's mobile device. Tone Audiometry requires headphones connected to the device. Gait and Balance tasks require the participant to be able to walk.

**Q: How is Active Task data stored in REDCap?**

**A:** In fields REDCap creates when you import the task. Results go into the task's own fields (raw sensor, audio and image output in task-specific file fields). The MyCap App Fields hold the UUID, start date, end date, schedule date, status, supplemental data (`@MC-TASK-SUPPLEMENTALDATA`, general result metadata as JSON) and serialized result (`@MC-TASK-SERIALIZEDRESULT`, a zip of the raw result). The standard `@MC-TASK-*` annotations are described in [RC-MYCAP-02 — MyCap: Designing Instruments for MyCap](RC-MYCAP-02_Designing-Instruments-for-MyCap.md). REDCap creates all required fields; don't modify or delete them.

**Q: What is the Mobile Toolbox and how is it different from standard Active Tasks?**

**A:** The Mobile Toolbox (MTB) is a set of NIH Toolbox cognitive assessments integrated into MyCap. Unlike standard Active Tasks (which use device sensors for physical or perceptual measurements), MTB tasks are standardized cognitive instruments with normative data from the NIH Toolbox. MTB requires REDCap v14.3.8 or later.

**Q: Can I add my own custom active tasks?**

**A:** No. Active Tasks are a fixed set of preconfigured assessments built into the MyCap app. You cannot create custom sensor-based tasks through the REDCap interface.

**Q: My study participants have a mix of iOS and Android devices. Which Active Tasks can I use?**

**A:** On the current MyCap app, Tapping Speed, Selfie Capture, Audio Recording, and all motor, cognition, and hearing tasks are available on both iOS and Android. Speech in Noise, Environment SPL, dBHL Tone Audiometry, Reaction Time and Speech Recognition can't be added on either. Select tasks that are compatible with all device types in your study.

---

## 9. Common Mistakes & Gotchas

**Skipping the event designation prompt in longitudinal projects.** Import the Active Task first; REDCap then prompts you to designate the new instrument to events before you finish the task settings. Complete that step, or the task has no event to be scheduled in.

**Editing or deleting the MyCap App Fields.** REDCap creates all required fields when you import an Active Task, including the seven fields under **MyCap App Fields - Do Not Modify**. Don't modify or delete them, and don't add your own `@MC-TASK-*` fields; the app needs the fields exactly as REDCap created them.

**Looking for raw sensor data in Supplemental Data.** `@MC-TASK-SUPPLEMENTALDATA` holds general result metadata only. Raw sensor, audio and image output is in the task's own file fields, and the full raw result is in the Serialized Result zip file.

**Using tone audiometry without ensuring participants have headphones.** Tone Audiometry requires headphones. If participants attempt the task with device speakers, results will be inaccurate. Specify in participant instructions that headphones are required.

**Relying on Active Tasks not supported on Android when your study population uses Android devices.** Before finalizing your MyCap project, verify that all selected Active Tasks are compatible with the operating systems your participants actually use. See the compatibility table in Section 3.

**Not republishing after adding or removing an Active Task.** Like instrument-based tasks, Active Task changes require publishing before participants see them on their devices.

---

## 10. Related Articles

- [RC-MYCAP-02 — MyCap: Designing Instruments for MyCap](RC-MYCAP-02_Designing-Instruments-for-MyCap.md) (task metadata annotations)
- [RC-MYCAP-03 — MyCap: Task Scheduling](RC-MYCAP-03_Task-Scheduling.md) (scheduling Active Tasks)
- [RC-MYCAP-08 — MyCap: Testing](RC-MYCAP-08_Testing-MyCap.md) (testing Active Task appearance and functionality)
