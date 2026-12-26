<p align="center">
  <img src="assets/banner.svg" alt="PDF Splitter Pro animated banner" width="100%">
</p>

<h1 align="center">PDF Splitter Pro</h1>

<p align="center">
  <strong>Split huge PDFs into shareable parts with one click.</strong><br>
  Ordered pages. Auto downloads. Private local processing. No upload server.
</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-111111?style=for-the-badge&logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-Neumorphism-333333?style=for-the-badge&logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-ES6-111111?style=for-the-badge&logo=javascript&logoColor=white">
  <img alt="pdf-lib" src="https://img.shields.io/badge/pdf--lib-1.17.1-333333?style=for-the-badge">
  <img alt="GitHub Pages" src="https://img.shields.io/badge/GitHub%20Pages-Ready-111111?style=for-the-badge&logo=github&logoColor=white">
  <img alt="Privacy" src="https://img.shields.io/badge/Privacy-Local%20Processing-333333?style=for-the-badge">
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> ·
  <a href="#phone-guide">Phone Guide</a> ·
  <a href="#download-trigger-and-open-guide">Downloads</a> ·
  <a href="#how-large-a-pdf-can-it-handle">Capacity</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="#project-story">Project Story</a>
</p>

---

## Why this project exists

Large PDFs are hard to share. Chat apps, email, forms, and learning platforms often reject files that are too large. Splitting manually page by page is slow, confusing, and easy to get wrong.

**PDF Splitter Pro solves that problem in the browser:**

- Upload one large PDF
- Keep the defaults or change target MB and page range
- Click **Start** once
- Every part downloads automatically in page order
- Share the parts easily, one by one

No account. No server upload. No complicated desktop software.

<p align="center">
  <img src="assets/workflow.svg" alt="Animated workflow: Upload, Options, Start, Downloads, Share" width="100%">
</p>

## Highlights

| Highlight | What it means |
| --- | --- |
| One-click automation | Start once and parts keep downloading until the selected range is complete |
| Ordered output | Pages stay in sequence with clear part numbers and page ranges in filenames |
| Smart size targeting | The app learns real bytes per page from created parts and adjusts the next part |
| Editable defaults | Target MB, page range, start part, and download wait can all be changed |
| Live progress | Progress bar, elapsed time, ETA, pages done, parts done, last size, average time |
| Resume support | Log shows next page and next part; copy resume info or download the log |
| Private by design | The PDF is processed locally in the browser and is not uploaded |
| Phone friendly | Responsive black and white neumorphism layered interface |
| GitHub Pages ready | One `index.html` file can be hosted as a static website |

## Quick Start

### Use it on phone or laptop

1. Open the hosted website link in **Chrome**.
2. Tap **Choose file** and select the PDF.
3. Keep defaults or change options.
4. Click **Start splitting and auto download**.
5. If Chrome asks to allow multiple downloads, tap **Allow**.
6. Keep the tab open until it says **Completed**.
7. Open the **Downloads** folder and check the parts.

### Default options

| Option | Default | Can change? |
| --- | ---: | --- |
| Target size per part | 29 MB | Yes |
| Page range start | 1 | Yes |
| Page range end | Last page | Yes |
| Start part number | 1 | Yes |
| Wait between downloads | 1 second | Yes |

### Example output names

```text
mcom_question_papers_Part_01_Pages_0001_to_0194.pdf
mcom_question_papers_Part_02_Pages_0195_to_0388.pdf
mcom_question_papers_Part_03_Pages_0389_to_0582.pdf
```

The exact page counts change automatically based on real part sizes.

## Phone Guide

### Android Chrome, recommended

1. Open the GitHub Pages link in **Chrome**, not inside a chat app browser.
2. Make sure enough free storage is available for all output parts.
3. Upload the PDF from **Downloads**, **Documents**, or Drive picker.
4. Keep the Chrome tab in front while splitting.
5. Tap **Allow** for multiple downloads.
6. Watch the log after each part.
7. When complete, open **Files > Downloads** and sort by name.
8. Share parts in order.

### iPhone Safari

1. Open the website in Safari.
2. Upload the PDF from Files.
3. Start splitting.
4. Downloads are saved to the **Files** app, usually in Downloads.
5. If Safari asks about multiple downloads, allow it.
6. Keep Safari open until complete.

