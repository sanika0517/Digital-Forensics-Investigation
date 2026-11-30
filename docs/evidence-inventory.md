
# Digital Evidence Inventory

**Case ID:** DF-2026-001  
**Investigation Period:** 14–15 October 2026  
**Investigation Type:** Academic Digital Forensics Investigation

## 1. Purpose

This evidence inventory documents the digital evidence collected, processed, and examined during the academic investigation.

The inventory supports evidence identification, traceability, preservation, and investigation documentation.

## 2. Evidence Inventory

| Evidence ID | Evidence Item | Format | Collection Tool |
|-------------|---------------|--------|-----------------|
| E-01 | Lab_USB_Image.E01–E11 | Segmented E01 | FTK Imager |
| E-02 | Application_Log.evtx | EVTX | Windows Event Viewer |
| E-03 | System_Log.evtx | EVTX | Windows Event Viewer |
| E-04 | Security_Filtered_4624_4625_4634.evtx | EVTX | Windows Event Viewer |
| E-05 | Case_Notes.txt | TXT | Investigation documentation |
| E-06 | Image_Hashes.txt | TXT | Windows PowerShell |

## 3. Forensic Image Details

| Parameter | Recorded Details |
|-----------|------------------|
| Evidence ID | E-01 |
| Source device | Generic Flash Disk USB Device |
| Reported source capacity | 31 GB |
| Physical drive | PHYSICALDRIVE1 |
| Acquisition tool | FTK Imager 8.3.0.27 |
| Image format | E01 |
| Image name | Lab_USB_Image |
| Number of segments | 11 |
| Fragment size setting | 1500 MB |
| Compression level | 6 |
| Acquisition duration | 44 minutes and 44 seconds |
| Acquisition status | Successful |
| Post-acquisition verification | Enabled |
| Complete hash equivalence | Not established |

The forensic image was stored in the designated evidence directory on a separate drive from the acquisition source.

## 4. Original Evidence Storage

The following directory structure represents the documented storage locations used during the academic investigation.

```text
C:\ForensicsLab\
└── DF-2026-001\
    ├── Evidence\
    │   ├── Lab_USB_Image.E01
    │   ├── Lab_USB_Image.E02
    │   ├── ...
    │   ├── Lab_USB_Image.E11
    │   ├── Application_Log.evtx
    │   ├── System_Log.evtx
    │   └── Security_Filtered_4624_4625_4634.evtx
    └── Notes\
        ├── Case_Notes.txt
        └── Image_Hashes.txt
```

This structure represents the original laboratory storage arrangement, not the current GitHub repository.

## 5. Recorded SHA-256 Hash Values

The following SHA-256 values were recorded in the retained academic investigation report.

### Application Event Log

**Evidence ID:** E-02

```text
E70ACBA9286D8947C5BB0D5B46EFCB39F2EED928AB6170B52803DE3FEE79103
```

### System Event Log

**Evidence ID:** E-03

```text
F830BCC8BD2BF8084EB8D010F5930474A84E25E65CEC9D6F3BD155D78E432CA8
```

### Filtered Security Event Log

**Evidence ID:** E-04

```text
E26A53F1A16F49101F85DD715B982C2A9B052EE05540016BDAEE124D76DBDBE8
```

### Investigation Notes

**Evidence ID:** E-05

```text
DEE162BD4E78779C43858C7EAF3DF1992B93E4B383AFF2C38AF7D40EA0A1DD77
```

### Forensic Image Fragment Hashes

SHA-256 hashes were calculated for the forensic image fragments using Windows PowerShell.

The available screenshots show hash calculation output and a command intended to export the results to Image_Hashes.txt.

However, a complete and reliable filename-to-hash mapping for every image fragment is not available.

### Hash Verification Limitation

The hash values listed above are historical values transcribed from the retained academic report.

They cannot currently be independently recalculated because the underlying evidence files are unavailable.

These values do not establish complete source-to-image hash equivalence or a verified before-and-after hash match.

## 6. Supporting Documentation

The following supporting records remain available:

- Academic digital forensics investigation report
- FTK Imager acquisition screenshot
- PowerShell SHA-256 calculation screenshots
- Evidence directory screenshot
- Autopsy data source screenshot
- Autopsy deleted-file examination screenshot
- Autopsy web download artifact screenshot
- Autopsy report generation screenshot
- Autopsy HTML report screenshots

These records support documentation of the practical investigation workflow and visible tool outputs.

## 7. Evidence Availability

| Evidence Item | Current Availability |
|---------------|----------------------|
| Original forensic image files | Unavailable |
| Exported Windows Event Logs | Unavailable |
| Original investigation notes file | Unavailable |
| Original image hash record file | Unavailable |
| Recorded hash values in academic report | Available |
| Academic investigation report | Available |
| Original laboratory screenshots | Available |
| Autopsy HTML report screenshots | Available |
| Complete original Autopsy case data | Unavailable |

The underlying evidence files are currently unavailable due to storage device corruption.

The retained screenshots and academic report are used as supporting documentation for this portfolio.

## 8. Chain of Custody

Chain of custody is the chronological documentation of the collection, handling, storage, and transfer of digital evidence.

During this academic exercise, the evidence was collected and processed by the student examiner.

The available records document acquisition, hashing, analysis, and reporting activities.

However, a complete formal chain-of-custody record, including signed evidence transfers and exact handling timestamps, was not maintained in the available documentation.

No undocumented evidence transfers or signatures have been assumed.

## 9. Evidence Preservation Principles

The following principles are important in digital forensic investigations:

- Preserve original evidence without unnecessary modification.
- Perform analysis using forensic copies where possible.
- Calculate and record cryptographic hash values.
- Maintain accurate evidence identification records.
- Document evidence handling and investigation activities.
- Protect evidence from unauthorized access.
- Clearly record missing evidence and investigation limitations.

## 10. Conclusion

The evidence inventory demonstrates foundational knowledge of digital evidence collection, identification, hashing, preservation, and documentation.

The available records support the documented academic investigation workflow but do not independently establish unauthorized data theft.

All evidence details and recorded hash values are based on the retained academic investigation report and supporting screenshots.

No missing evidence, hash values, or chain-of-custody records have been fabricated.
