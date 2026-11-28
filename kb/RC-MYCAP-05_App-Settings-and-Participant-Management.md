

**MyCap: App Settings & Participant Management**

| **Article ID** | [RC-MYCAP-05 — MyCap: App Settings & Participant Management](RC-MYCAP-05_App-Settings-and-Participant-Management.md) |
|---|---|
| **Domain** | MyCap Mobile App |
| **Applies To** | Projects with MyCap enabled; App Settings need the **Project Design and Setup** user right, participant pages need the **MyCap Participants** user right |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — MyCap behaviour checked against source code; pages not re-captured |
| **Prerequisite** | [RC-MYCAP-01 — MyCap: Overview & Enabling](RC-MYCAP-01_MyCap-Overview-and-Enabling.md) |
| **Version** | 1.3 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-MYCAP-02 — MyCap: Designing Instruments for MyCap](RC-MYCAP-02_Designing-Instruments-for-MyCap.md); [RC-MYCAP-04 — MyCap: Participant Onboarding](RC-MYCAP-04_Participant-Onboarding.md)|
| **Synonyms** | how do i customize the mycap app appearance; set up about pages contacts and links in mycap; change the mycap app theme and notifications; track which participants have joined mycap; send messages and announcements to mycap participants; troubleshoot mycap sync issues; mycap participant management hub; brand the mycap app for my study |

---

## 1. Overview

This article covers two related areas of the MyCap project configuration: App Settings and Participant Management. App Settings control how the app presents itself to participants — including the About pages, Contacts, Links, Theme, and Notification settings. Participant Management is the central hub for tracking who has joined, sending messages and announcements, and troubleshooting sync issues. App Settings are opened with the **MyCap App Settings** button in the Online Designer or on the Project Setup page; Participant Management is the **MyCap Participant Management** link under **Data Collection** in the left-hand project menu.

---

## 2. Key Concepts & Definitions

**App Settings**

The section of the MyCap configuration where the study team customizes the app's appearance and branding for their project. Changes to App Settings require publishing before participants see them.

**About Page**

A customizable page within the MyCap app where the study team provides information about the project. Displayed to participants in the app's project information area.

**Contacts**

A section of App Settings where the study team lists contact information for participants who need help (e.g., coordinator phone number, study email). Must not include MyCap or Vanderbilt contact information.

**Links**

A section of App Settings where the study team can provide web links relevant to the study (e.g., study website, participant portal). Links can optionally include appended project or participant codes for integration with external participant portals.

**Theme**

Visual customization of the MyCap app's color scheme using Material Design. Currently available on iOS only; not available on Android.

**Additional Settings** *(called **Notification Settings** below 17.5.0)*

The App Settings tab that holds the time of day at which MyCap sends push notifications to participants on days a task is due (default 8:00 AM local device time) and, from 17.5.0, whether participants may send messages to the study team.

**Participant Management**

The central hub in the MyCap section for tracking participant enrollment status, sending messages, sending announcements, and reviewing sync issues.

**Message**

A direct message sent to one specific participant through MyCap. Participants receive a push notification and see the message in the app.

**Announcement**

