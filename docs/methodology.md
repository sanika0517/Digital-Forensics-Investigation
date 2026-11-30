
# Investigation Methodology

**Case ID:** DF-2026-001  
**Investigation Type:** Academic Digital Forensics Investigation  
**Investigation Period:** 14–15 October 2026  
**Environment:** Windows 11

## 1. Evidence Acquisition

FTK Imager was used to acquire a forensic image of an authorized laboratory USB device.

The forensic image was created in the Expert Witness Format (E01) and stored in a separate evidence directory to preserve the original source media.

### Acquisition Details

- Tool: FTK Imager 8.3.0.27
- Acquisition type: Physical drive imaging
- Image format: E01
- Image name: Lab_USB_Image
- Image segments: E01–E11
- Fragment size setting: 1500 MB
- Compression level: 6
- Acquisition duration: 44 minutes and 44 seconds
- Image creation status: Successful

FTK Imager reported successful image creation.

## 2. Evidence Integrity Verification

SHA-256 cryptographic hash values were calculated using Windows PowerShell to support evidence integrity verification.

The Get-FileHash command was used to calculate hashes for the forensic image fragments and exported Windows Event Log files.

FTK Imager was also configured to verify the forensic image after acquisition.

Hashing provides a digital fingerprint of a file and helps detect changes to digital evidence.

However, a complete source-to-image hash comparison cannot be confirmed from the available supporting records.

## 3. Evidence Analysis

The acquired forensic image was added as a data source in Autopsy for examination.

### Analysis Details

- Tool: Autopsy 4.23.1
- Case name: DF-2026-001-Autopsy
- Data source: Lab_USB_Image.E01

The analysis included the examination of:

- File system information
- Deleted-file entries
- Web download artifacts
- EXIF metadata
- User Content Suspected results

The identified artifact categories were treated as investigative leads rather than direct proof of unauthorized activity.

## 4. Windows Event Log Examination

Windows Event Logs were collected to examine system activity and potential security-related events.

The collected logs included:

- Application Event Log
- System Event Log
- Filtered Security Event Log

The Security Event Log filter included the following event IDs:

| Event ID | Description |
|----------|-------------|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logoff |

These event types can assist investigators in understanding user authentication and system activity.

Individual event details were not sufficiently captured in the available records to establish unauthorized access or file copying.

## 5. USB Artifact Examination

USB-related Windows Registry artifacts were examined to understand previously recorded USB device information.

The registry location documented during the investigation was:

`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Enum\USBSTOR`

USB registry artifacts can provide information about storage devices recognized by a Windows system.

However, the presence of a USB device record alone does not establish that confidential files were transferred to that device.

## 6. Evidence Management and Documentation

The investigation records included:

- Segmented forensic image files
- Exported Windows Event Logs
- SHA-256 hash calculations
- Investigation notes
- Supporting screenshots
- Autopsy HTML reports

An HTML forensic report was generated using Autopsy to document the analysis results.

An earlier report indicated that ingest services had not completed. A later report was generated with additional artifact categories, although complete ingest status cannot be independently confirmed from the available records.

## 7. Investigation Limitations

The following limitations were identified:

- The underlying forensic image files and exported evidence are currently unavailable due to storage device corruption.
- Complete source-to-image hash equivalence cannot be independently confirmed.
- Detailed artifact timestamps and individual event records are not fully available.
- Complete Autopsy ingest status cannot be independently verified.
- The available evidence is insufficient to establish unauthorized file copying or identify a responsible individual.

## 8. Conclusion

The investigation provided practical exposure to digital forensic acquisition, evidence preservation, cryptographic hashing, Windows artifact examination, forensic analysis, and investigation reporting.

The exercise demonstrated the importance of maintaining evidence integrity, documenting investigative procedures, and distinguishing factual observations from assumptions.

The available evidence does not establish that unauthorized data theft occurred.

## Documentation Note

This project is based on an academic digital forensics assignment involving a fictional case scenario.

The portfolio documentation has been prepared using the original academic investigation report and available screenshots captured during the practical exercise on 14–15 October 2026.

All observations and conclusions are limited to the available supporting records. No fabricated evidence, hash values, screenshots, or investigation results have been included.

This project is intended for educational and cybersecurity portfolio purposes.
