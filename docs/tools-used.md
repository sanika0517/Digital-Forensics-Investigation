
# Tools and Technologies Used

**Case ID:** DF-2026-001

This document describes the tools and technologies used during the academic digital forensics investigation, their purpose, and their practical application.

## 1. FTK Imager

**Version:** 8.3.0.27  
**Category:** Digital Forensic Acquisition Tool

### Overview

FTK Imager is a digital forensics tool used to acquire forensic images of storage devices and examine digital evidence.

### Practical Application

- Selected a laboratory USB device as the acquisition source.
- Created a forensic image in E01 format.
- Configured image fragmentation and compression.
- Enabled post-acquisition image verification.
- Recorded successful forensic image creation.

### Skills Demonstrated

- Forensic image acquisition
- Physical drive imaging
- Evidence preservation
- Segmented image management

## 2. Autopsy

**Version:** 4.23.1  
**Category:** Digital Forensic Analysis Tool

### Overview

Autopsy is an open-source digital forensics platform used to examine forensic images, file systems, metadata, and digital artifacts.

### Practical Application

- Created a forensic investigation case.
- Added the acquired E01 image as a data source.
- Examined deleted-file entries.
- Reviewed web download artifacts.
- Identified EXIF metadata and User Content Suspected result categories.
- Generated HTML forensic reports.

### Skills Demonstrated

- Forensic case management
- Digital artifact examination
- File system analysis
- Metadata identification
- Forensic report generation

## 3. Windows PowerShell

**Category:** Command-Line and Scripting Tool

### Overview

Windows PowerShell is a command-line environment used for system administration, automation, and file operations.

In digital forensics, PowerShell can assist with evidence collection, hashing, and documentation.

### Practical Application

- Calculated SHA-256 hash values.
- Processed forensic image fragments.
- Calculated hashes for exported Windows Event Logs.
- Used commands to export hash calculation results to a text file.

### Command Used

```powershell
Get-FileHash -Algorithm SHA256
```

SHA-256 generates a digital fingerprint that can be used to detect changes to a file when compared with a previously recorded hash.

### Skills Demonstrated

- Command-line operations
- Cryptographic hashing
- Evidence integrity concepts
- Hash documentation

## 4. Windows Event Viewer

**Category:** Windows Log Analysis Tool

### Overview

Windows Event Viewer is a built-in Windows utility used to view application, system, and security-related event logs.

### Practical Application

- Examined Windows Event Logs.
- Exported Application and System logs.
- Filtered Security logs using relevant event IDs.
- Preserved exported logs in EVTX format.

### Relevant Security Event IDs

| Event ID | Description |
|----------|-------------|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logoff |

### Skills Demonstrated

- Windows Event Log collection
- Security event filtering
- Authentication event interpretation
- Log preservation

## 5. Windows Registry Editor

**Category:** Windows Artifact Examination Tool

### Overview

Windows Registry Editor provides access to configuration information stored by the Windows operating system.

Registry artifacts can assist forensic investigators in identifying previously recognized hardware and storage devices.

### Practical Application

The academic investigation report documents examination of USB-related registry entries at:

`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Enum\USBSTOR`

The documented entries included USB storage device information.

### Skills Demonstrated

- Windows Registry navigation
- USB artifact identification
- Device history examination
- Understanding artifact limitations

## 6. Windows 11

**Category:** Operating System

Windows 11 was the operating environment used during the academic investigation.

It provided the environment for forensic acquisition, evidence collection, command-line operations, and forensic analysis.

## Technology Summary

| Tool / Technology | Purpose |
|-------------------|---------|
| FTK Imager | Forensic image acquisition |
| Autopsy | Digital evidence and artifact analysis |
| Windows PowerShell | SHA-256 hash calculation |
| Windows Event Viewer | Event Log collection and examination |
| Windows Registry Editor | USB-related artifact examination |
| Windows 11 | Investigation environment |
| E01 | Forensic image format |
| EVTX | Windows Event Log file format |
| SHA-256 | Cryptographic hashing algorithm |
| HTML | Forensic report format |

## Documentation and Portfolio Platform

GitHub and Markdown are used to organize and present the investigation methodology, findings, supporting screenshots, and technical documentation.

## Conclusion

The combined use of these tools provided practical exposure to the digital forensic investigation workflow, including evidence acquisition, hashing, artifact examination, evidence management, and reporting.

The project demonstrates foundational digital forensics skills developed through an academic practical exercise rather than professional investigation experience.