> Phone browsers have limited memory. Very large PDFs may need laptop Chrome.

## Download Trigger and Open Guide

This app triggers downloads from the browser itself. Each finished part becomes a temporary browser file object, then the page clicks a download link automatically.

### If downloads do not start

- Open the site in real **Chrome**, not an in-app browser.
- Tap **Test download** at the bottom of the page.
- Check the Downloads folder.
- If Chrome shows a multiple-download permission prompt, tap **Allow**.
- In Chrome site settings, allow automatic downloads for the site.
- Keep the tab open and in front.

### If the HTML file opens as text

Do not open `index.html` from a file manager or chat preview. Host it on GitHub Pages and open the website link in Chrome. That is the correct way to use it on a phone.

### How to open downloaded parts

- Android: **Files > Downloads**, tap the PDF part.
- iPhone: **Files > Downloads**, tap the PDF part.
- Laptop: browser Downloads list or Downloads folder.
- Sort by filename to see Part 01, Part 02, Part 03 in order.

## How Large a PDF Can It Handle?

There is no artificial file-size limit in the code. The real limit is browser memory because the PDF is loaded locally and parsed in the tab.

| PDF size | Phone Chrome | Laptop Chrome | Recommendation |
| --- | --- | --- | --- |
| Up to 500 MB | Usually good | Very good | Safe starting range |
| 500 MB to 1 GB | Possible | Good | Keep tab in front, free storage ready |
| 1 GB to 2 GB | Risky | Recommended | Use laptop if possible |
| 2 GB to 4 GB | Not recommended | Attempt only with strong laptop | 16 GB RAM, 64-bit Chrome, close other tabs |
| Above 4 GB | Not recommended | May fail | Split source first with desktop tools or use a stronger workflow |

Why memory matters: the browser holds the source file data, parsed PDF structure, copied pages, and the current output part. Memory use can be several times the PDF size.

## Features End to End

### Input

- PDF file picker
- Drag and drop on laptop
- File name, size, and total pages display
- Large-file warning
- Damaged or encrypted PDF error message

### Options

- Target MB presets: 20, 25, 29, 39 MB
- Custom target MB
- Custom page range
- Custom start part number
- Custom wait between downloads
- Estimated pages per part and total parts

### Automation

- One-click start
- Automatic part creation
- Automatic download trigger for every part
- Adaptive page-count learning
- Retry smaller when a part is over target
- Pause after current part
- Resume
- Stop safely
- Wake Lock request where supported
- Leave-page warning while running

### Progress and records

- Animated progress bar
- Percent complete
- Elapsed timer
- ETA
- Parts downloaded
- Pages done
- Current part and page
- Last part size
- Average time per part
- Downloads log with next page and next part
- Copy resume info
- Download log as TXT

### Output

- Ordered PDF parts
- Clear filenames with part and page range
- PDF title metadata set from filename
- Shareable part sizes based on target MB

## How It Works

```mermaid
flowchart TD
    A[User selects PDF] --> B[Browser reads file as ArrayBuffer]
    B --> C[pdf-lib loads PDF locally]
    C --> D[App reads total pages]
    D --> E[User keeps defaults or changes MB and page range]
    E --> F[Click Start once]
    F --> G[Estimate pages for next part]
    G --> H[Copy selected pages into new PDF]
    H --> I[Save part as bytes]
    I --> J{Over target?}
    J -->|Yes| K[Retry with fewer pages]
    K --> H
    J -->|No| L[Create Blob and trigger download]
    L --> M[Update log, timer, ETA, next page]
    M --> N{More pages?}
    N -->|Yes| G
    N -->|No| O[Completed]
```

## Technology Used

| Layer | Technology | Purpose |
| --- | --- | --- |
| Structure | HTML5 | Upload, options, progress, log sections |
| Design | CSS3 neumorphism | Black and white layered soft-shadow interface |
| Logic | JavaScript ES6 | State, automation, timers, validation, downloads |
| PDF engine | pdf-lib 1.17.1 via CDN | Load PDF, copy pages, save new PDF parts |
| File reading | File API and ArrayBuffer | Read selected PDF locally |
| Download | Blob and Object URL | Turn part bytes into a downloadable file |
| Download trigger | Anchor element with download attribute | Start browser download automatically |
| Screen awake | Wake Lock API | Reduce screen sleep during long runs where supported |
| Resume help | Clipboard API | Copy next page and next part |
| Hosting | GitHub Pages | Free static website hosting |
| Documentation | Markdown, SVG, PDF | Animated README and printable guides |

