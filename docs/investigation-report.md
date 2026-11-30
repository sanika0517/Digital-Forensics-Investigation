
# Digital Forensics Investigation Report

## 1. Case Information

| Field | Details |
|-------|---------|
| Case ID | DF-2026-001 |
| Organization | ABC Solutions Pvt. Ltd. (Fictional) |
| Case Title | Suspected Unauthorized Data Copying |
| Investigation Type | Academic Digital Forensics Investigation |
| Investigation Period | 14–15 October 2026 |
| Operating Environment | Windows 11 |
| Primary Tools | FTK Imager and Autopsy |
| Case Conclusion | Inconclusive |

## 2. Executive Summary

This investigation was conducted as part of an academic cybersecurity and digital forensics practical assignment.

The fictional case involved a missing confidential project file and suspected unauthorized data copying through a USB storage device.

The investigation involved forensic image acquisition, cryptographic hash calculation, Windows Event Log collection, USB artifact examination, and digital evidence analysis using Autopsy.

The available supporting records document successful forensic image creation, SHA-256 hash calculations, preliminary artifact identification, and forensic report generation.

However, the available evidence is insufficient to establish that unauthorized data copying occurred or identify a responsible individual.

## 3. Case Background

ABC Solutions Pvt. Ltd. is a fictional organization used for this academic investigation.

The case scenario involved a confidential project file reported missing from a Windows computer, with suspected USB device involvement.

The purpose of the exercise was to understand how digital forensic tools and investigation procedures can be applied to examine potential security incidents.

The case scenario does not represent a real corporate security incident.

## 4. Investigation Objectives

- Acquire a forensic image of a laboratory USB device.
- Understand digital evidence preservation procedures.
- Calculate cryptographic hash values for collected evidence.
- Examine the acquired forensic image using Autopsy.
- Collect and examine Windows Event Logs.
- Identify USB-related Windows Registry artifacts.
- Document relevant forensic observations.
- Distinguish verified observations from assumptions.
- Prepare a structured digital forensic investigation report.

## 5. Investigation Scope

The investigation focused on the following areas:

- USB storage device acquisition
- Forensic image examination
- SHA-256 hash calculation
- Windows Event Log collection
- USB device registry records
- Deleted-file entries
- Web download artifacts
- Metadata identification
- Forensic report generation

The investigation was limited to the academic laboratory environment and the available supporting records.

## 6. Tools and Technologies

| Tool | Purpose |
|------|---------|
| FTK Imager 8.3.0.27 | Forensic image acquisition |
| Autopsy 4.23.1 | Digital evidence examination |
| Windows PowerShell | SHA-256 hash calculation |
| Windows Event Viewer | Event Log collection and filtering |
| Windows Registry Editor | USB artifact examination |
| Windows 11 | Investigation environment |

Detailed tool descriptions are available in [Tools and Technologies Used](tools-used.md).

## 7. Investigation Methodology

The investigation followed the documented workflow below:

1. Identify the laboratory evidence source.
2. Acquire a forensic image using FTK Imager.
3. Store the forensic image in a designated evidence directory.
4. Calculate SHA-256 hashes for collected evidence files.
5. Add the forensic image to Autopsy.
6. Examine available digital artifact categories.
7. Collect and review Windows-related artifacts.
8. Generate forensic reports.
9. Document findings and investigation limitations.

Detailed procedures are available in [Investigation Methodology](methodology.md).

## 8. Evidence Acquisition

A laboratory USB device was selected as the acquisition source in FTK Imager.

| Parameter | Recorded Observation |
|-----------|----------------------|
| Source device | Generic Flash Disk USB Device |
| Reported capacity | 31 GB |
| Physical drive | PHYSICALDRIVE1 |
| Image format | E01 |
| Image filename | Lab_USB_Image |
| Image segments | E01–E11 |
| Acquisition duration | 44 minutes and 44 seconds |
| Image creation status | Successful |
| Post-acquisition verification | Enabled |

FTK Imager reported successful forensic image creation.

Complete source-to-image hash equivalence cannot be confirmed from the available records.

## 9. Evidence Integrity

SHA-256 hash values were calculated using Windows PowerShell for forensic image fragments, exported Windows Event Logs, and investigation notes.

Cryptographic hashing supports evidence integrity by providing reference fingerprints that can be compared to detect file changes.

Historical hash values and evidence availability are documented in the [Digital Evidence Inventory](evidence-inventory.md).

The underlying evidence files are currently unavailable. Therefore, independent hash recalculation and complete integrity verification cannot be performed.

## 10. Investigation Findings

### 10.1 Autopsy Artifact Examination

The available screenshots and academic report document the following observations:

| Artifact | Recorded Observation |
|----------|----------------------|
| Deleted Files | 46 entries in an earlier analysis view |
| Web Downloads | 1 result |
| EXIF Metadata | 1 result |
| User Content Suspected | 1 result |

These artifact categories represent potential investigative leads.

The available records do not establish a direct connection between these artifacts and the suspected unauthorized copying of confidential information.

