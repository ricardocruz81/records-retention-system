# Records Retention System

## Overview
A SharePoint Online records management solution applying retention policies, label-based compliance, and automated archival workflows using Microsoft Purview and Power Automate.

## Features
- Retention labels applied per document type/category
- Automated archive flow (moves expired docs to Archive library)
- Retention schedule register (SharePoint list)
- Compliance admin dashboard
- Disposition review workflow for records at end-of-life
- Integration with Microsoft Purview retention policies

## Retention Schedule (config)
| Record Type | Retention Period | Trigger | Action |
|-------------|-----------------|---------|--------|
| Financial Records | 7 years | Created | Archive then Delete |
| HR Personnel Files | 7 years after employment | Modified | Archive |
| Contracts | 6 years after expiry | ExpiryDate | Archive |
| Meeting Minutes | 3 years | Created | Delete |
| Project Documents | 5 years after close | Modified | Archive |

## Project Structure
```
05-records-retention-system/
├── scripts/
│   ├── Provision-Retention.ps1        # Site + list setup
│   ├── Apply-RetentionLabels.ps1      # Apply labels via PnP
│   └── Run-ArchivalProcess.ps1        # Move expired docs to archive
├── config/
│   └── retention-schedule.json        # Retention rules by document type
├── flows/
│   └── disposition-review-README.md   # Disposition workflow guide
└── docs/
    ├── purview-integration.md         # Microsoft Purview setup
    └── retention-policy.md           # Written policy document
```

## Quick Start
```powershell
Connect-PnPOnline -Url "https://yourtenant.sharepoint.com/sites/records" -Interactive
.\scripts\Provision-Retention.ps1
.\scripts\Apply-RetentionLabels.ps1 -SchedulePath ".\config\retention-schedule.json"
```

## License
MIT
