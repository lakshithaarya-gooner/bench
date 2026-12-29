Bench
A calm, local-first workspace for makers. Plan projects, keep track of components, map ESP32 GPIO assignments, and capture the lessons learned while building.
Bench is a small, dependency-free web app designed to work well on phones and desktops. It can be hosted as a static site (including GitHub Pages), or opened locally in a browser.
Current release: 1.0.0 — MVP
�
Bench is also designed for smaller screens:
�
What it does
Project tracker — create, edit, search, filter and remove projects; track Planning, Building and Completed status, with an optional budget per build.
Parts inventory — record component category, quantity, unit, storage location and unit cost; link quantities to a project and calculate an allocated parts-cost estimate; search stock and export it as CSV.
ESP32 pin planner — record one assignment per GPIO, see assignments on a board-style reference map, and get reminders about input-only and boot-sensitive pins.
Build journal — connect notes to projects, date entries, save code/configuration and test results, attach compressed photos, and search a chronological build record.
AI handoff brief — generate a structured project prompt from the selected build, linked parts, GPIO assignments and recent notes. It does not call an AI service or need an API key; copy the brief into the AI model you choose.
Portable backups — export the whole workspace (including attached photos) to JSON and restore it later.
Local-first storage — records stay in the browser's local storage. There is no account, tracking, analytics or Bench backend.
Responsive interface — designed for small screens as well as desktop browsers.
Installable app shell — on supported browsers, Bench can be installed and its app shell is cached for return visits without a connection.
Run it
No build step, package installation or API key is required.
Option A — open locally
Download or clone the repository and open index.html in a modern browser.
Some browsers restrict parts of local-file behaviour. For the most consistent experience, use a small local static server (this also enables service-worker testing on localhost):
python -m http.server 8000
Then open http://localhost:8000 in your browser from the project directory.
Option B — publish with GitHub Pages
Create a public repository named maker-bench (or another name you prefer).
Add the contents of this folder to the repository root.
In GitHub, open Settings → Pages.
Under the build and deployment settings, choose Deploy from a branch, select main and / (root), then save.
Open the Pages URL shown by GitHub.
The app is static and does not require a server-side runtime.
First launch
The first launch includes a small starter workspace so the interface is not empty. It contains example projects, parts, GPIO assignments and journal entries. These are sample records, not real usage statistics. Edit or delete them, or use Settings & backup → Reset all data to restore the starter workspace.
Data and privacy
Bench stores workspace data in the browser's localStorage under the key bench.workspace.v1, including compressed journal photos. The app does not send project notes, inventory, photos, or pin assignments to a server. There are no analytics, remote fonts, accounts or data APIs. On supported HTTPS hosts, a service worker caches the static app shell after the first visit so it can reopen offline; that only fetches the app files from the same host. Backups are ordinary JSON files; CSV exports contain the inventory table.
Because data is stored in the browser, clearing browser site data can remove your workspace. Use Settings & backup → Download backup regularly, especially before moving to another device or browser. A backup file may contain personal project notes, code and attached photos, so store and share it carefully. Browser storage is limited; photos are resized and compressed (normally under about 520 KB each) to reduce storage use.
ESP32 pin planner notes
The pin planner is an organisational aid, not an electrical design checker. Its reference board drawing is illustrative and does not guarantee that every ESP32 development board exposes the same pins. In particular:
GPIO 34–39 on the classic ESP32 are input-only.
GPIO 0, 2, 5, 12 and 15 are shown as boot-sensitive pins in this starter reference.
GPIO 6–11 are omitted from the assignment list because they are commonly connected to onboard SPI flash on ESP32-WROOM development boards.
Board variants differ. Always confirm the exact module and development-board schematic/datasheet before wiring. Bench does not validate voltage levels, current limits, pull-ups, peripheral conflicts, or physical pin placement.
Project structure
maker-bench/
├── assets/
│   ├── bench-mark.svg
│   ├── desktop-preview.png
│   └── mobile-preview.png
├── docs/
│   ├── ROADMAP.md
│   └── DATA_FORMAT.md
├── index.html
├── manifest.webmanifest
├── service-worker.js
├── package.json
├── app.js
├── styles.css
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
└── README.md
Development
Bench uses plain HTML, CSS and JavaScript. Keep it dependency-free unless a new dependency has a clear, documented benefit. Before opening a pull request, run the checks below:
npm run check
python -m http.server 8000
Then test the app manually in a desktop browser and a narrow mobile viewport. Check project budgets, part allocations, GPIO assignments, journal photos/code/test records, search/filtering, CSV export and JSON backup/restore.
Roadmap
See docs/ROADMAP.md for the next planned improvements and current limitations.
Contributing
Bug reports, accessibility improvements, documentation fixes and small focused features are welcome. See CONTRIBUTING.md.
License
Bench is released under the MIT License.