The final deleted-file count cannot be independently established.

### 10.2 Windows Event Log Examination

The following Event Logs were exported during the practical exercise:

- Application Event Log
- System Event Log
- Filtered Security Event Log

The Security Event Log filter included:

| Event ID | Description |
|----------|-------------|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logoff |

Individual event records, associated user accounts, and relevant timestamps were not sufficiently captured to establish unauthorized access.

### 10.3 USB Registry Examination

The academic investigation report documents USB storage device entries under:

`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Enum\USBSTOR`

The documented device entries included SanDisk Cruzer Blade and SanDisk Cruzer Force.

These records indicate that Windows maintained information associated with the identified USB storage devices.

They do not independently establish that confidential files were transferred.

### 10.4 Forensic Report Generation

HTML reports were generated using Autopsy.

An earlier report indicated that ingest services had not completed. A subsequent report contained additional artifact categories without a visible incomplete-ingest warning.

Complete ingest status cannot be independently confirmed.

Further details are available in [Investigation Findings](findings.md).

## 11. Investigation Timeline

The following timeline represents documented laboratory activities rather than a confirmed timeline of the suspected security incident.

| Date | Activity |
|------|----------|
| 14 October 2026 | USB forensic image acquisition using FTK Imager |
| 14 October 2026 | Windows Event Log collection and SHA-256 hash calculation |
| 15 October 2026 | Autopsy artifact examination |
| 15 October 2026 | Initial and subsequent HTML report generation |

Exact acquisition and evidence-handling timestamps were not fully recorded in the available documentation.

## 12. Evidence Handling and Chain of Custody

The academic exercise involved collecting, storing, hashing, and examining digital evidence.

Evidence identification and storage details were documented to support traceability.

However, a complete formal chain-of-custody record, including signed evidence transfers and exact handling timestamps, is not available.

No undocumented evidence transfers or signatures have been assumed.

## 13. Investigation Assessment

| Investigation Question | Assessment |
|------------------------|------------|
| Was a forensic image successfully created? | Yes, as reported by FTK Imager |
| Were SHA-256 hashes calculated? | Yes, documented |
| Was complete source-to-image integrity established? | Not established |
| Were digital artifact categories identified? | Yes |
| Were USB device records documented? | Yes |
| Was the missing confidential file recovered? | Not established |
| Was unauthorized file copying confirmed? | Not established |
| Was a responsible individual identified? | Not established |

## 14. Investigation Limitations

- The underlying forensic image files and exported evidence are currently unavailable due to storage device corruption.
- Independent examination of the original evidence cannot currently be performed.
- Complete source-to-image hash verification records are unavailable.
- Individual artifact contents and timestamps are not fully documented.
- Specific security event records and associated user accounts cannot be independently examined.
- Complete Autopsy ingest status cannot be confirmed.
- A complete formal chain-of-custody record is unavailable.

These limitations restrict the conclusions that can be drawn from the investigation.

## 15. Recommendations

The following practices are recommended for future digital forensic investigations:

- Preserve original evidence without modification.
- Maintain secure backups of forensic images and investigation records.
- Document source and image verification hashes.
- Maintain detailed evidence-handling and chain-of-custody records.
- Confirm completion of forensic analysis processes before generating final reports.
- Record relevant artifact paths, timestamps, and associated user details.
- Correlate multiple independent artifacts before reaching conclusions.
- Clearly distinguish factual observations from interpretations.

These recommendations represent forensic best practices and are not claims of additional work performed during this investigation.

## 16. Final Conclusion

The academic investigation demonstrated practical application of digital forensic image acquisition, cryptographic hashing, Windows Event Log collection, USB artifact examination, digital evidence analysis, and forensic reporting.

The available supporting records document the investigation workflow and several preliminary artifact observations.

However, the evidence is insufficient to establish that unauthorized data copying occurred, that the missing confidential file was transferred to a USB device, or that a particular individual was responsible.

The final case assessment is therefore inconclusive.

## 17. Key Learning Outcomes

This project provided foundational practical experience in:

- Digital forensic investigation procedures
- FTK Imager and Autopsy
- Physical storage device imaging
- SHA-256 cryptographic hashing
- Digital evidence preservation
- Windows Event Log examination
- USB-related artifact identification
- Evidence inventory management
- Forensic documentation and reporting
- Evidence-based analytical reasoning

## 18. Supporting Documentation

- [Investigation Methodology](methodology.md)
- [Investigation Findings](findings.md)
- [Tools and Technologies Used](tools-used.md)
- [Digital Evidence Inventory](evidence-inventory.md)

## Disclaimer

This project is based on an academic digital forensics assignment involving a fictional organization and case scenario.

The portfolio report has been prepared using the retained academic investigation report and available original laboratory screenshots.

All observations and conclusions are limited to the available supporting records. No fabricated evidence, hash values, screenshots, or investigation results have been included.

This project is intended for educational purposes and to demonstrate foundational cybersecurity and digital forensics skills.
