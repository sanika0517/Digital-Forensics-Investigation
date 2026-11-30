
# Digital Forensics Investigation Using FTK Imager & Autopsy

![Domain](https://img.shields.io/badge/Domain-Digital%20Forensics-blue)
![Platform](https://img.shields.io/badge/Platform-Windows%2011-0078D6)
![Project](https://img.shields.io/badge/Project-Academic%20Portfolio-green)
![Case](https://img.shields.io/badge/Case-DF--2026--001-orange)

## Project Overview

This project demonstrates a practical digital forensics investigation conducted as part of an academic cybersecurity assignment.

The investigation involved forensic image acquisition, cryptographic hashing, Windows Event Log examination, USB artifact identification, digital evidence analysis, and forensic reporting using FTK Imager and Autopsy.

The project has been organized as a cybersecurity portfolio to demonstrate foundational technical skills, evidence-based analytical reasoning, and professional investigation documentation.

## Case Scenario

| Parameter | Details |
|-----------|---------|
| Case ID | DF-2026-001 |
| Organization | ABC Solutions Pvt. Ltd. (Fictional) |
| Case Type | Suspected Unauthorized Data Copying |
| Investigation Period | 14–15 October 2026 |
| Environment | Windows 11 |
| Case Assessment | Inconclusive |

The fictional case involved a missing confidential project file and suspected USB storage device involvement.

The objective was to apply digital forensic techniques to examine available evidence and identify potential investigative leads.

## Investigation Objectives

- Acquire a forensic image of a laboratory USB device.
- Understand digital evidence preservation.
- Calculate SHA-256 cryptographic hashes.
- Examine forensic images using Autopsy.
- Collect and examine Windows Event Logs.
- Identify USB-related registry artifacts.
- Document forensic observations and investigation limitations.
- Prepare a structured investigation report.

## Tools and Technologies

| Tool / Technology | Application |
|-------------------|-------------|
| FTK Imager | Forensic image acquisition |
| Autopsy 4.23.1 | Digital evidence and artifact analysis |
| Windows PowerShell | SHA-256 hash calculation |
| Windows Event Viewer | Event Log collection and filtering |
| Windows Registry Editor | USB artifact examination |
| Windows 11 | Investigation environment |
| E01 | Forensic image format |
| EVTX | Windows Event Log format |
| Markdown & GitHub | Technical documentation and portfolio presentation |

## Investigation Workflow

```mermaid
flowchart TD
    A[Evidence Identification] --> B[Forensic Image Acquisition]
    B --> C[SHA-256 Hash Calculation]
    C --> D[Digital Evidence Examination]
    D --> E[Artifact Identification]
    E --> F[Findings Documentation]
    F --> G[Investigation Report]
    G --> H[Final Case Assessment]
```

## Key Investigation Observations

| Investigation Area | Recorded Observation |
|--------------------|----------------------|
| Forensic Image Acquisition | Successful image creation reported |
| Image Format | Segmented E01 |
| Image Segments | E01–E11 |
| Acquisition Duration | 44 minutes and 44 seconds |
| SHA-256 Hash Calculation | Documented |
| Deleted-File Examination | Preliminary entries observed |
| Web Download Artifacts | 1 result |
| EXIF Metadata | 1 result |
| User Content Suspected | 1 result |
| Windows Event Log Collection | Documented |
| USB Registry Examination | Documented |
| Unauthorized Data Copying | Not established |

The identified artifacts represent investigative leads and do not independently establish malicious activity or unauthorized file transfer.

## Investigation Screenshots

### Forensic Image Acquisition — FTK Imager

![FTK Imager Acquisition](screenshots/01-ftk-image-acquisition.png)

FTK Imager reported successful creation of the forensic image.

### Evidence Hashing — PowerShell

![SHA-256 Hash Calculation](screenshots/03-image-fragment-hashing.png)

SHA-256 hashes were calculated to support evidence integrity documentation.

### Digital Evidence Analysis — Autopsy

![Autopsy Analysis](screenshots/06-deleted-file-analysis.png)

Autopsy was used to examine forensic image contents and identify potential investigative artifacts.

### Forensic Report Generation

![Autopsy Forensic Report](screenshots/10-updated-forensic-report.png)

An HTML forensic report was generated to document available investigation results.

**[View the complete investigation screenshot gallery](screenshots/README.md)**

## Project Documentation

| Document | Description |
|----------|-------------|
| [Investigation Methodology](docs/methodology.md) | Investigation procedures and workflow |
| [Investigation Findings](docs/findings.md) | Recorded observations and artifact findings |
| [Tools and Technologies](docs/tools-used.md) | Tools used and their practical applications |
| [Digital Evidence Inventory](docs/evidence-inventory.md) | Evidence identification, hashing and availability |
| [Investigation Report](docs/investigation-report.md) | Complete case documentation and assessment |
| [Screenshot Gallery](screenshots/README.md) | Original investigation screenshots with explanations |
| [References](resources/references.md) | Technical resources and forensic guidelines |

## Repository Structure

```text
Digital-Forensics-Investigation/
├── README.md
├── docs/
│   ├── methodology.md
│   ├── findings.md
│   ├── tools-used.md
│   ├── evidence-inventory.md
│   └── investigation-report.md
├── screenshots/
│   ├── README.md
│   └── Investigation screenshots (01–10)
└── resources/
    └── references.md
```

## Technical Skills Demonstrated

- Digital Forensics Fundamentals
- Forensic Image Acquisition
- Digital Evidence Preservation
- SHA-256 Cryptographic Hashing
- Windows Event Log Examination
- USB Registry Artifact Identification
- Digital Artifact Analysis
- Evidence Inventory Management
- Forensic Report Generation
- Technical Documentation
- Evidence-Based Analytical Reasoning

## Investigation Limitations

The underlying forensic image files and exported evidence are currently unavailable due to storage device corruption.

This portfolio has been prepared using the retained academic investigation report and original laboratory screenshots.

- Complete source-to-image hash equivalence cannot be independently confirmed.
- Detailed artifact contents and timestamps cannot currently be re-examined.
- Complete Autopsy ingest status cannot be independently verified.
- A complete formal chain-of-custody record is unavailable.
- The available evidence does not establish unauthorized data copying.

These limitations are documented to maintain transparency and avoid unsupported forensic conclusions.

## Final Conclusion

This investigation provided practical exposure to digital forensic acquisition, evidence preservation, cryptographic hashing, Windows artifact examination, forensic analysis, and investigation reporting.

Although several potential investigative leads were identified, the available evidence is insufficient to establish unauthorized data theft or identify a responsible individual.

The final case assessment is therefore inconclusive.

## Key Learning Outcomes

Through this project, I developed a foundational understanding of the digital forensic investigation lifecycle and the importance of preserving evidence integrity, maintaining accurate documentation, and distinguishing factual observations from assumptions.

## Disclaimer

This project is based on an academic digital forensics assignment involving a fictional organization and case scenario.

The investigation was conducted for educational purposes in a laboratory environment.

The documentation and screenshots represent academic practical experience rather than professional forensic investigation experience.

No fabricated forensic evidence or unsupported investigation conclusions have been intentionally included.
