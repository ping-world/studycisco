# Security Policy

## Supported Versions

Because **ENARSI Study Hub** is a single-file, client-side web application, only the latest version on the `main` branch receives security fixes.

| Version | Supported |
| ------- | --------- |
| Latest (`main`) | :white_check_mark: |
| Older commits / forks | :x: |

## Security Model & Scope

ENARSI Study Hub is designed as a front-end-only application:

* **No backend or server:** All processing happens locally in your browser.
* **No network requests:** The app makes no API calls, sends no telemetry, and loads no external scripts or CDNs.
* **Untrusted input handling:** Pasted AI responses, Markdown lessons, question banks, and JSON backups are treated as untrusted text and rendered via `textContent` to prevent script execution.

**In-scope vulnerabilities include:**
* Cross-Site Scripting (XSS) or HTML/script injection through the Markdown mini-renderer, question importer, or JSON restore flow.
* DOM manipulation bugs or prototype pollution when parsing imported JSON backups.
* Unintended outbound network requests or data leakage.

**Out of scope:**
* Physical or local access to a device's browser `localStorage`.
* Technical inaccuracies in AI-generated study content or Cisco exam questions (please open a regular Issue for parser or prompt bugs).

## Reporting a Vulnerability

If you discover a security issue, please **do not** open a public GitHub Issue with exploit details.

1. Go to the **Security** tab of this repository and click **Report a vulnerability** (GitHub Private Vulnerability Reporting).
2. Include:
   * A clear description of the issue and where it occurs in `index.html`.
   * Steps to reproduce (including any sample pasted text or JSON payload).
   * Your browser and OS version.

### What to Expect

* **Acknowledgement:** I aim to acknowledge reports within **7 days**.
* **Fix & Disclosure:** If the vulnerability is confirmed, a fix will be pushed to `main` and documented in the commit history or release notes. If a report is declined or out of scope, I will reply with an explanation.
