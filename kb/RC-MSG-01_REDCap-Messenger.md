

**REDCap Messenger**

| **Article ID** | [RC-MSG-01 — REDCap Messenger](RC-MSG-01_REDCap-Messenger.md) |
|---|---|
| **Domain** | Messenger |
| **Applies To** | All REDCap users; no project-specific setup required |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — Messenger behaviour checked against source code; pages not re-captured |
| **Prerequisite** | None |
| **Version** | 1.2 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-PROF-01 — My Profile: User Profile Settings](RC-PROF-01_My-Profile-User-Profile-Settings.md); [RC-USER-01 — User Rights: Overview & Three-Tier Access](RC-USER-01_User-Rights-Overview-and-Three-Tier-Access.md) |
| **Synonyms** | how do i message another redcap user; built-in chat for redcap; start a group conversation in redcap; send a secure direct message to a colleague; share files with other users inside redcap; is redcap messenger hipaa compliant; archive or delete a conversation; where do i find the messenger chat |

---

## 1. Overview

This article covers REDCap Messenger — a secure, built-in chat and file-sharing platform available to all REDCap users. Messenger allows users to send direct messages to individuals or communicate in group conversations without leaving REDCap. It is institution-hosted, designed so it can be used in HIPAA and 21 CFR Part 11 environments (subject to your institution's policies), and accessible from both the My Projects page and from within any individual project.

---

## 2. Key Concepts & Definitions

**REDCap Messenger**

A chat application built into REDCap that enables one-on-one and group messaging between REDCap users. Messenger is not an external service — it runs on the same server as your REDCap instance and inherits the same security and compliance posture.

**Conversation**

The primary organizational unit in Messenger. A conversation can be a direct (one-on-one) exchange or a group chat with multiple users. Each conversation has its own message history, member list, and title. Conversations can be archived or deleted by a conversation administrator.

**Conversation Administrator**

A user within a conversation who has management privileges: adding or removing members, renaming the conversation, making other members administrators, and archiving or deleting it. The user who creates a conversation is its first administrator, and any conversation administrator (not only the creator) can make other members administrators. A conversation must always keep at least one administrator. REDCap administrators are always treated as conversation administrators.

**Conversation Member**

A user who has been added to a conversation by an administrator but has not been granted administrator privileges. Members can view and post messages and attachments, edit or delete their own messages, download the conversation (**Download as Excel/CSV**), pin it, and leave it (**Remove self from conversation**). They cannot manage the conversation's members, title or status.

**@Mention (User Tagging)**

A way to notify a specific participant within a group conversation by typing `@username` in a message — for example, `@harrisjt`. Tagged users get an instant email notification if they are not currently logged in, as long as the Profile option for instant email notifications for Important messages and tagged messages is on (it is on by default).

**Important / Urgent Flag**

A checkbox available when composing a message that marks it as important or urgent. Like @mentions, Important messages trigger an instant email to offline members while that same Profile option is on (on by default).

**System Notifications and General Notifications**

Two notification channels that appear in the Messenger panel alongside your conversations:

- **System Notifications** — news from REDCap itself about new features and updates.
- **General Notifications** — posts from your REDCap administrators (e.g., server downtime notices).

These can generate email alerts. See section 6.3.

---

> **Note (15.7.4):** A **"Mark all conversations as read"** link appears at the bottom of the Messenger panel when open — useful where notification badges have accumulated across many conversations.

---

## 3. Accessing Messenger

### 3.1 From the My Projects Page

Messenger is accessible from the top navigation bar on the My Projects page. Click **Messenger** in the top navigation to open the Messenger panel on the left side of the screen.

### 3.2 From Within a Project

When working inside any REDCap project, Messenger appears near the top of the left-hand project menu. Clicking it opens the same Messenger panel — all conversations are global to your REDCap account, not scoped to a single project (though a conversation can optionally be linked to one project; see section 4.6).

Messenger does not appear on survey pages.

### 3.3 Opening and Closing the Panel

Clicking the Messenger link opens the panel as an overlay on the left side of the page. To close it, click the **X** at the top right of the panel. Messenger will alert you to new messages without requiring the panel to remain open.

The panel lists your 20 most recent conversations. If you have more, a **[View all N conversations]** link shows the rest. There is no limit on the number of conversations you can have.

### 3.4 Administrator Control

> **Institution-specific:** REDCap administrators turn Messenger on or off for the whole server in the Control Center (it is on by default). They can also prevent users from messaging REDCap administrators. If you don't see Messenger, or can't add an administrator to a conversation, check with your REDCap administrators.

---

## 4. Creating and Managing Conversations

### 4.1 Creating a New Conversation

Any REDCap user can create a new conversation. When creating one, you automatically become its conversation administrator. From the Messenger panel, use the option to start a new conversation, give it a title, and add participants.

You can search for and add any active (non-suspended) user on the REDCap server, not only people who share a project with you.

> **Important:** Avoid placing PHI or identifying information in a conversation's **title**. Titles are more broadly visible than message content — in particular, offline email notifications list conversation titles (see section 6.1). Place sensitive information only within the body of messages, where access is restricted to conversation members.

### 4.2 Adding Members and Granting Administrator Rights

As a conversation administrator, you can add other REDCap users to the conversation at any time. You may also make any member an administrator, giving them the same management capabilities as the conversation creator. A conversation must always keep at least one administrator.

New members see the full conversation history, including messages posted before they joined.

### 4.3 User Roles Within a Conversation

There are exactly two roles within any conversation:

| **Role** | **Capabilities** |
|---|---|
| Conversation Administrator | Everything a member can do, plus: add or remove members; make other members administrators; rename the conversation; link it to a project; archive or delete the conversation |
| Conversation Member | View and post messages and attachments; edit or delete own messages; download the conversation as Excel/CSV; pin the conversation; remove self from the conversation |

Editing a message keeps a message history, so earlier versions are not silently lost.

REDCap administrators are always conversation administrators. They can also view deleted messages and edit or delete any message.

### 4.4 Sharing Files and Images

Documents and images can be uploaded and shared directly within any conversation. There is no need to use email or external file-sharing services for project-related files. Attachments are stored securely on the REDCap server alongside the rest of your data. File size is limited by the server's general upload size limit.

### 4.5 Archiving and Deleting Conversations

A conversation administrator can archive or delete a conversation.

- **Archive** — the conversation becomes read-only and moves out of your active list. Archived conversations are found under **Open my archived conversations** and can be restored to active.
- **Delete** — REDCap asks you to type a confirmation word before the conversation is deleted.

Archiving or deleting a conversation stops further email notifications for it.

### 4.6 Linking a Conversation to a Project

A conversation administrator can use **Link Conversation to Project** to tie a conversation to one project. This connects the conversation's membership to project access:

- If a user is removed from that project, they are automatically removed from its linked conversations. The person removing the user in User Rights sees the titles of the linked conversations.
- Users whose project access has expired cannot view the linked conversation's messages or files.

Data Quality query notifications sent **via Messenger** create a project-linked conversation automatically. See [RC-DQ-01 — Data Quality Module](RC-DQ-01_Data-Quality-Module.md).

---

## 5. Messaging Features

### 5.1 Tagging Users with @Mentions

In a group conversation, you can draw a specific user's attention by including `@username` anywhere in your message text — for example: *"Please review this, @jsmith."* If the tagged user is not currently logged in, they get an instant email notification while their Profile option for Important and tagged messages is on (the default).

Tagging only notifies people who are members of the conversation. If you tag someone who isn't a member, REDCap offers **+Add to conversation** so you can add them.

### 5.2 Marking Messages as Important

When composing a message, a **Mark as important** checkbox is available below the text field. Checking it flags the message as important or urgent. Like @mentions, Important messages trigger an instant email to offline members while their Profile option for Important and tagged messages is on (the default).

### 5.3 Message Formatting

Only basic formatting — bold, italics, lists, links and similar — is kept in messages. More complex formatting pasted from other applications is stripped.

---

## 6. Notifications

### 6.1 Email Notifications for Unread Messages

If you receive a message while you are not logged in to REDCap, Messenger will send an email notification to your registered address. REDCap checks for unread messages about every minute. You count as "not logged in" when you have been inactive longer than the server's auto-logout time, or you logged out a few minutes ago.

How often regular (non-Important, untagged) notifications are sent depends on your Profile setting: every 2, 4, 6, 8 or 12 hours, a **Daily digest**, or **None**. The default is every 4 hours. Important messages and @-mentions are emailed instantly (see sections 5.1 and 5.2).

The email lists the titles of conversations with unread messages and how many are unread in each — it does **not** include the message text. You must log in to REDCap to read them. Because titles do appear in email, this is the strongest reason never to put PHI in a conversation title.

### 6.2 Changing Notification Preferences

Email notification settings for Messenger are managed in your user profile. Navigate to the **Profile** page (accessible from the top right of the My Projects page), and look for the Messenger notification options at the bottom of the page. They include:

- The notification frequency (section 6.1).
- Instant email notifications for Important messages and tagged messages (on by default).
- **Enable email notifications for General Notifications (sent by REDCap administrators) and System Notifications (updates about new features)?** (on by default).

See [RC-PROF-01 — My Profile: User Profile Settings](RC-PROF-01_My-Profile-User-Profile-Settings.md).

### 6.3 System Notifications and General Notifications

From time to time, **System Notifications** (news from REDCap about new features) and **General Notifications** (posts from your REDCap administrators, such as scheduled maintenance or other institutional communications) appear in the Messenger panel.

These can generate email alerts. The Profile checkbox **Enable email notifications for General Notifications (sent by REDCap administrators) and System Notifications (updates about new features)?** is on by default, so users who have logged in within roughly the last six months get emails about these notifications unless they untick it.

> **Note:** REDCap's in-app Messenger help text says these notifications do not generate email alerts. The Profile checkbox above is what controls this; untick it if you don't want these emails.

---

## 7. Mobile and Compliance

### 7.1 Mobile Access

REDCap Messenger does not have a dedicated mobile app, but it is fully functional through a mobile browser. Log in to REDCap on your smartphone or tablet as you normally would, and Messenger will behave the same as on a desktop.

### 7.2 Security and Compliance

Messenger is hosted entirely on your institution's REDCap server. Messages are not routed through any third-party service. It is designed so it can be used in HIPAA and 21 CFR Part 11 environments, subject to your institution's policies — in other words, it shares the compliance environment of REDCap itself rather than carrying a certification of its own.

### 7.3 Who Can Use Messenger

Messenger is intended for communication between REDCap users only. It cannot be used to contact survey participants or individuals who do not have a REDCap account at your institution.

---

## 8. Common Questions

**Q: Can I use REDCap Messenger to send messages to study participants?**

**A:** No. Messenger is designed for communication between REDCap users only. Participants who access REDCap only through surveys do not have REDCap user accounts and cannot be reached via Messenger. For participant communication, see the Alerts & Notifications feature ([RC-ALERT-01 — Alerts & Notifications: Setup](RC-ALERT-01_Alerts-and-Notifications-Setup.md)) or Texting/SMS ([RC-TXT-01 — Texting in REDCap: Setup and Usage](RC-TXT-01_Texting-in-REDCap-Setup-and-Usage.md)).

**Q: Are my messages private? Can administrators read them?**

**A:** Messages are visible to all members of the conversation, including any conversation administrators. REDCap administrators are always conversation administrators, can view deleted messages, and can edit or delete any message. As with all REDCap data, messages are hosted locally at your institution.

**Q: Can I message someone who isn't in any of my projects?**

**A:** Yes. You can search for and add any active (non-suspended) user on your REDCap server. Your administrators may, however, prevent users from messaging REDCap administrators.

**Q: If I add someone to an existing conversation, can they see earlier messages?**

**A:** Yes. New members see the full conversation history.

**Q: I received an email saying I have unread messages, but the email doesn't show what they say. Is that correct?**

**A:** Yes, this is intentional. Email notifications list conversation titles and unread counts but omit message text. You must log in to REDCap to read the messages.

**Q: How do I change how often I get email notifications from Messenger?**

**A:** Go to your Profile page (top right corner of My Projects) and scroll to the bottom of the page. Choose every 2, 4, 6, 8 or 12 hours, **Daily digest**, or **None** (default: every 4 hours). Instant emails for Important and tagged messages are a separate option.

**Q: Why am I getting emails about REDCap news and administrator announcements?**

**A:** System Notifications and General Notifications are emailed by default. To stop them, untick **Enable email notifications for General Notifications (sent by REDCap administrators) and System Notifications (updates about new features)?** on your Profile page.

**Q: Can I have multiple group conversations, and is there a limit?**

**A:** You can create as many conversations as you need; there is no limit on the number of conversations. The panel shows your 20 most recent, with a **[View all N conversations]** link for the rest.

**Q: What is the difference between a conversation administrator and a regular member?**

**A:** An administrator can add or remove participants, make other members administrators, rename the conversation, link it to a project, and archive or delete it. A member can read and post messages, upload files, edit or delete their own messages, download the conversation as Excel/CSV, pin it, and leave it. The creator is the first administrator, any administrator can appoint more, and a conversation must always keep at least one.

**Q: Can I get an archived conversation back?**

**A:** Yes. Archived conversations are read-only and are found under **Open my archived conversations**; they can be restored to active.

**Q: Does the Messenger panel need to stay open to receive messages?**

**A:** No. REDCap will notify you of new messages via the Messenger notification indicator even when the panel is closed, and will send an email notification if you are not logged in at all.

---

## 9. Common Mistakes & Gotchas

**Putting PHI in conversation titles.** Conversation titles are displayed more prominently than message content, and they appear in offline email notifications. PHI and identifying information should go in the body of messages only — not in titles.

**Using Messenger to contact survey participants.** Messenger only works between REDCap users. If a researcher expects to reach a participant through Messenger, that will not work — participants do not have REDCap accounts. Use Alerts & Notifications or the texting module for participant outreach.

**Expecting email notifications to contain message content.** Offline email alerts list conversation titles and unread counts but intentionally omit the message text. Users who don't realize this sometimes assume the notification email is an error. Clarify to team members that logging in is required to read the actual message.

**Tagging someone who isn't in the conversation.** An @-mention only notifies conversation members. Use **+Add to conversation** when REDCap offers it, or the person will never see the tag.

**Assuming Messenger is project-scoped.** Messenger conversations are associated with your REDCap user account across the entire system, not a specific project. A conversation started from inside one project is accessible from any other project or from the My Projects page. The exception is a conversation linked with **Link Conversation to Project**: removing a user from that project removes them from its linked conversations, and users whose project access has expired cannot view its messages or files.

---

## 10. Related Articles

- [RC-PROF-01 — My Profile: User Profile Settings](RC-PROF-01_My-Profile-User-Profile-Settings.md) (where Messenger email notification preferences are configured)
- [RC-ALERT-01 — Alerts & Notifications: Setup](RC-ALERT-01_Alerts-and-Notifications-Setup.md) (for automated notifications to project team members or participants)
- [RC-TXT-01 — Texting in REDCap: Setup and Usage](RC-TXT-01_Texting-in-REDCap-Setup-and-Usage.md) (for SMS-based participant communication)
- [RC-USER-01 — User Rights: Overview & Three-Tier Access](RC-USER-01_User-Rights-Overview-and-Three-Tier-Access.md) (for background on REDCap user accounts)
- [RC-DQ-01 — Data Quality Module](RC-DQ-01_Data-Quality-Module.md) (Data Quality query notifications sent via Messenger)
