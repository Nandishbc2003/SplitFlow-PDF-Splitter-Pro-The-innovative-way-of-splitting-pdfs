# PDF Splitter Pro - Features and Technology End to End

## 1. Product Summary

PDF Splitter Pro is a static browser application that splits large PDFs into ordered shareable parts. It runs from one HTML file, uses pdf-lib for PDF processing, triggers downloads automatically, and can be hosted free on GitHub Pages.

## 2. End-to-End User Flow

| Stage | User action | System response |
| --- | --- | --- |
| Open | Open GitHub Pages link in Chrome | Page loads HTML, CSS, JavaScript, pdf-lib CDN |
| Upload | Choose or drop PDF | Browser reads file locally |
| Load | Wait | pdf-lib parses PDF and counts pages |
| Configure | Keep defaults or change options | Estimate updates |
| Start | Click Start once | Automation loop begins |
| Create | No action | Pages copied into new PDF part |
| Check size | No action | Retry smaller if over target |
| Download | Allow multiple downloads if asked | Browser downloads part automatically |
| Monitor | Watch progress and log | Timer, ETA, metrics update |
| Complete | Check Downloads | Parts ready to share |

## 3. Feature Matrix

### Input Features

| Feature | Status | Detail |
| --- | --- | --- |
| PDF file picker | Available | Standard browser file input |
| Drag and drop | Available | Laptop friendly |
| File info display | Available | Name, size, total pages |
| Large file warning | Available | Warns above 1 GB |
| Encrypted or damaged error | Available | Clear loading error |

### Option Features

| Feature | Status | Detail |
| --- | --- | --- |
| Target MB | Available | Default 29 MB |
| MB presets | Available | 20, 25, 29, 39 MB |
| Page range | Available | Start and end page |
| Start part number | Available | Useful for resume |
| Download wait | Available | Default 1 second |
| Estimate | Available | Pages per part and total parts |

### Automation Features

| Feature | Status | Detail |
| --- | --- | --- |
| One-click start | Available | No repeated clicking |
| Auto part creation | Available | Loop until end page |
| Auto download trigger | Available | Blob plus anchor download |
| Adaptive sizing | Available | Learns bytes per page |
| Retry smaller | Available | Up to 2 retries per part |
| Pause | Available | Pauses after current part |
| Resume | Available | Continues same run |
| Stop | Available | Safe stop with resume info |
| Wake Lock | Available where supported | Keeps screen awake |
| Leave warning | Available | Warns before closing during run |

### Progress Features

| Feature | Status | Detail |
| --- | --- | --- |
| Progress bar | Available | Black striped animated bar |
| Percent | Available | Based on pages done |
| Elapsed timer | Available | Excludes paused time |
| ETA | Available | Based on pages per second |
| Parts count | Available | Done and estimated total |
| Pages count | Available | Done and selected range |
| Current part | Available | Part and page |
| Last part size | Available | MB or GB |
| Average time | Available | Per part |
| Downloads log | Available | Filename, range, size, next step |
| Copy resume info | Available | Clipboard with fallback |
| Download log TXT | Available | Record keeping |

### Output Features

| Feature | Status | Detail |
| --- | --- | --- |
| Ordered parts | Available | Page sequence preserved |
| Smart filenames | Available | Part and page range included |
| PDF title metadata | Available | Set from filename |
| Shareable sizes | Available | Based on target MB |

### Design Features

| Feature | Status | Detail |
| --- | --- | --- |
| Black and white theme | Available | Professional utility look |
| Neumorphism | Available | Soft raised and inset shadows |
| Layered layout | Available | Hero, cards, metrics, footer layers |
| Responsive design | Available | Phone and laptop |
| Large touch targets | Available | Mobile friendly buttons |
| Clear step flow | Available | Upload, Options, Start, Progress |

### Documentation Features

| Feature | Status | Detail |
| --- | --- | --- |
| Animated README | Available | SVG banner and workflow |
| SOP | Available | Markdown and PDF |
| Concepts Book | Available | Markdown and PDF |
| User Guide | Available | Markdown and PDF |
| Features and Tech | Available | Markdown and PDF |
| Changelog | Available | Version history |
| License | Available | MIT |

## 4. Technology Stack

| Technology | Version or type | Role |
| --- | --- | --- |
| HTML5 | Standard | Structure and form controls |
| CSS3 | Standard | Neumorphism, responsive layout, animation |
| JavaScript | ES6 | Logic, state, automation |
| pdf-lib | 1.17.1 | PDF load, copy pages, save parts |
| jsDelivr CDN | Public CDN | Serves pdf-lib library |
| File API | Browser API | Reads selected PDF |
| ArrayBuffer | JavaScript | Binary data handling |
| Blob API | Browser API | Creates downloadable part data |
| Object URL API | Browser API | Temporary download link |
| Anchor download | HTML feature | Triggers browser download |
| Wake Lock API | Browser API | Screen awake request |
| Clipboard API | Browser API | Copy resume info |
| Drag and Drop API | Browser API | Drop PDF on laptop |
| GitHub | Platform | Code and documentation hosting |
| GitHub Pages | Static hosting | Public website link |
| SVG | Vector graphics | Animated README visuals |
| Markdown | Documentation | README and guides |
| PDF | Documentation | Printable guides |

