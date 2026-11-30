

**Send-It: Secure File Transfer**

| **Article ID** | [RC-SENDIT-01 — Send-It: Secure File Transfer](RC-SENDIT-01_Send-It-Secure-File-Transfer.md) |
|---|---|
| **Domain** | Send-It |
| **Applies To** | All REDCap users (Send-It is on by default; administrators can turn it off or limit where it is offered) |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — Send-It behaviour checked against source code; pages not re-captured |
| **Prerequisite** | None |
| **Version** | 1.1 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-MSG-01 — REDCap Messenger](RC-MSG-01_REDCap-Messenger.md); [RC-CC-05 — Control Center: File Storage & Upload Settings](RC-CC-05_Control-Center-File-Storage-Settings.md); [RC-FILE-01 — File Repository](RC-FILE-01_File-Repository.md) |
| **Synonyms** | how do i send a large file securely in redcap; share a file too big to email; send sensitive files with a password protected link; transfer files to people without a redcap account; secure file sharing tool in redcap; send-it download link expiration; email a secure download link; how to use send-it; send a file repository file with send-it |

---

## 1. Overview

Send-It is a secure file transfer application built into REDCap that allows users to upload a file and distribute download access to multiple recipients via email. It is designed for two scenarios: sharing files that are too large to attach to a conventional email, and sharing files that contain sensitive data and therefore should not pass through external email systems. Send-It is turned on by default; a system administrator can turn it off or limit where it is offered (see Section 9).

---

## 2. Key Concepts & Definitions

**Send-It**

A REDCap feature that allows a logged-in user to send unique, password-protected download links for a file to one or more recipients. A file uploaded from the Send-It page is stored securely on the REDCap server and automatically deleted after the expiration period. Send-It can also send a file that already lives in a project (see Section 4.4); in that case only the link expires and the project file stays where it is.

**Recipient**

Any individual whose email address is entered in the Send-It form. Recipients do not need to have a REDCap account. Each recipient receives their own pair of emails and a unique download URL.

**Two-Email Security Model**

Send-It delivers access credentials in two separate emails for added security: the first email contains the unique download link, and the second email (sent separately) contains the password required to access that link. This separation means that access to a single intercepted email is not sufficient to download the file.

**Expiration**

The number of days the download links stay valid after the file is sent. Until then, recipients can download the file as many times as they need. After the expiration date the links stop working, and a file uploaded from the Send-It page is removed from the server. The sender sets this at upload time.

**Download Confirmation**

An optional setting that sends the sender one email per recipient, the first time that recipient downloads the file. Repeat downloads by the same recipient do not send further emails.

---

## 3. Accessing Send-It

Send-It appears as a **Send-It** tab among the tabs at the top of the REDCap home page (alongside **My Projects** and the other home-page tabs). The tab is not shown inside project pages; within a project, Send-It is offered as an option on individual files instead (see Section 4.4).

If you do not see the Send-It tab, your administrators have either turned Send-It off or limited it to project files only. Contact your REDCap administrator if you need it.

---

## 4. Using Send-It

### 4.1 Opening the Send-It Form

Click the **Send-It** tab on the REDCap home page. This opens the Send-It upload form.

### 4.2 Form Fields

| **Field** | **Required** | **Notes** |
|---|---|---|
| From | Yes (auto-populated) | Your registered REDCap email address. If you have multiple emails associated with your account, you can select which one to send from. |
| To (Recipients) | Yes | One or more recipient email addresses. Separate multiple addresses with commas, semicolons, or line breaks. Recipients do not need REDCap accounts. |
| Email Subject | No | A custom subject line for the notification emails sent to recipients. If left blank, REDCap uses a default subject. |
| Email Message | No | Optional additional text included in the notification email. Useful for providing context about the file. |
| Expiration | Yes | Number of days before the file is deleted and download links expire. Options range from 1 to 14 days; the default is 3 days. |
| File | Yes | The file to upload. The maximum file size is set by your institution; the limit is shown on the Send-It page. Certain file types are blocked (see Section 5). |
| Receive Confirmation | No | Check this box to receive one email per recipient, the first time that recipient downloads the file. |

### 4.3 Submitting the Form

After completing the form, click **Send It!**. REDCap will upload the file and then dispatch two emails to each recipient:

1. **Email 1** — Contains a unique download URL specific to that recipient.
2. **Email 2** — Contains the password needed to access the download URL.

Both emails must be received for a recipient to successfully download the file. The two-email model is intentional: it provides an additional layer of security over sending a link and password in a single message.

> **Note:** If a large file is being uploaded, the page may take some time to process after clicking Send It. Do not navigate away or close the browser until the upload confirmation appears.

### 4.4 Sending Project Files with Send-It

Inside a project, Send-It can send a file that is already stored in the project, without downloading and re-uploading it:

- **File Repository** — files in the File Repository offer a Send-It option.
- **File upload fields** — a file uploaded to a record's file upload field can be sent from the data entry form.
- **Export files** — data export files saved in the project can be sent the same way.

You need the matching rights to the file: File Repository access for repository files (including any folder limits), or access to the instrument and record for a file upload field. The form and the two-email model are the same as for home-page uploads.

The project file is not copied or deleted. When the Send-It link expires, only the download link stops working; the file stays in the project.

---

## 5. File Type Restrictions