A broadcast message sent to all participants in the project (or, when sent by a user in a Data Access Group, to that group's participants). Useful for study-wide communications (e.g., app update reminders, study milestone messages).

**Sync Issue**

A record kept when REDCap receives a result from the app but cannot save it into the project. The data is held on the **App Sync Issues** tab of Participant Management until staff deal with it.

**Publish**

The action of pushing the current App Settings and project configuration to participants' devices. Required after any App Settings change.

---

## 3. App Settings

App Settings are opened with the **MyCap App Settings** button, found in the Online Designer and on the Project Setup page. You need the **Project Design and Setup** user right. All App Settings changes require publishing before taking effect on participants' devices.

### 3.1 About Pages

About pages provide participants with information about the study. They appear in the app's project information section.

- **Content:** each page has a required **title** and required **content** text. The content can optionally be composed in a rich text editor.
- **Image:** each page shows either a system image or a custom image you upload (GIF, JPG, JPEG, BMP or PNG). A square image of about 1024 × 1024 pixels is a sensible choice for a crisp display.
- **Minimum requirement:** At least one About page is required. The home/first About page cannot be deleted.
- **Multiple pages:** You can add multiple About pages to present extended project information (e.g., overview, contact procedures, FAQs).
- **Order:** Pages can be reordered.

> **From 16.0.8:** the About page content can be composed in a **rich text editor**, so formatted content appears in the app rather than plain text.

> **Version caveat (17.6+):** REDCap 17.6 lets you pipe values into About page, Contacts and Links text. On the 17.3.x and 16.0.x LTS lines, piping is not supported there — write the text as fixed wording, or check your version before relying on piped values.

> **From 15.4.2 — Contacts, Links and About pages are Data Access Group specific.** Different DAGs can be given different content. Content not assigned to any DAG is shown to everyone; a participant in a DAG sees that content **plus** their group's items. Put shared content in the no-DAG items and only site-specific details (for example each site's coordinator) in the DAG items, or participants will see duplicates.

### 3.2 Contacts

The Contacts section allows the study team to provide participant-facing contact information. Contacts appear on the app's **Get Support** page.

- Each contact has a **name** (required) and optional title, phone number, email, website and additional information.
- **Do not include MyCap or Vanderbilt contact information.** This section is for study-specific contacts only. Participants should contact study staff, not MyCap's development team.
- Contacts appear in the app under the project's contact section, giving participants a way to reach study staff directly from the app.

### 3.3 Links

The Links section allows the study team to add web links that participants can access from within the app.

- Each link has a display label, a URL and an icon.
- Links can include dynamic appended values using MyCap's link append feature:
  - Append the **project code** to the URL for project-level identification.
  - Append the **participant code** to the URL for participant-level identification.
  - This enables integration with external participant portals or result websites that need to identify the study and/or individual participant.

### 3.4 Theme

The Theme setting allows customization of the app's color scheme using Material Design color options.

- Choose a preset theme, or define a custom theme by setting its five colors.
- Available on **iOS only**. Android does not support MyCap theme customization.
- The selected theme colors are applied to the app's interface elements (buttons, highlights) for the project.
- After publishing, participants may need to force-close and reopen the app before the new theme shows.

> **From 15.8.4:** the **Purple** theme is the default for newly created projects, whether created from a project template or by enabling MyCap on an existing project. The same release corrected the Purple swatch shown on the App Settings page so it matches what actually renders in the app — on earlier versions the preview and the app disagreed.

### 3.5 Additional Settings (Notification Time and Participant Messaging)

> **Renamed in 17.5.0 (Standard).** This tab was called **Notification Settings**. It was renamed **Additional Settings** when the participant-messaging option was added. On the 17.3.x LTS line and earlier it is still **Notification Settings** and has no messaging option.

**Notification time** controls the time of day at which MyCap sends push notifications to participants on days when a task is due.

- **Default:** 8:00 AM local device time.
- **Format:** 24-hour time format (e.g., 08:00, 20:00).
- All participants in the project receive notifications at the same configured time.
- Per-participant notification time customization is not currently supported.

**Allow participants to send messages to the project user(s)** *(17.5.0+)* — selected by default. Deselect it to turn off incoming messages from participants. Participants still receive announcements and messages sent by REDCap users; they just cannot reply or start a thread. Use this for studies with no staff capacity to monitor a MyCap inbox — a message nobody reads is worse than no channel at all.

---

## 4. Publishing App Settings Changes

After making any change to App Settings (About, Contacts, Links, Theme, Additional Settings):

1. Click the **Publish new MyCap version** button at the top of the Online Designer or the App Settings page (requires the **Project Design and Setup** user right).
2. If REDCap lists issues with your MyCap tasks, review and fix them. The dialog shows task issues, not a summary of what changed.
3. Confirm the publish.

The button is greyed out when nothing has changed since the last published version. In Production, if the publish dialog reports task warnings that need a fix, enter Draft Mode to make the fix first.

Participants receive the updated App Settings on their next app open with internet connectivity.

