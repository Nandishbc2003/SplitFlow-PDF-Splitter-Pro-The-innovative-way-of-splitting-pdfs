# PDF Splitter Pro - Concepts Book

## Introduction

This concepts book explains what was used to build PDF Splitter Pro and why each concept matters. It is written for learners, reviewers, and future maintainers.

The project looks simple on the surface: upload, start, download parts. Inside, it combines browser file handling, PDF page copying, adaptive sizing, asynchronous automation, download triggering, responsive design, and static hosting.

## Chapter 1 - Client-Side Processing

Client-side processing means the work happens on the user device inside the browser.

In this project:

- The PDF is selected from the device
- JavaScript reads it locally
- pdf-lib processes it in the tab
- Output parts are downloaded from the browser

Benefits:

- Privacy: PDF is not uploaded to a server
- Speed: no upload waiting for huge files
- Cost: no backend server needed
- Simplicity: one static HTML file can run the app

Limitation:

- Device memory and browser limits control maximum practical file size

## Chapter 2 - Static Website

A static website is made of files such as HTML, CSS, JavaScript, images, and documents. It does not need a database or server program.

PDF Splitter Pro is static because:

- index.html contains structure, style, and logic
- GitHub Pages serves the file
- The browser does the processing

Static hosting is ideal for tools that run locally in the browser.

## Chapter 3 - HTML Structure

HTML provides the page structure:

- Header for title and trust message
- Upload section
- Options section
- Start section
- Progress and log section
- Footer with test download

Semantic sections and labels improve clarity and accessibility.

Important HTML elements:

| Element | Use |
| --- | --- |
| input type file | Select PDF |
| input type number | MB, page range, part number, delay |
| button | Start, pause, stop, presets, log tools |
| section | Step-by-step layout |
| div | Cards, metrics, log rows |

## Chapter 4 - CSS Neumorphism

Neumorphism is a design style using soft shadows to make elements look raised or pressed into the surface.

In this project:

- Background is light gray
- Cards are slightly lighter or darker gray
- Dark shadow appears on one side
- White shadow appears on the opposite side
- Inputs look pressed in
- Buttons look raised
- Header and footer are black layers for contrast

Black and white theme benefits:

- Professional appearance
- High contrast
- No colour distraction
- Clear hierarchy
- Works well for utility tools

Layered design means the page has visual depth: black hero, raised cards, inset upload area, raised metrics, inset status, and black footer.

## Chapter 5 - Responsive Design

Responsive design makes the same page work on phone and laptop.

Techniques used:

- Max-width container
- CSS grid for options and metrics
- Media query for small screens
- Large touch-friendly buttons
- 16px input text to reduce mobile zoom issues
- Flexible text wrapping for long filenames

On laptop, options appear in two columns. On phone, they stack into one column.

## Chapter 6 - JavaScript State

State means the current data the app remembers while running.

Important state values:

| State | Meaning |
| --- | --- |
| sourceFile | Selected PDF file |
| sourceDoc | Loaded pdf-lib document |
| totalPages | Total pages in PDF |
| running | Whether automation is active |
| pauseReq | User requested pause |
| stopReq | User requested stop |
| run.currentPage | Next page to process |
| run.currentPart | Next part number |
| run.pagesDone | Pages completed in selected range |
| run.partsDone | Parts downloaded |
| run.learnedBPP | Learned bytes per page |

Good state design prevents confusion during pause, stop, resume, and error handling.

## Chapter 7 - File API and ArrayBuffer

When a user selects a file, the browser gives JavaScript a File object.

The app reads it using:

```javascript
const buffer = await file.arrayBuffer();
```

ArrayBuffer is raw binary data in memory. PDF files are binary, so the app needs bytes, not normal text.

Concept flow:

```text
File object -> ArrayBuffer -> pdf-lib document -> page copying
```

## Chapter 8 - PDF Structure Basics

A PDF is not just images or text. It contains pages, fonts, images, metadata, cross-reference data, and internal objects.

Important idea: splitting by pages is safer than cutting the file bytes manually. The app must create valid new PDFs containing selected pages.

That is why a PDF library is required.

## Chapter 9 - pdf-lib