Certain file types are blocked from upload due to security policy. Blocked extensions include executable and script formats such as `.exe`, `.bat`, `.cmd`, `.js`, `.php`, `.ps1`, `.vbs`, `.dll`, `.msi`, and others. Attempting to upload a blocked file type will display an error message and the upload will not proceed.

The full list of blocked extensions is configured at the system level by the REDCap administrator and may vary by institution.

---

## 6. File Expiration and Deletion

Files uploaded from the Send-It page are stored on the REDCap server temporarily. The sender selects an expiration period of 1–14 days at upload time. Until then, each recipient can download the file as often as needed. After that period:

- Existing download links for that file stop working.
- Recipients who have not yet downloaded the file will no longer be able to do so.
- A file uploaded from the Send-It page is permanently deleted from the server.

Files sent from inside a project (Section 4.4) are not deleted: only the link expires, and the file remains in the project.

There is no way to extend the expiration after a file has been uploaded. If a file needs to remain accessible longer, it must be re-uploaded with a new expiration window.

---

## 7. Common Questions

**Q: Do recipients need a REDCap account to download a file sent via Send-It?**

**A:** No. Recipients only need access to the two emails Send-It sends them. The download page is publicly accessible to anyone with the correct link and password.

**Q: Can I send the same file to multiple people at once?**

**A:** Yes. Enter multiple email addresses in the To field, separated by commas, semicolons, or line breaks. Each recipient receives their own unique download URL and password pair.

**Q: What happens if a recipient loses one of the two emails?**

**A:** The download link and the password are each delivered in separate emails. If a recipient cannot locate both emails, they will not be able to complete the download. In this case, you would need to re-upload the file and send new links. There is no way to resend individual emails from within Send-It.

**Q: Can I cancel or delete an upload before it expires?**

**A:** There is no user-facing option to manually delete an uploaded file before its expiration date. If a file was sent in error, contact your REDCap administrator.

**Q: How large can the file be?**

**A:** The maximum file size is set by your institution; the limit is shown on the Send-It page. Files larger than this cannot be uploaded via Send-It.

**Q: Can a recipient download the file more than once?**

**A:** Yes. Recipients can download the file as many times as they need until the link expires.

**Q: Can I send a file that is already in my project?**

**A:** Yes, if Send-It is offered inside projects on your instance. Files in the File Repository, files in file upload fields, and export files can be sent with Send-It if you have the matching rights. The project file is not deleted when the link expires.

**Q: Will I know when recipients download the file?**

**A:** Only if you check the **Receive Confirmation** checkbox before submitting the form. If checked, you will receive one email per recipient, the first time that recipient downloads the file. Later downloads by the same recipient do not send another email.

**Q: Send-It doesn't appear on my home page. How do I get access?**

**A:** Send-It is on by default, but administrators can turn it off or limit it to project files only. Also check that you are looking at the home-page tabs: the Send-It tab is not shown inside project pages. If you still do not see it, contact your local REDCap support team.

---

## 8. Common Mistakes & Gotchas

**Navigating away during upload.** Large file uploads can take time to complete. If you click away or close the browser tab before the confirmation appears, the upload may fail silently. Wait for REDCap to confirm the submission before leaving the page.

**Expecting a single email to recipients.** Send-It sends two separate emails per recipient by design. Users sometimes assume the second email is a duplicate or spam and delete it — without it, the download link cannot be used. When advising recipients, let them know to expect two emails.

**Setting too short an expiration window.** The default is 3 days. If you are sending to recipients who may not check email promptly, consider selecting a longer expiration window (up to 14 days) when uploading.

**Attempting to send executable or script files.** Common file types like `.exe`, `.bat`, `.js`, and `.php` are blocked. If your workflow requires sharing files of this type, you will need to compress them into a `.zip` archive first and confirm that the archive format itself is permitted.

**Assuming home-page Send-It uploads belong to a project.** A file uploaded from the Send-It tab on the home page does not require a project and is not stored in any project's File Repository. Files sent from inside a project (Section 4.4) are different: the file stays in the project, and the send is recorded in that project's Logging.

---

## 9. Administrator Notes

Send-It is configured in the Control Center under **File Upload Settings** (**Enable Send-It** and the Send-It upload maximum file size). It is on by default. Administrators can choose where it is offered:

| **Option** | **Where Send-It is offered** |
|---|---|
| Disabled | Nowhere |
| Everywhere (default) | The home-page Send-It tab and project files |
| Home page only | The home-page Send-It tab only |
| Inside projects only | Project files only (File Repository, file upload fields, export files) |

There is no per-user or per-project toggle.

The Send-It maximum file size can be set lower than the server's upload limit; if left blank, the server limit applies. Blocked file types are configured on the same page. See [RC-CC-05 — Control Center: File Storage & Upload Settings](RC-CC-05_Control-Center-File-Storage-Settings.md).

> **Institution-specific:** Whether Send-It is offered on the home page, inside projects or both, and the maximum file size, vary by installation. Check with your REDCap administrators.

---

## 10. Related Articles

- [RC-MSG-01 — REDCap Messenger](RC-MSG-01_REDCap-Messenger.md) (for secure messaging between REDCap users within the platform)
- [RC-CC-05 — Control Center: File Storage & Upload Settings](RC-CC-05_Control-Center-File-Storage-Settings.md) (File Upload Settings: where Send-It is enabled and its maximum file size is set)
- [RC-FILE-01 — File Repository](RC-FILE-01_File-Repository.md) (project files that can be sent with Send-It)
