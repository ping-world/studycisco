# ENARSI Study Hub

A single-file, front-end-only web application built for studying the **Cisco CCNP Enterprise ENARSI (300-410)** certification.

Instead of requiring API keys, servers, or paid API billing, ENARSI Study Hub uses a **copy-and-paste workflow** with your existing AI chat (such as Gemini Pro). The app generates tightly structured, blueprint-aligned study prompts, then parses, validates, stores, and grades the returned lessons, practice questions, and flashcards locally in your browser using deterministic JavaScript.

---

## Key Features

* **Zero Network Requests & Zero Dependencies:** Single self-contained HTML file with inline CSS and JavaScript. No external CDNs, no frameworks, no tracking, and no API calls.
* **Complete 26-Topic ENARSI Curriculum:** Covers all four official exam domains with search, subtopic selection, status tracking (`Not started`, `In progress`, `Done`), and a Recommended Study Order toggle.
* **Structured Study Prompt Builders:** Generate tailored prompts for *Explain it*, *Worked example*, *Quiz me*, *Practice configuration*, *Troubleshooting*, *Quick revision*, *More questions*, *Evaluate my answer*, and *Follow-up*—calibrated by learner level (*Complete beginner*, *Some background*, *Exam prep*) and verification depth (*Standard*, *Thorough*).
* **Deterministic Question & Flashcard Importer:** Automatically extracts machine-readable `QUIZ_START`/`QUIZ_END` and `FLASH_START`/`FLASH_END` blocks from pasted responses, validates structure and answer keys, skips duplicates, flags line-numbered formatting issues, and builds format-fix prompts when needed.
* **Safe Offline Lesson Library:** Renders saved lessons using a strict `textContent`-only Markdown mini-renderer (never executes pasted HTML or scripts). Supports searchable full-text filtering, editable personal notes, and three status badges (*Understood*, *Cross-checked in a new chat*, *Checked against Cisco documentation*).
* **Offline Quiz & Flashcard Engine:**
  * Exam-weighted (35% / 20% / 20% / 25%), equal-random, or weak-topic question selection.
  * Difficulty filtering, cross-checked-only filter, single-answer and choose-two support, optional 90-second/question countdown timer, and instant or end-of-quiz feedback.
  * Weighted flashcards that surface missed cards more frequently.
* **Independent Second-Chat Cross-Checking:** Generate review prompts for saved lessons or up to 15 unverified questions to run in a fresh chat session, then apply `OK@@`, `DELETE@@`, and `REPLACES@@` review outputs directly to your question bank.
* **Progress Analytics & Full Backup/Restore:** Domain progress bars, per-topic accuracy and evaluation score tracking, automatic Review list for weak topics, 7-day backup reminders, and full versioned JSON export/import (Merge or Replace).
* **Mobile-First Design:** Responsive layout with Light/Dark themes, large tap targets, and bottom navigation tailored for iPhone, tablet, and desktop.

---

## Curriculum Coverage

| Domain | Exam Weight | Topics |
| :--- | :---: | :--- |
| **1. Layer 3 Technologies** | 35% | BGP, EIGRP, OSPFv2/v3, Administrative Distance, Route Maps & Routing Policies, Redistribution, Loop Prevention, Route Summarisation, Policy-Based Routing (PBR), VRF-Lite, BFD |
| **2. VPN Technologies** | 20% | MPLS & LDP, MPLS Layer 3 VPN, DMVPN |
| **3. Infrastructure Security** | 20% | AAA, Access Control Lists (ACLs), uRPF, Control Plane Policing (CoPP), IPv6 First-Hop Security |
| **4. Infrastructure Services** | 25% | Device Management, SNMP, Logging & Debugging, DHCPv4/v6, IP SLA & Object Tracking, NetFlow, Cisco Catalyst Center Assurance *(supplementary)* |

---

## How It Works

1. **Pick a topic** in the **Study** tab, choose your learner level and verification depth, and tap a study action (e.g., *Explain it* or *Troubleshooting*).
2. **Copy the generated prompt** and paste it into your Gemini Pro chat (Pro or Thinking model recommended).
3. **Paste the full response** back into the app and tap **Save to library**. Lessons are stored in the **Library** tab, and any embedded practice questions and flashcards are validated and imported into the **Practice** tab.
4. **Cross-check independently** by generating a cross-check prompt and running it in a brand-new chat session to catch technical errors or bad answer keys.
5. **Drill offline** using the **Practice** tab's quizzes and flashcards, and track weak areas in the **Progress** tab.

---

## Running Locally or Deploying on GitHub Pages

### Local Use
1. Download `index.html` (or `enarsi-study-hub.html`).
2. Open it directly in any modern browser (Safari, Chrome, Firefox, Edge).

### GitHub Pages (Recommended for iPhone / Cross-Device Access)
1. Rename the HTML file to `index.html` in the root of your repository.
2. Go to **Settings → Pages** in your GitHub repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Open the published URL on your iPhone in Safari and tap **Share → Add to Home Screen** for an app-like experience.

---

## Storage, Privacy & Backups

* All data stays on your device inside browser `localStorage` (with an automatic in-memory fallback if storage is blocked).
* Because browser storage is tied to a specific device and domain, use **Progress → Export library** regularly and paste the JSON backup into your Notes app or cloud drive.

---

## Disclaimer

This project is an independent study tool and is **not** affiliated with, endorsed by, or sponsored by Cisco Systems, Inc. Generated questions are AI-assisted practice material and are not real Cisco exam questions. Always verify critical protocol behaviours, defaults, and command syntax against official Cisco documentation.

## License

MIT License — feel free to fork, modify, and adapt for your own studies.
