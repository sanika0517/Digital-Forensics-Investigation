
# Investigation Findings

**Case ID:** DF-2026-001  
**Case Type:** Suspected Unauthorized Data Copying  
**Investigation Period:** 14–15 October 2026  
**Investigation Environment:** Academic Forensics Laboratory

## 1. Forensic Image Acquisition

A forensic image of a laboratory USB device was successfully created using FTK Imager.

| Parameter | Observation |
|-----------|-------------|
| Source | PHYSICALDRIVE1 |
| Image format | E01 |
| Image name | Lab_USB_Image |
| Image segments | E01–E11 |
| Acquisition duration | 44 minutes and 44 seconds |
| Acquisition status | Image created successfully |

The acquisition screenshot confirms that FTK Imager reported successful image creation.

## 2. Hash Calculation and Evidence Integrity

SHA-256 hash values were calculated using Windows PowerShell.

The hashing process covered:

- Forensic image fragments
- Exported Windows Event Logs
- Investigation notes

The recorded hash values provide reference fingerprints for the corresponding evidence files.

However, complete source-to-image hash equivalence cannot be confirmed from the available records.

## 3. Autopsy Artifact Findings

The forensic image was examined using Autopsy 4.23.1.

The following artifact categories were observed during the investigation:

| Artifact Category | Recorded Observation |
|-------------------|----------------------|
| Deleted Files | 46 entries in an earlier analysis view |
| Web Downloads | 1 result |
| EXIF Metadata | 1 result |
| User Content Suspected | 1 result |

### Deleted Files

Autopsy displayed 46 entries under the All category and zero under the File System category during an earlier stage of analysis.

The displayed count changed during subsequent processing. A final deleted-file count cannot be independently established.

The available screenshots do not identify whether the missing confidential project file was among these entries.

### Web Download Artifact

One web download artifact associated with a Windows 11-related filename was identified.

This artifact provides a potential investigative lead but does not establish unauthorized downloading, file execution, or data transfer.

### EXIF Metadata

One EXIF metadata result was displayed in Autopsy.

EXIF metadata may contain information associated with digital images, such as creation details, device information, and timestamps.

The specific metadata values were not captured in the available screenshots.

### User Content Suspected

Autopsy displayed one result under the User Content Suspected category.

This automated classification represents a potential investigative lead and does not independently establish malicious activity.

## 4. Windows Event Log Findings

The following Windows Event Logs were exported during the investigation:

- Application_Log.evtx
- System_Log.evtx
- Security_Filtered_4624_4625_4634.evtx

The Security Event Log filter focused on:

| Event ID | Description |
|----------|-------------|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logoff |

These event types are useful for examining authentication-related activity.

The available records do not establish specific suspicious logon events, responsible user accounts, or unauthorized access.

## 5. USB Registry Findings

The academic investigation report documents examination of the following Windows Registry location:

`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Enum\USBSTOR`

The documented USB device entries included:

- SanDisk Cruzer Blade
- SanDisk Cruzer Force

These registry entries indicate that Windows maintained records associated with the identified USB storage devices.

However, USB registry records alone cannot establish:

- Which files were transferred
- Who performed a file transfer
- When a specific file transfer occurred
- Whether confidential information was copied

## 6. Autopsy Report Generation

HTML forensic reports were generated using Autopsy.

The earlier report displayed a warning indicating that ingest services had not completed.

A subsequent report was generated containing additional artifact categories and no visible incomplete-ingest warning.

Complete ingest status cannot be independently confirmed from the retained records.

## 7. Findings Summary

| Investigation Area | Status |
|--------------------|--------|
| Forensic image creation | Successful |
| SHA-256 hash calculation | Documented |
| Complete source-to-image hash verification | Not established |
| Autopsy data source examination | Documented |
| Artifact identification | Documented |
| Windows Event Log collection | Documented |
| USB registry examination | Documented in academic report |
| Unauthorized file transfer | Not established |
| Identification of responsible individual | Not established |
| Recovery of missing confidential file | Not established |

## 8. Investigation Limitations

- The underlying forensic image files and exported evidence are currently unavailable due to storage device corruption.
- Detailed artifact contents and timestamps cannot be independently re-examined.
- Complete source-to-image hash verification records are unavailable.
- Individual security event records are not sufficiently documented.
- The available records do not establish a direct connection between the identified artifacts and the suspected data theft.

## 9. Conclusion

The investigation demonstrated practical application of digital forensic acquisition, evidence hashing, artifact examination, Windows Event Log collection, USB registry analysis, and forensic reporting.

Several potential investigative leads were identified through Autopsy and Windows artifact examination.

However, the available supporting records are insufficient to conclude that unauthorized data theft occurred or that a particular individual was responsible.

## Evidence Transparency

This document is based on the retained academic investigation report and available original lab screenshots.

Observations have been distinguished from interpretations and conclusions. No fabricated evidence, hash values, or unsupported forensic findings have been included.

This investigation was conducted for educational and cybersecurity portfolio purposes using a fictional case scenario.
