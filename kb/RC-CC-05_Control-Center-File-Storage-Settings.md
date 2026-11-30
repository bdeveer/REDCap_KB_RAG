

**Control Center: File Storage & Upload Settings**

| **Article ID** | [RC-CC-05 — Control Center: File Storage & Upload Settings](RC-CC-05_Control-Center-File-Storage-Settings.md) |
|---|---|
| **Domain** | Control Center (Admin) |
| **Applies To** | REDCap administrators |
| **Requires** | Any supported version |
| **Verified Against** | REDCap v17.6.5 (Standard) / v17.3.31 and v16.0.61 (LTS) — file storage and upload behaviour checked against source code; File Upload Settings fields and the install values quoted checked live on v17.5.6 (read-only) |
| **Prerequisite** | REDCap administrator access |
| **Version** | 1.4 |
| **Last Updated** | 2026-11 |
| **Author** | [See KB-SOURCE-ATTESTATION.md](KB-SOURCE-ATTESTATION.md) |
| **Related Topics** | [RC-CC-01 — Control Center: Notifications & Reporting (Dashboard)](RC-CC-01_Control-Center-Notifications-and-Reporting.md); [RC-CC-06 — Control Center: Modules & Services Configuration](RC-CC-06_Control-Center-Modules-and-Services.md); [RC-DE-12 — Data Resolution Workflow](RC-DE-12_Data-Resolution-Workflow.md); [RC-INST-01 — Institution-Specific Settings & Policies — Production](RC-INST-01_Institution-Specific-Settings-and-Policies.md)|
| **Synonyms** | control center file storage settings; configure where redcap stores uploaded files; set up s3 or azure file storage backend; file upload size limits in redcap; block certain file types from upload; file repository and send-it upload limits; change the file storage location for the instance; file upload blocklist security settings |

---

## 1. Overview

The **File Upload Settings** page controls the infrastructure for how and where all uploaded files are stored across the REDCap instance, as well as what types of files can be uploaded and what size limits apply in different contexts. This includes configuring storage backends (local, S3, Azure, etc.), file blocklists for security, and upload limits for the File Repository, file upload fields, Send-It, and other file upload locations. Settings here apply uniformly to all projects on the instance. Administrators without the **Modify system configuration pages** privilege can open the page but see it read-only.

---

The **File Upload Settings** page (under **System Configuration**) controls where REDCap stores uploaded files and what file upload behaviors are allowed across the system. Configuration here applies to all projects on the instance.

---

## File Storage Methods

REDCap supports several file storage backends. Only one method should be active at a time. All uploaded files are stored on your web server or an external server — REDCap itself does not retain them in the database.

**Local (on REDCap web server)**
Files are stored in a directory on the REDCap web server (or a mapped network share such as NFS/NAS). The default storage path is the `edocs` folder. For security, the storage directory should not be web-accessible. An alternative local path can be specified.

**External server using WebDAV (SSL supported)**
Files are stored on a separate server via WebDAV protocol. Configuration is done in `/webtools2/webdav/` on the REDCap server.

**Amazon S3**
Files are stored in an AWS S3 bucket. Required configuration: AWS Access Key, AWS Secret Key, bucket name, and AWS Region/Location Constraint (e.g., `ap-northeast-2`). Leaving the region blank defaults to `us-east-1`. An optional custom S3 endpoint can be provided for non-standard deployments.

**Google Cloud Storage (for Google App Engine hosting only)**
For REDCap instances hosted on Google Cloud Platform. Requires two GCS buckets: one for permanent file storage and one for temporary file storage (they must be different buckets). The subfolder-by-project-ID option (see below) also applies to this storage type.

**Google Cloud Storage using API Service Account**
For non-App Engine GCP hosting. Requires a GCP Project ID, bucket name, and service account secret key. Includes an independent setting for organizing files into subfolders by project ID; this setting starts as *Enabled* on a new 17.5.6 installation, the same as the Local Storage version.

**Microsoft Azure Blob Storage**
Files are stored in a Microsoft Azure Blob Storage container. Required configuration: storage account name, storage account key, and container name.

