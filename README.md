# Shipping Label Scanner

Scan the QR code on shipping labels with a phone and log it to Google Sheets.

## Files
| File | Location | Purpose |
|---|---|---|
| in.html | GitHub `quet-hang` | Phone scanner for label printing (version 13) |
| InDon.gs | Apps Script project `in-don` | Sorts codes into columns, writes to the daily tab, detects duplicates |
| index.html | Handover repo | Scanner for daily parcel handover (version 2) |

## After editing
- HTML files: commit, wait 2 minutes, open the link with a new `?v=` number.
- InDon.gs: Save, then Deploy > Manage deployments > New version.

## Printing workflow
1. Tap "Lô mới" (new batch) and note the "trên sheet" (on sheet) count if shown.
2. Turn on "Chống nhòe" (anti-blur) if available, and use good lighting.
3. For high volume, open the same link on a second phone.
4. After printing, compare the number of labels with the number of codes on the sheet.

## Notes
- A yellow frame means some codes are not on the sheet yet. Do not clear browser data.
- Never put passwords, `/exec` links or sheet links in this repository.
