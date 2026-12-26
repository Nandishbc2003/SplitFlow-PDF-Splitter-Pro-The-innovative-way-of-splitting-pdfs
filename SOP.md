# PDF Splitter Pro - Standard Operating Procedure

## Document Control

| Item | Detail |
| --- | --- |
| Project | PDF Splitter Pro |
| Document | Standard Operating Procedure |
| Version | 2.0 |
| Purpose | Safe, repeatable splitting of large PDFs into ordered shareable parts |
| Primary browser | Google Chrome |
| Hosting | GitHub Pages |
| Processing model | Local browser processing, no PDF upload |

## 1. Purpose

This SOP defines the standard method to split a large PDF into smaller ordered parts using PDF Splitter Pro. It covers preparation, execution, quality checking, resume handling, troubleshooting, GitHub publishing, and project promotion notes.

## 2. Project Promotion Summary

PDF Splitter Pro was created to solve a practical problem faced by students, teachers, accountants, office users, and anyone sharing large study or work PDFs. A huge PDF may contain thousands of pages and may be rejected by chat apps, email, or portals. Manual splitting wastes time and creates page-order mistakes.

The creator identified the problem from real use, tested large-file behaviour, checked download triggering on phone Chrome, refined the workflow into one-click automation, verified part naming and page order, and prepared the project for GitHub so others can use it freely.

Key creator contributions:

- Defined the real requirement: all pages, in order, below sharing size limits
- Tested with a large multi-thousand-page PDF
- Verified that parts must download automatically without repeated clicking
- Insisted on editable MB and page range with useful defaults
- Improved usability for phone Chrome
- Moved the working tool into a GitHub-ready single-file website
- Requested professional documentation: SOP, concepts book, user guide, and feature guide
- Promoted a clean black and white neumorphism layered design

## 3. Scope

This SOP applies to:

- Splitting one PDF into multiple PDF parts
- Target part size control in MB
- Full PDF or selected page range
- Phone Chrome and laptop Chrome use
- GitHub Pages publishing and updating
- Manual resume after stop, crash, or interruption

This SOP does not cover:

- Editing PDF text or images
- Removing PDF passwords
- Repairing damaged PDFs
- Guaranteed handling of extremely large files beyond browser memory

## 4. Roles and Responsibilities

| Role | Responsibility |
| --- | --- |
| Creator or maintainer | Maintain code, README, guides, GitHub Pages link, and version updates |
| Operator | Prepare PDF, run splitter, verify downloads, share parts in order |
| Reviewer | Check page count, part order, file sizes, and sample pages |
| Receiver | Download parts in order and report missing or damaged parts |

One person can perform all roles for personal use.

## 5. Prerequisites

Before starting, confirm:

- Original PDF backup is available
- Enough free storage for output parts
- Chrome browser is updated
- Website link opens correctly
- Internet is available for page and pdf-lib library loading
- Device battery is sufficient or charger is connected
- Other heavy tabs are closed for large files
- Downloads folder has enough space

## 6. Standard Inputs

| Input | Standard |
| --- | --- |
| Source file | One PDF |
| Target MB | Default 29 MB |
| Page range | Default page 1 to last page |
| Start part | Default 1 |
| Download wait | Default 1 second |
| Browser | Chrome recommended |

## 7. Standard Outputs

Each output part must have:

- Clear part number
- Page range in filename
- Size near or below target MB where practical
- Correct page order
- Openable PDF format

Example:

```text
document_Part_01_Pages_0001_to_0194.pdf
document_Part_02_Pages_0195_to_0388.pdf
```

## 8. Procedure Before Splitting

1. Open the GitHub Pages website in Chrome.
2. Confirm the page shows Browser mode ready.
3. Tap Test download if using a new phone or browser.
4. Confirm the test file appears in Downloads.
5. Check free storage.
6. Decide target MB based on sharing limit.
7. Keep original PDF unchanged.

## 9. Procedure to Split

1. Upload the PDF using Choose file or drag and drop.
2. Wait for PDF loaded message.
3. Confirm file name, file size, and total pages.
4. Keep defaults or change target MB and page range.
5. Review estimated pages per part and total parts.
6. Click Start splitting and auto download once.
7. Tap Allow if Chrome asks for multiple downloads.
8. Keep the tab open and in front.
9. Monitor progress bar, elapsed time, ETA, and log.
10. Do not refresh or close the tab during the run.
11. Wait for Completed message.
12. Download the log if record keeping is needed.

## 10. Quality Check Procedure

After completion:

1. Count downloaded parts.
2. Compare count with log.
3. Sort files by name.
4. Confirm Part numbers are continuous.
5. Confirm page ranges are continuous with no gap.
6. Open first part and check first page.
7. Open a middle part and check page continuity.
8. Open last part and check final page.
9. Check each part size against sharing limit.
10. Share parts in order.

Acceptance criteria:

- No missing part number
- No missing page range
- Last page of one part is immediately before first page of next part
- Final part ends at selected end page
- Files open without error

## 11. Pause, Stop, and Resume Procedure

### Pause

1. Click Pause after this part.
2. Wait for Paused message.
3. Click Resume to continue.

### Stop

1. Click Stop.
2. Wait for Stopped message.
3. Click Copy resume info.
4. Save next page and next part values.

### Resume later

1. Open the website in Chrome.
2. Upload the same original PDF.
3. Set Page range start to saved next page.
4. Set Start part to saved next part.
5. Keep same target MB unless sharing limit changed.
6. Click Start.
7. Verify first resumed filename continues correctly.

## 12. Phone Operating Standard

For Android phone:

- Use Chrome, not chat in-app browser
- Keep screen awake during long runs
- Connect charger for large files
- Avoid switching apps repeatedly
- Check Downloads folder after completion
- Share from Files app in filename order

For iPhone:

- Use Safari or Chrome
- Check Files app Downloads
- Allow multiple downloads if asked
- Keep browser open

## 13. Capacity Standard

| PDF size | Standard decision |
| --- | --- |
| Up to 500 MB | Phone or laptop |
| 500 MB to 1 GB | Phone possible, laptop preferred |
| 1 GB to 2 GB | Laptop recommended |
| 2 GB to 4 GB | Strong laptop only, attempt with caution |
| Above 4 GB | Use alternative desktop workflow |

The code has no fixed size block. Browser memory is the limiting factor.

## 14. Download Trigger Standard

The app creates each part in memory, wraps it as a Blob, creates a temporary Object URL, and clicks a download anchor automatically.

Operator must:

- Allow multiple downloads
- Keep tab active
- Check Downloads folder
- Use Test download to verify browser behaviour

If only one file downloads, the issue is usually browser permission, not splitting logic.

## 15. GitHub Publishing SOP

1. Create or open GitHub repository.
2. Upload index.html.
3. Upload README.md.
4. Upload assets folder.
5. Upload documentation markdown and PDF files.
6. Commit changes with clear message.
7. Open Settings, then Pages.
8. Select Deploy from a branch.
9. Select main branch and root folder.
10. Save.
11. Open Pages link in Chrome.
12. Test with small PDF.
13. Test download trigger.
14. Share website link.

## 16. Update SOP

When code changes:

1. Keep a backup of previous index.html.
2. Test small PDF first.
3. Test medium PDF.
4. Test pause and resume values.
5. Test log download.
6. Update README if features change.
7. Update CHANGELOG.md.
8. Commit to GitHub.
9. Wait for Pages deployment.
10. Hard refresh browser if old version appears.

## 17. Troubleshooting SOP

| Issue | Action |
| --- | --- |
| PDF not loading | Check file is not encrypted or damaged; try laptop |
| Downloads blocked | Allow multiple downloads; use Test download |
| Browser slow | Close tabs; keep splitter tab in front |
| Browser crash | Resume from next page on stronger device |
| Wrong page range | Stop, correct range, restart from correct page |
| Part above target | Lower target MB or accept image-heavy part |
| Missing part | Check log and Downloads; resume from missing page |
| Old website version | Refresh, clear cache, confirm GitHub Pages deployment |

## 18. Privacy and Security SOP

- Do not upload sensitive PDFs to unknown tools.
- This app processes locally, but users should use the trusted GitHub link.
- Keep original and output files in safe storage.
- Delete temporary copies when no longer needed.
- Do not share confidential parts through public links.

## 19. Records to Maintain

For important jobs, save:

- Original filename
- Original size and total pages
- Target MB
- Page range
- Number of parts
- Downloads log TXT
- Completion time
- Verification result

## 20. Promotion Note for Portfolio or GitHub Profile

PDF Splitter Pro is a browser-based productivity tool created from a real large-PDF sharing problem. It converts huge PDFs into ordered, shareable parts using one-click automation, adaptive size targeting, live progress, resume support, and private local processing. The project demonstrates practical JavaScript, PDF processing with pdf-lib, responsive neumorphism UI design, GitHub Pages deployment, technical documentation, and user-centred problem solving.

## 21. Final Checklist

- PDF loaded correctly
- Defaults or options verified
- Start clicked once
- Multiple downloads allowed
- Tab kept open
- Completed message seen
- Part count matched log
- Page ranges continuous
- Sample pages opened
- Parts shared in order