Setup steps:
1. Log in to the Azure portal (`https://portal.azure.com/`)
2. Go to *Storage Accounts* and create or identify your storage account
3. Under the storage account, navigate to *Access keys* and copy a Key value
4. Under the storage account, navigate to *Blobs* and create a container

The Azure environment can be set to either *Azure Commercial/Global* (default, endpoint: `blob.core.windows.net`) or *Azure U.S. Government* (endpoint: `blob.core.usgovcloudapi.net`). The U.S. Government option is only for Microsoft-authorized government and CSP partners serving US federal, state, and local government entities.

> **Recommendation:** For cloud-hosted REDCap instances, using the same cloud provider's native storage service simplifies access control, reduces egress costs, and aligns with institutional cloud governance policies.

---

## Storage Configuration Settings

### Local Server File Storage

**Set Local File Storage Location**
An alternative directory path can be specified for local file storage. If left blank, REDCap uses the default `edocs` folder. For security, this path should not be accessible over the web (i.e., not under the web root).

**Organize Stored Files into Subfolders by Project ID**
When enabled, each new project's files are stored in a dedicated subfolder named by its REDCap project ID. This applies only to projects created after the setting is enabled — existing projects are not moved. If REDCap cannot create the subfolder due to permissions, it falls back to storing files in the main storage directory.

Options: *Disabled* / *Enabled*. A new 17.5.6 installation starts on *Enabled*; an upgraded instance keeps its stored value.

> This setting also applies to Google Cloud Storage for App Engine hosting.

**Organize Stored Files into Project ID Groups of 100** *(present in 17.6)*
A further layer on top of the project-ID subfolders, for Local storage and Google Cloud Storage for App Engine: project folders are grouped into parent folders of 100 project IDs each, which keeps the top-level storage directory from growing to thousands of entries. A new installation starts on *Enabled*; an upgraded instance starts on *Disabled*.

> **Version caveat (17.6+ only):** On 17.3 and 16.0 LTS this setting is not on the page and project subfolders all sit directly in the storage directory. On 17.6, existing projects' files still stay where they are by default; REDCap also ships a background job, off by default, that can move the files of projects inactive for 60+ months into the new layout. If your backups, retention scripts or storage monitoring assume a fixed folder layout, review them before enabling the grouping or that job.

---

> **Note (15.2.1):** The **Microsoft Azure Blob Storage** option supports the **Azure Government Cloud** (US only), for institutions required to keep data within that boundary.

## Restricted File Types for Uploaded Files

> **This setting moved in 16.0.1.** "Restricted file types for uploaded files" was previously on the **Security & Authentication** page and now lives here, on File Upload Settings. If older documentation sends you to Security & Authentication, that is why.

> **Enforcement strengthened in 15.8.0.** Earlier versions applied the restriction only to some upload paths. From 15.8.0 it is enforced consistently. If you set this before 15.8.0 and assumed it covered everything, it may not have.

> **Note (16.1.8; also in 17.3 LTS):** Where this setting is left **unset**, the Configuration Check page now warns that some file types should be blocked to protect the server. See [RC-CC-02 — Control Center: General System Configuration](RC-CC-02_Control-Center-General-Configuration.md). On 16.0 LTS there is no such warning: check this field yourself after installing or upgrading.

A system-level blocklist of file extensions prevents users from uploading potentially dangerous file types into REDCap. This applies to all upload locations across the system (File Repository, file upload fields, Send-It, etc.).

Extensions are specified as a comma-, semicolon-, or line-break-delimited list. Case-insensitive — no need to list both `.EXE` and `.exe`.

Two further checks apply on every version, whatever the list contains:

- **Files with no extension are always rejected.**
- **The file's content type is checked as well as its name**, so renaming a blocked file (e.g. `setup.exe` to `setup.txt`) does not get it through.

The default REDCap blocklist includes:

```
ade, adp, apk, appx, appxbundle, bat, cab, chm, cmd, com, cpl, diagcab, diagcfg, diagpack,
dll, dmg, ex, exe, hta, img, ins, iso, isp, jar, jnlp, js, jse, lib, lnk, mde, msc, msi,
msix, msixbundle, msp, mst, nsh, php, pif, ps1, scr, sct, shb, sys, vb, vbe, vbs, vhd,
vxd, wsc, wsf, wsh, xll
```