## Privacy and Safety

- The selected PDF is not uploaded to a server by this app.
- Splitting happens in the browser tab.
- The only network load is the pdf-lib library from CDN and the hosted page itself.
- Do not use unknown modified copies for sensitive PDFs.
- Keep original PDF backup until all parts are verified.

## Deploy on GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html`, `README.md`, `assets`, and documentation files.
3. Open **Settings > Pages**.
4. Choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`.
6. Save and wait for the Pages link.
7. Open the link in Chrome and test with a small PDF first.

## Documentation

| Document | Markdown | PDF |
| --- | --- | --- |
| Standard Operating Procedure | [SOP.md](SOP.md) | [docs/SOP.pdf](docs/SOP.pdf) |
| Concepts Book | [CONCEPTS-BOOK.md](CONCEPTS-BOOK.md) | [docs/Concepts-Book.pdf](docs/Concepts-Book.pdf) |
| User Guide | [USER-GUIDE.md](USER-GUIDE.md) | [docs/User-Guide.pdf](docs/User-Guide.pdf) |
| Features and Technology | [FEATURES-AND-TECH.md](FEATURES-AND-TECH.md) | [docs/Features-and-Tech.pdf](docs/Features-and-Tech.pdf) |

## Repository Structure

```text
pdf-splitter-pro/
  index.html
  README.md
  SOP.md
  CONCEPTS-BOOK.md
  USER-GUIDE.md
  FEATURES-AND-TECH.md
  CHANGELOG.md
  LICENSE
  .nojekyll
  assets/
    banner.svg
    workflow.svg
  docs/
    SOP.pdf
    Concepts-Book.pdf
    User-Guide.pdf
    Features-and-Tech.pdf
```

## Project Story

This project was created from a real sharing problem: a very large question-paper PDF with thousands of pages needed to become small, ordered, shareable parts. Manual splitting was too slow. Existing upload tools raised privacy, size, and download-control concerns. Mobile use made the problem harder because downloads must trigger correctly in Chrome and the interface must stay simple.

The creator tested the workflow step by step, checked part sizes, verified page order, demanded one-click automation, improved the interface, moved the code to GitHub, and turned the working tool into a documented product with SOP, concepts book, user guide, and feature guide.

That is the strength of this project: it is not a demo made only for show. It was shaped by real use, real file size pressure, real phone download behaviour, and real sharing needs.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Start button disabled | Upload PDF and wait for loaded message |
| Only first part downloads | Allow multiple downloads in Chrome |
| Nothing downloads | Use Test download, open in Chrome, check site settings |
| Page becomes slow | Keep tab in front, close other tabs, use laptop for huge files |
| Browser crashes | File may exceed memory; resume from next page on laptop |
| Part is above target | A single page or image-heavy pages can exceed target; lower target or accept that part |
| PDF will not load | File may be encrypted, damaged, or too large for memory |
| HTML opens as code | Host on GitHub Pages and open website link |

## FAQ

### Does it upload my PDF?

No. The app processes the PDF locally in your browser.

### Why is internet needed?

The page loads pdf-lib from a CDN. After the page and library load, splitting is local.

### Can I resume after stopping?

Yes. Note next page and next part from the log, or use Copy resume info. Upload the same PDF and set page range start and start part.

### Can I change part size?

Yes. Change target MB before starting. Presets are provided.

### Can I split only some pages?

Yes. Change page range start and end.

### Why 29 MB default?

It is safely below many 30 MB sharing limits while keeping part count low.

## Roadmap Ideas

- Optional ZIP output for smaller jobs
- Custom filename prefix
- Dark mode toggle while keeping black and white theme
- Offline library bundling option
- Part size chart
- Multi-language guide

## Contributing

Issues and improvements are welcome. Please test changes with small, medium, and large PDFs, and check downloads in Chrome on phone and laptop.

## Maintainer

Created and maintained by: **Add your name here**  
GitHub: **Add your GitHub profile link here**  
Live demo: **Add your GitHub Pages link here**

## License

MIT License. See [LICENSE](LICENSE).

---

<p align="center">
  <strong>Upload. Start. Auto download. Share.</strong>
</p>