pdf-lib is a JavaScript library for creating and modifying PDFs.

Used features:

| pdf-lib feature | Use in project |
| --- | --- |
| PDFDocument.load | Load source PDF |
| getPageCount | Count total pages |
| PDFDocument.create | Create output part |
| copyPages | Copy selected pages |
| addPage | Add copied pages to output |
| setTitle | Set output PDF title |
| save | Convert output PDF to bytes |

The library is loaded from CDN:

```html
<script src="https://cdn.jsdelivr.net/npm/pdf-lib@1.17.1/dist/pdf-lib.min.js"></script>
```

CDN means Content Delivery Network. It serves the library file quickly.

## Chapter 10 - Page Indexing

Humans count pages from 1. Programming arrays usually count from 0.

Example:

| Human page | PDF index |
| ---: | ---: |
| 1 | 0 |
| 2 | 1 |
| 195 | 194 |
| 2133 | 2132 |

The app converts start page to index by subtracting 1. This prevents missing or repeating pages.

## Chapter 11 - Adaptive Size Targeting

The app cannot know exact output size before creating a part because pages have different images, fonts, and compression.

First estimate:

```text
source average bytes per page x 0.70
```

Why 0.70? Output parts often become smaller than source average because shared resources and structure change after copying pages. The factor is a practical starting estimate.

After each part:

```text
learned bytes per page = actual part size / pages in part
```

Next part page count:

```text
floor(target bytes / learned bytes per page x 0.97)
```

The 0.97 safety factor reduces the chance of going over target.

## Chapter 12 - Retry Smaller Logic

If a created part is more than 2 percent above target and it has more than one page, the app retries with fewer pages.

Retry formula:

```text
new page count = floor(old count x target size / actual size x 0.97)
```

This is feedback control: measure output, adjust input, try again.

Maximum retries are limited to avoid infinite loops.

## Chapter 13 - Async and Await

PDF loading, page copying, and saving take time. JavaScript uses asynchronous operations so the page can update status and progress.

Key idea:

```javascript
const copied = await out.copyPages(sourceDoc, indices);
```

Await means wait for this operation to finish before continuing, without freezing the whole browser in a simple blocking way.

Sleep delays are also asynchronous:

```javascript
await sleep(1000);
```

This gives Chrome time to register each download.

## Chapter 14 - Automation Loop

The main loop continues while pages remain:

```text
while current page <= end page:
  create part
  trigger download
  update log
  move current page forward
  wait short delay
```

This loop is the heart of one-click automation.

Safety exits:

- Stop requested
- Error occurs
- Selected end page reached

## Chapter 15 - Blob

A Blob is a browser object representing raw data as a file-like object.

Output PDF bytes become a Blob:

```javascript
new Blob([bytes], {type:"application/pdf"})
```

The Blob is not yet a downloaded file. It is data prepared for download.

## Chapter 16 - Object URL

Object URL creates a temporary browser link for a Blob:

```javascript
const url = URL.createObjectURL(blob);
```

This URL points to memory data in the tab. After download starts, the app revokes the URL later to free memory:

```javascript
URL.revokeObjectURL(url);
```

Revoking too early can break download, so the app waits 15 seconds.

## Chapter 17 - Download Trigger

Browsers download files when a link with download attribute is clicked.

The app creates a hidden anchor:

```javascript
const a = document.createElement("a");
a.href = url;
a.download = filename;
a.click();
```

This is how HTML triggers download automatically.

Important browser rule: multiple automatic downloads may need user permission. Chrome may ask Allow.

## Chapter 18 - Filename Design

Good filenames prevent confusion.

Pattern:

```text
base_Part_01_Pages_0001_to_0194.pdf
```

Benefits:

- Sorts correctly
- Shows part order
- Shows page range
- Helps detect missing parts
- Helps resume manually

Zero padding is important. Part 02 sorts before Part 10.

## Chapter 19 - Progress, Timer, and ETA

Progress percent:

```text
pages done / selected range pages x 100
```

Elapsed time excludes paused time by tracking active segments.

ETA estimate:

```text
remaining pages / pages completed per second
```

ETA becomes more accurate after a few parts.

## Chapter 20 - Pause, Resume, and Stop State Machine