This list covers executables, scripts, system files, and installer formats that could be used to execute malicious code.

### Always-blocked extensions *(17.5.4 Standard / 17.3.18 LTS / 16.0.55 LTS)*

Independently of the configurable list, REDCap refuses uploads with these extensions anywhere in the system:

```
php, phtml, php3, php4, php5, phar, cgi, shtml, shtm, pht
```

These are server-executable formats. They are blocked in code, not by the setting above, so removing them from the blocklist has no effect. This closed a remote code execution route open to anyone who gained certain elevated admin-level privileges.

> **Version caveat (below 17.5.4 Standard / 17.3.18 LTS / 16.0.55 LTS):** Only the configurable blocklist applies. The default list includes `php` but **not** `phtml`, `phar`, `cgi`, `shtml` or the other variants, so an instance that relied on the default list accepted them. If you cannot upgrade yet, add the full set above to **Restricted file types for uploaded files** now.

---

## Configuration Options for Various Types of Stored Files

Upload limits and enable/disable controls are set independently for each file upload context in REDCap.

> **Server default:** The web server's maximum file upload size is determined by two values in `PHP.INI`: `upload_max_filesize` and `post_max_size`. The lower of the two applies. To change the server default, modify these values and restart the web server. The value depends on the server: one 17.5.6 test instance reported 64 MB. On a new 17.5.6 installation REDCap's own per-context limits below are **blank**, which means the server default applies. Per-context limits in REDCap can only be set *lower* than the server default; a value above it is silently ignored (no error is shown) and the server default applies.

### File Repository

**Enable File Uploading for the File Repository Module**
Globally enables or disables user-initiated file uploads to the File Repository. Even when disabled, REDCap still stores automatically generated files in the File Repository (e.g., data export files, eConsent PDFs).

Options: *Disabled* / *Enabled*

**File Repository Upload Max File Size**
Maximum size (in MB) for a single file uploaded by a user to the File Repository. If left blank, the server default applies.

**File Repository: File Storage Limit Per Project (in MB)**
The on-page label reads "for all projects", but the limit is applied to each project separately. Sets a cap on total storage per project within the File Repository, counting only user-uploaded files (not system-generated files like exports or eConsent PDFs). Deleted Repository files and files attached through the rich text editor do not count toward it. Set to blank or `0` to disable the limit. This value can be overridden per project via the 'Edit Project Settings' page, but only with another positive number: leaving the project value blank or `0` makes the project fall back to the system cap, not to "no limit". To give one project more room, enter a larger number there.

**File Repository: Allow Users to Share Files via Public Links**
When enabled, project users can generate a unique public URL for any file in the File Repository. Anyone with the link can download the file without authenticating to REDCap.

Options: *Disabled* / *Enabled*

> Disable this setting if your institution's data security policy requires authenticated access to all files stored in REDCap.

### 'File Upload' Fields

**Enable 'File Upload' Field Types**
Globally enables or disables the File Upload field type on data entry forms and surveys. When disabled, the field type is hidden in the Online Designer and any existing File Upload fields become non-functional (though their configuration is retained).

Options: *Disabled* / *Enabled*

**Upload Max File Size for 'File' Field Types on Forms/Surveys**
Maximum size (in MB) for a file uploaded via a File Upload field on a data entry form or survey. If left blank, the server default applies.

### Send-It

**Enable Send-It**
Send-It allows users to securely transfer files to other recipients via a temporary expiring link. It can be enabled for all REDCap locations, or restricted to specific areas. Files uploaded on the Send-It page are deleted from the server after their link expires; files sent from a project's File Repository or a file upload field stay in the project, and only the link expires.

Options:
- *Disabled*
- *Enabled for all locations* — Available from the REDCap home page, File Repository, and form-level File Upload fields
- *Enabled only for REDCap home page*
- *Enabled only for project file repository and forms*

**Send-It Upload Max File Size**
Maximum size (in MB) for a file sent via Send-It. If left blank, the server default applies.