---

## 5. Participant Management

Participant Management is opened from the **MyCap Participant Management** link under **Data Collection** in the left-hand project menu. You need the **MyCap Participants** user right. It serves as the central hub for all participant-level activity in MyCap.

Besides the participant list, the page has tabs for **Messages** (Inbox, Outbox, Announcements and email notification settings), **App Sync Issues** and **Help**. You can also set participant display logic and edit invitation templates here, and the Inbox has an **Action Needed?** flag for tracking which participant messages still need a reply.

### 5.1 Participant Status Overview

The participant list shows a row for each record in the project with MyCap-relevant status information:

| Column | Description |
|---|---|
| Custom Participant Label | The label defined in **Custom Participant Label** (see 5.1a) |
| Record | The REDCap record name |
| Install Date | When the participant joined the project in the app; empty until they join |
| Baseline Date | Shown only if the baseline date setting is enabled |
| Invite Participant | Access to the App Link and QR code for joining |
| Action | **Messages** link (greyed out until the participant joins) and **Enable/Disable** |
| Last accessed *(16.0.6+)* | The last time the participant opened the project in the MyCap app |
| App Version *(17.0.1+)* | The MyCap app version the participant used to access the project |
| Device Info *(17.2.2+)* | Information about the device the participant accessed the project from |

> **Version caveat (LTS lines):** the 16.0.x LTS line already has the **App Version** column, despite the 17.0.1 label above. **Device Info** is not on 16.0.x LTS; it is on 17.3.x LTS and later. If a column is missing, check your REDCap version before suspecting a configuration problem.

Sync issues are not a column in this table. They are listed on their own **App Sync Issues** tab (see 5.5). From 15.4.1 that list and its detail popup include a **Record ID** column linked to the record.

The three newer columns exist for diagnosing "it isn't working on my phone" reports. **Last accessed** distinguishes a participant who has stopped using the app from one whose data is failing to sync; **App Version** and **Device Info** identify participants on an old app build or an unusual device before you start investigating the project configuration.

> **Note (15.5.5+):** The Participant List page was optimised for performance and loads substantially faster on projects with many records. If you are on an earlier version and the page is slow, that is a known characteristic rather than a configuration problem.

#### Disabling and enabling participants

A participant can be **disabled** and later **enabled** from this page.

> **Terminology changed in 15.3.3.** This action was previously labelled **Delete/Undelete** and is now **Disable/Enable**. The rename reflects what actually happens — the participant's record and data are not deleted. The same release added the ability to notify the participant with a custom message when they are disabled or enabled.

Disabling is enforced in the app, not merely in REDCap: from 15.3.3 the app is told that a participant is disabled or deleted, so they **cannot rejoin using an existing QR code or dynamic link** and no longer see tasks to complete.

- **Disabled** participants who already joined lose their tasks but can still exchange messages with the study team. They receive no announcement push notifications.
- **Enable** lets the participant join or rejoin.
- The optional custom notification on disable/enable is delivered as an in-app message with a push notification.
- **Deleting the record** removes the participant entirely, and the app is told the participant was deleted. Use Disable if you may need them back.

### 5.1a Custom Participant Label

The **Custom Participant Label** on the Participant List page controls how participants are identified in the table. From **15.8.4** the field suggests valid variable names and smart variables as you type, which removes most of the guesswork about what is available to reference.

### 5.2 Invitations

From Participant Management, you can see whether a participant has joined (the **Install Date** column is filled in once they have). For participants who have not yet joined, use the **Invite Participant** column to:

- Copy or resend the App Link.
- Display or download their QR code.

For automated invitation workflows, see [RC-MYCAP-04 — MyCap: Participant Onboarding](RC-MYCAP-04_Participant-Onboarding.md) — Participant Onboarding.

### 5.3 Sending Messages

Messages are direct communications to one participant at a time. They appear in the participant's app as a message notification.

**To send a message to a participant:**
1. Locate the participant's row in Participant Management.
2. Click **Messages** in the **Action** column. The link is greyed out until the participant has joined.
3. Enter the message body. Messages have no subject line.
4. Send it now, or schedule it for a later date and time.