## 5. Architecture

```text
User Browser
  |
  |-- index.html
  |     |-- HTML structure
  |     |-- CSS neumorphism design
  |     |-- JavaScript automation
  |
  |-- pdf-lib from CDN
  |
  |-- Local PDF file
  |     |-- ArrayBuffer
  |     |-- Parsed PDF document
  |     |-- Copied pages
  |     |-- Output part bytes
  |     |-- Blob download
  |
  |-- Downloads folder
        |-- Part 01 PDF
        |-- Part 02 PDF
        |-- Part 03 PDF
```

No backend server receives the PDF.

## 6. Download Trigger Technology

Step-by-step:

1. Output PDF is saved as bytes.
2. Bytes are wrapped in a Blob with type application/pdf.
3. Browser creates Object URL for Blob.
4. JavaScript creates anchor element.
5. Anchor href is set to Object URL.
6. Anchor download attribute is set to filename.
7. JavaScript clicks anchor.
8. Chrome starts download.
9. Object URL is revoked after delay.

Browser permission may be required for multiple automatic downloads.

## 7. Adaptive Algorithm

Initial estimate:

```text
estimated bytes per page = source size / total pages x 0.70
pages per part = floor(target bytes / estimated bytes per page)
```

After actual part:

```text
learned bytes per page = actual part size / pages in part
next pages = floor(target bytes / learned bytes per page x 0.97)
```

Over-target retry:

```text
retry pages = floor(current pages x target size / actual size x 0.97)
```

This balances speed, part count, and size safety.

## 8. Capacity and GB Handling

| Size | Expected handling |
| --- | --- |
| Up to 500 MB | Good on phone and laptop |
| 500 MB to 1 GB | Phone possible, laptop safer |
| 1 GB to 2 GB | Laptop recommended |
| 2 GB to 4 GB | Strong laptop attempt only |
| Above 4 GB | Not reliable in browser tab |

Reason: full PDF is loaded into memory and parsed. Output creation adds more memory use.

## 9. Phone Handling

Phone strengths:

- Easy upload from Downloads
- Chrome download manager
- Share directly from Files
- Responsive interface

Phone limits:

- Lower RAM
- Background tab pausing
- Battery and heat
- Multiple download permission
- Storage space

Standard recommendation: use phone for small and medium PDFs, laptop for very large PDFs.

## 10. Security and Privacy Model

| Area | Model |
| --- | --- |
| PDF upload | None by app |
| Server storage | None |
| Account | Not required |
| Tracking | None in code |
| Library load | CDN script |
| Output storage | User Downloads folder |
| Resume data | Shown in log, copied by user |

Users should only use trusted copies of the website for sensitive PDFs.

## 11. Testing Matrix

| Test | Expected result |
| --- | --- |
| Small PDF, default options | One or more parts download |
| Medium PDF, 20 MB target | Parts near target |
| Page range subset | Only selected pages included |
| Start part changed | Filename starts at chosen part |
| Pause and resume | Run pauses after current part and continues |
| Stop | Next page and part shown |
| Copy resume | Text copied or prompt shown |
| Download log | TXT file downloads |
| Test download | Small TXT downloads |
| Phone Chrome | Multiple downloads after Allow |
| Laptop drag drop | PDF loads correctly |
| Encrypted PDF | Clear error shown |

## 12. Deployment Technology

GitHub Pages deployment:

1. Repository contains index.html at root.
2. Pages source is main branch root.
3. GitHub serves static files.
4. User opens HTTPS link.
5. Browser loads pdf-lib from CDN.
6. App runs locally.

The .nojekyll file prevents Jekyll processing issues.

## 13. File Map

| File | Purpose |
| --- | --- |
| index.html | Complete web application |
| README.md | Animated project homepage |
| SOP.md | Operating procedure |
| CONCEPTS-BOOK.md | Concepts and learning book |
| USER-GUIDE.md | End-user instructions |
| FEATURES-AND-TECH.md | Feature and technology map |
| CHANGELOG.md | Version history |
| LICENSE | MIT license |
| assets/banner.svg | Animated README banner |
| assets/workflow.svg | Animated workflow diagram |
| docs/SOP.pdf | Printable SOP |
| docs/Concepts-Book.pdf | Printable concepts book |
| docs/User-Guide.pdf | Printable user guide |
| docs/Features-and-Tech.pdf | Printable feature guide |

## 14. Future Technology Options

| Idea | Benefit | Risk |
| --- | --- | --- |
| Bundle pdf-lib locally | Offline after download | Larger repository |
| Web Worker | Smoother UI | Complex download coordination |
| ZIP output | One package | Memory heavy for large jobs |
| IndexedDB resume | Better recovery | Privacy and complexity |
| Service Worker | Offline app shell | Cache update confusion |
| Custom prefix | Better filenames | Extra option complexity |

Future changes should protect the proven one-click auto download flow.