The app behaves like a small state machine:

| State | Meaning |
| --- | --- |
| Idle | Waiting for upload or start |
| Loaded | PDF ready |
| Running | Creating and downloading parts |
| Pause requested | Will pause after current part |
| Paused | Waiting for resume |
| Stopped | Run ended by user |
| Completed | All selected pages done |
| Error | Run stopped due to problem |

Clear states prevent double-start and confusing button behaviour.

## Chapter 21 - Wake Lock API

Wake Lock asks the device to keep screen awake during long work.

It is useful on phones, but support varies and browser may release it when tab is hidden.

The app requests wake lock at start and releases it at finish, pause, or error.

## Chapter 22 - Drag and Drop

Drag and drop uses browser events:

- dragenter
- dragover
- dragleave
- drop

The app prevents default browser behaviour, highlights the upload box, reads dropped file, and sends it to the same handleFile function used by file picker.

Reusing one function avoids duplicate logic.

## Chapter 23 - Clipboard Resume Info

Clipboard API copies resume text:

```text
Page range start = 195, Start part = 2, Target MB = 29
```

If clipboard permission fails, the app shows a prompt fallback.

## Chapter 24 - Validation

Validation checks user input before running:

- Target MB above 0
- Delay between 0 and 30 seconds
- Page range inside total pages
- Start page not after end page
- Start part at least 1

Validation prevents invalid loops and confusing errors.

## Chapter 25 - Error Handling

Try and catch blocks protect loading and splitting.

Examples:

- Encrypted PDF
- Damaged PDF
- Browser memory failure
- Library not loaded

Good error messages tell the user next page and next part so work is not lost.

## Chapter 26 - Memory Limits and GB Capacity

The app loads the full PDF into browser memory. Memory use includes:

- Source file bytes
- Parsed PDF objects
- Copied page objects
- Output PDF bytes
- Blob for download

Therefore a 4 GB PDF may need much more than 4 GB RAM during processing. This is why phone handling is limited and laptop is recommended for very large files.

No code limit is not the same as guaranteed device capacity.

## Chapter 27 - GitHub and GitHub Pages

GitHub stores code and documentation. GitHub Pages hosts static websites from a repository.

Benefits:

- Free hosting
- Version history
- Easy sharing link
- README displays project documentation
- Others can learn from code

The repository should contain index.html at root for simple Pages deployment.

## Chapter 28 - Animated README

README animation uses SVG files.

SVG can contain animation elements such as:

- animate for changing values
- animateTransform for movement
- animateMotion for moving along a path

The banner animates progress bar and part cards. The workflow animates dashed line and moving dot.

This makes the GitHub page attractive without heavy video files.

## Chapter 29 - Documentation Concepts

Professional projects need more than code.

Documents in this project:

| Document | Purpose |
| --- | --- |
| README | First impression, quick start, features, deployment |
| SOP | Repeatable operating procedure |
| Concepts Book | Learning and maintenance knowledge |
| User Guide | Simple instructions for end users |
| Features and Tech | End-to-end capability and technology map |
| PDF guides | Printable and shareable versions |

## Chapter 30 - Future Concepts

Possible future improvements:

- Web Worker for background processing
- Streaming PDF handling for larger files
- Bundled pdf-lib for offline use
- ZIP output using JSZip
- IndexedDB resume state
- Service Worker for offline app shell
- Custom filename prefix
- Multi-language interface

Each future feature must be tested carefully so one-click download reliability is not broken.

## Concept Summary Table

| Concept | Where used |
| --- | --- |
| HTML5 | Page structure |
| CSS neumorphism | Black and white layered design |
| Responsive grid | Phone and laptop layout |
| JavaScript state | Run control |
| File API | PDF selection |
| ArrayBuffer | Binary PDF data |
| pdf-lib | Page copying and saving |
| Adaptive algorithm | Target MB control |
| Blob | Downloadable part data |
| Object URL | Temporary download link |
| Anchor download | Automatic download trigger |
| Wake Lock | Keep screen awake |
| Clipboard API | Copy resume info |
| GitHub Pages | Hosting |
| SVG animation | README banner and workflow |
| Markdown and PDF | Documentation |