There is no bulk message to a selection of participants. To reach everyone, send an announcement (Section 5.4).

The participant receives a push notification and the message appears in the MyCap app's messages section.

#### Composing and scheduling

| Capability | Version |
| --- | --- |
| **Rich text editor** for messages and announcements, allowing limited formatting and clickable links | 15.0.3 |
| **Search within a message thread**, from the Message history popup | 15.8.4 |
| **Search on the Announcements tab**, matching the Inbox and Outbox tabs, plus text filtering on all three | 16.0.6 |
| **Schedule at a certain date/time** — send a message or announcement later rather than immediately | 16.0.9 |
| **Download all messages as CSV**, covering Inbox, Outbox and auto-generated messages such as Joined, Rejoined and Deleted | 16.1.4 |

> **Version caveat (16.0.x LTS):** the **Download all messages** CSV is not on the 16.0.x LTS line; it is on 17.3.x LTS and later. On 16.0.x, use the Inbox and Outbox tabs or the project logging instead.

The CSV download is the practical route to an audit trail of participant communication, since it captures the automatic system messages alongside the ones staff sent.

#### Email notifications on incoming messages *(15.7.0+)*

A tab under **Messages** lets you compose **email notifications sent to specified addresses whenever a MyCap participant sends a message** into the project.

This closes a real gap: without it, a participant's message sits in the MyCap inbox until somebody thinks to look. Study teams that check the app irregularly can miss a participant question for days.

Where **Data Access Groups** are in use, the notification configuration is DAG-aware, so each group's staff can be notified about their own participants rather than everyone's.

### 5.4 Sending Announcements

Announcements are broadcast to all participants in the project simultaneously.

1. In Participant Management, go to **Messages > Announcements** and click **Create New Announcement**.
2. Enter the announcement body. Announcements have no subject line.
3. Send it now, or schedule it for a later date and time.

Enrolled participants receive the announcement as a push notification and it appears in the app. Keep in mind:

- An announcement created by a user assigned to a **Data Access Group** reaches only that group's participants.
- Disabled participants get no push notification.
- Participants who join later still see past announcements in the app, so word them so they still make sense later.

**Appropriate uses for announcements:**
- Reminding participants to update the MyCap app.
- Notifying participants of a study milestone or change.
- Sending holiday or seasonal messages.
- Communicating maintenance windows.

### 5.5 Troubleshooting Sync Issues

When REDCap receives a task result from the app but cannot save it into the project, it stores the data as a sync issue on the **App Sync Issues** tab of Participant Management. The app is told the upload succeeded, so it does **not** resend the data. The sync issue is the only copy on the server.

**To review a sync issue:**
1. Open the **App Sync Issues** tab.
2. Open the issue to review the error description and the data the app sent. This typically shows which instrument or record was affected and the nature of the error.

**Common causes of sync issues:**
- The participant's record has been deleted in REDCap.
- The instrument the participant completed is no longer enabled for MyCap.
- A field on the instrument has been deleted or renamed after the participant completed the task.
- The participant's record has been locked.

**Resolution:**
1. Enter the data from the sync issue into the correct record and instance by hand.
2. Mark the sync issue as resolved.
3. Correct the cause in REDCap (e.g., re-enable the instrument, restore the deleted field, unlock the record).

Fixing the cause prevents future sync issues, but it does **not** replay the data already held in a sync issue. The participant's app will not send it again. If you cannot work out where the data belongs, contact your REDCap administrator.

---

## 6. Common Questions

**Q: Can I customize the notification time per participant?**

**A:** No. Notification time is a project-level setting that applies to all participants. Per-participant notification scheduling is not currently supported. Participants can sometimes adjust their device-level notification settings, but the MyCap app's push notification time itself is set project-wide.

**Q: What happens if I do not publish after changing App Settings?**

**A:** Participants continue to see the previous version of the App Settings. Changes are staged but not delivered until a Publish action is performed.

**Q: Can participants see messages from the study team in the app?**

