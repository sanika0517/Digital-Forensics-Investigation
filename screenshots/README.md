
# Digital Forensics Investigation — Screenshot Gallery

**Case ID:** DF-2026-001  
**Investigation Period:** 14–15 October 2026  
**Investigation Type:** Academic Digital Forensics Investigation

This gallery presents supporting screenshots from the original digital forensics practical exercise using FTK Imager, Windows PowerShell, and Autopsy.

## 1. Forensic Image Acquisition

**Tool:** FTK Imager

![Forensic Image Acquisition](01-ftk-image-acquisition.png)

FTK Imager reported successful forensic image creation from the laboratory USB device.

- Source: PHYSICALDRIVE1
- Image name: Lab_USB_Image
- Acquisition duration: 44 minutes and 44 seconds
- Status: Image created successfully

## 2. SHA-256 Hash Calculation

**Tool:** Windows PowerShell

![SHA-256 Hash Calculation](02-sha256-hash-calculation.png)

SHA-256 hash values were calculated using the Get-FileHash command to support digital evidence integrity verification.

The screenshot documents hash calculation rather than a confirmed source-to-image hash match.

## 3. Forensic Image Fragment Hashing

**Tool:** Windows PowerShell

![Image Fragment Hashing](03-image-fragment-hashing.png)

This screenshot shows SHA-256 hash calculation output for forensic image files and the command used to export hash results to a text file.

A complete filename-to-hash mapping cannot be independently established from the retained screenshots.

## 4. Digital Evidence Organization

**Tool:** Windows File Explorer

![Evidence Directory](04-evidence-directory.png)

The evidence directory contained:

- Segmented forensic image files (E01–E11)
- Application Event Log
- System Event Log
- Filtered Security Event Log

The directory demonstrates the organization of collected digital evidence during the practical exercise.

## 5. Autopsy Data Source Examination

**Tool:** Autopsy 4.23.1

![Autopsy Data Source](05-autopsy-data-source.png)

The acquired forensic image was added to Autopsy as a data source for digital evidence examination and artifact identification.

The screenshot documents the data source and ongoing analysis activity.

## 6. Deleted-File Examination

**Tool:** Autopsy 4.23.1

![Deleted File Analysis](06-deleted-file-analysis.png)

During an earlier stage of analysis, Autopsy displayed:

- All deleted-file entries: 46
- File System category: 0

The displayed count changed during subsequent processing. These observations do not establish recovery of the missing confidential project file.

## 7. Web Download Artifact

**Tool:** Autopsy 4.23.1

![Web Download Artifact](07-web-download-artifact.png)

Autopsy displayed one web download artifact associated with a Windows 11-related filename.

This artifact represents a potential investigative lead and does not independently establish unauthorized downloading or data transfer.

## 8. Autopsy Report Generation

**Tool:** Autopsy 4.23.1

![Autopsy Report Generation](08-autopsy-analysis-results.png)

This screenshot documents HTML forensic report generation and the artifact categories displayed in Autopsy.

The visible categories included:

- Web Downloads
- EXIF Metadata
- User Content Suspected

These categories represent preliminary investigative observations rather than confirmed malicious activity.

## 9. Initial Forensic Report

**Tool:** Autopsy HTML Reporting

![Initial Forensic Report](09-initial-forensic-report.png)

The initial HTML forensic report documented the case information and available analysis results.

The report displayed a warning indicating that ingest services had not completed when it was generated.

This limitation is retained for transparency.

## 10. Updated Forensic Report

**Tool:** Autopsy HTML Reporting

![Updated Forensic Report](10-updated-forensic-report.png)

A subsequent HTML report was generated containing additional artifact categories and no visible incomplete-ingest warning.

However, complete ingest status cannot be independently confirmed from the available supporting records.

## Investigation Limitations

- The underlying forensic image files and exported evidence are currently unavailable due to storage device corruption.
- Complete source-to-image hash equivalence cannot be independently confirmed.
- The screenshots document visible tool outputs and investigation activities.
- The available observations do not establish unauthorized file copying or identify a responsible individual.

## Evidence Transparency

All screenshots originate from the original academic practical exercise and are not recreated or simulated forensic outputs.

Descriptive filenames have been assigned for portfolio organization. Where necessary, publication copies may be cropped or redacted to protect personal information.

## Related Documentation

- [Investigation Methodology](../docs/methodology.md)
- [Investigation Findings](../docs/findings.md)
- [Tools and Technologies Used](../docs/tools-used.md)
- [Digital Evidence Inventory](../docs/evidence-inventory.md)
- [Complete Investigation Report](../docs/investigation-report.md)
- [Return to Project Overview](../README.md)

## Disclaimer

This investigation was conducted for educational purposes using a fictional case scenario.

The screenshots demonstrate foundational digital forensics skills and do not represent a real corporate security incident.