### File Attachments (General)

**Upload Max File Size for General File Attachments**
Applies to miscellaneous file attachment contexts not covered above, including attachments to Descriptive fields and files uploaded in the Data Resolution Workflow.

### Data Resolution Workflow

**Allow File Attachments for Data Queries**
When enabled, users can attach files to open data queries in the Data Resolution Workflow (e.g., uploading source documentation to support a query response). When disabled, this option does not appear within the DRW.

Options: *Disabled* / *Enabled*

> See [RC-DE-12 — Data Resolution Workflow](RC-DE-12_Data-Resolution-Workflow.md) for more on the Data Resolution Workflow.

---

## 2. Common Questions

**Q: Which file storage backend should I use?**
Local storage is simplest for single-server deployments but requires adequate disk space and security hardening. Cloud storage (S3, Azure, GCP) is recommended for cloud-hosted or load-balanced instances because it centralizes file access and eliminates per-server disk requirements. Choose a backend that matches your hosting provider (S3 for AWS-hosted REDCap, Azure Blob Storage for Azure-hosted, etc.) to simplify access control and reduce data transfer costs.

**Q: How do I know if my file storage is running out of space?**
Monitor available disk space (for local storage) or cloud storage quota regularly. The Configuration Check page does not specifically test storage capacity, so you must monitor this separately. Implement alerts if available space drops below 10-20% to avoid a full-disk situation that would prevent new file uploads and break data exports.

**Q: What file types should I block in the restricted file types list?**
The default list covers executables, scripts, installer formats, and system files that could execute malicious code. Add institution-specific dangerous types if needed (e.g., `.ps1` for PowerShell scripts if you want to block automated attacks). Avoid over-blocking legitimate file types — if researchers legitimately need to upload `.jar` files or scripts, consider requiring approval instead of blocking them outright.

**Q: What happens if a user tries to upload a blocked file type?**
The upload is rejected with a message indicating that the file type is not allowed. Users must use a different format or request that the administrator unblock the type. No blocked files are stored; the upload fails immediately.

**Q: Should I set the same file size limits across all contexts or vary them?**
Vary them based on context. The File Repository typically allows larger files (e.g., 500 MB) because it is designed for document storage. File Upload fields might have tighter limits (e.g., 100 MB) to avoid survey upload delays. Send-It might be more restrictive (e.g., 50 MB) because files expire and should be temporary. Align limits with your users' typical file sizes and institutional policies.

---

## 3. Common Mistakes & Gotchas

**Accidentally using the web-accessible directory for local file storage.** If local file storage is configured to a directory under the web root (e.g., `/public/uploads`), uploaded files become web-accessible, creating a major security risk. Always store uploaded files outside the web root (e.g., `/var/edocs` or `/data/redcap-storage`). Test that files are not accessible via HTTP after configuration.

**Not archiving old file storage backends when switching to a new one.** If switching from local storage to S3, existing files in local storage are not automatically migrated. Plan a data migration strategy: either maintain the old backend in read-only mode for accessing historical files, or migrate all files to the new backend before removing the old one. Losing access to historical files breaks audit trails and data integrity.

**Setting overly restrictive file size limits that block legitimate research documents.** If researchers are uploading source documents or study materials (e.g., survey PDFs, consent forms), setting the File Repository limit to less than 100 MB may be too restrictive. Estimate your typical file sizes and set limits accordingly, or use the per-project override to accommodate outlier projects.

---

## 4. Related Articles

- [RC-CC-02 — Control Center: General System Configuration](RC-CC-02_Control-Center-General-Configuration.md) (system configuration and performance settings)
- [RC-CC-06 — Control Center: Modules & Services Configuration](RC-CC-06_Control-Center-Modules-and-Services.md) (other optional modules and services)
- [RC-FILE-01 — File Repository](RC-FILE-01_File-Repository.md) (file storage user guide and workflows)
- RC-FILE-02 — File Upload Fields (file upload field configuration and constraints)
- [RC-INST-01 — Institution-Specific Settings & Policies — Production](RC-INST-01_Institution-Specific-Settings-and-Policies.md) (file storage policy considerations)