**A:** Yes. Messages sent via Participant Management appear in the participant's MyCap app in a messages inbox. The participant also receives a push notification.

**Q: Can I stop participants sending messages to the study team?**

**A:** From 17.5.0, yes. In **App Settings > Additional Settings**, deselect **Allow participants to send messages to the project user(s)**, then publish. Participants still receive your messages and announcements. Below 17.5.0 there is no way to turn incoming messages off — set up email notifications on incoming messages (Section 5.3) so they are at least seen.

**Q: How do I tell MyCap submissions apart from staff data entry in the logging?**

**A:** From 17.5.3 (Standard), MyCap task submissions are logged under the username **`[mycap respondent]`**, and the action description reads **(MyCap - API)** instead of **(API)**. The same label appears in the Data History popup on the form. On earlier versions, MyCap submissions are logged as ordinary API activity. See [RC-LOG-01 — Logging (Project Audit Trail)](RC-LOG-01_Logging-Project-Audit-Trail.md).

**Q: How do I know if a participant has joined?**

**A:** The **Install Date** column in Participant Management is filled in once a participant has joined the project in the app. From 16.0.6, **Last accessed** shows when they last opened the project.

**Q: Can I delete an About page?**

**A:** The home (first) About page cannot be deleted — at least one About page must exist. Additional pages can be deleted.

**Q: What format should About page images be?**

**A:** REDCap accepts GIF, JPG, JPEG, BMP and PNG, or you can use one of the system images. A square PNG of about 1024 × 1024 pixels is the safe choice for a crisp display; test it on a device before going live.

**Q: Can the links in the Links section include participant-specific information?**

**A:** Yes. When adding a link in App Settings, you can configure it to append the project code, participant code, or both to the URL. This enables integration with external websites or portals that need to identify the participant.

---

## 7. Common Mistakes & Gotchas

**Including MyCap or Vanderbilt contact information in the Contacts section.** The Contacts section is for study-specific contacts only. Do not include MyCap support or Vanderbilt University contact details. Participants with app technical issues should be directed to the study team, who can then contact REDCap support if needed.

**Forgetting to publish after App Settings changes.** App Settings changes — including About page updates, new contacts, theme changes, and notification time changes — are not visible to participants until the project is published. Always publish after making App Settings changes.

**Sending announcements for individual participant issues.** Announcements go to all participants. For issues specific to one participant, use the direct message feature instead.

**Expecting the Android theme to apply.** The Theme customization is iOS-only. Android participants see the default MyCap interface regardless of the theme setting.

**Not checking sync issues promptly.** Unresolved sync issues mean participant data is not reaching the project. The app will not resend it, so it sits on the **App Sync Issues** tab until someone enters it by hand. Check that tab regularly, especially after making instrument changes (renaming or deleting fields can cause sync failures for participants who have completed tasks with those fields).

**Expecting content without a DAG to be a fallback.** About, Contacts and Links items with no DAG are shown to everyone, in addition to a participant's DAG items. Duplicating the same contact in both places shows it twice.

**Looking for a "MyCap" menu.** There is no MyCap section in the left-hand menu. App Settings and **Publish new MyCap version** are in the Online Designer; participants are under **Data Collection > MyCap Participant Management**.

---

## 8. Related Articles

- [RC-MYCAP-01 — MyCap: Overview & Enabling](RC-MYCAP-01_MyCap-Overview-and-Enabling.md)
- [RC-MYCAP-02 — MyCap: Designing Instruments for MyCap](RC-MYCAP-02_Designing-Instruments-for-MyCap.md) (publishing workflow)
- [RC-MYCAP-04 — MyCap: Participant Onboarding](RC-MYCAP-04_Participant-Onboarding.md) (invitation and joining methods)
- [RC-MYCAP-07 — MyCap: Advanced Features — FDL, MLM, and Survey Links](RC-MYCAP-07_Advanced-Features-FDL-MLM-Survey-Links.md)
- [RC-MYCAP-08 — MyCap: Testing](RC-MYCAP-08_Testing-MyCap.md) (testing App Settings and notifications)
