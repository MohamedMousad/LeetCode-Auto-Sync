# LeetCode Auto-Sync

![Chrome Manifest V3](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?style=flat-square&logo=googlechrome&logoColor=white)
![Encryption](https://img.shields.io/badge/Crypto-Libsodium%20SealedBox-2E7D32?style=flat-square)
![Automation](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

> Zero-backend automation pipeline that keeps your LeetCode session synchronized as an encrypted GitHub Actions secret via a custom **Chrome Manifest V3 Extension**, enabling daily unattended export of accepted submissions to GitHub.

---

## Architecture & Security Model

```mermaid
flowchart LR
    Chrome["Chrome MV3 Service Worker\n(chrome.alarms every 12h + On-Demand Popup)"]
    LC["leetcode.com Cookies\n(LEETCODE_SESSION)"]
    NaCl["Client-Side Encryption\n(TweetNaCl + SealedBox)"]
    GHAPI["GitHub REST API\n/actions/secrets/public-key & PUT secret"]
    GHA["GitHub Actions Cron\n(sync-template.yml)"]
    Repo[("Target Solutions Repo\ne.g. LeetCode-Solutions")]

    LC --> Chrome --> NaCl
    GHAPI -->|"Repo Public Key"| NaCl
    NaCl -->|"Base64 Encrypted Secret"| GHAPI
    GHAPI --> GHA --> Repo
```

### Engineering Highlights
- **Zero-Backend Cryptographic Secret Sync:** Fetches the target repository's GitHub Actions public key (`GET /repos/{owner}/{repo}/actions/secrets/public-key`), encrypts `LEETCODE_SESSION` locally inside the browser service worker using **Libsodium SealedBox (`nacl.min.js` + `sealedbox.js`)**, and uploads only the ciphertext via `PUT /actions/secrets/LEETCODE_COOKIE`.
- **Automated Token Refresh:** Uses Chrome Manifest V3 `chrome.alarms` to refresh the encrypted secret every **12 hours**, plus an interactive popup for manual 1-click syncs.
- **Proven in Production:** Powers [MohamedMousad/LeetCode-Solutions](https://github.com/MohamedMousad/LeetCode-Solutions) (**2,853+ exported solution files**).

---

## Project Structure

```text
LeetCode-Auto-Sync/
├── chrome-extension/
│   ├── manifest.json     # Chrome Manifest V3 permissions (storage, alarms, cookies)
│   ├── background.js     # Service worker: cookie read, SealedBox encryption, GitHub Secrets API
│   ├── popup.html/js     # Configuration UI & manual "Push Cookie Now" trigger
│   ├── nacl.min.js       # TweetNaCl cryptographic primitives
│   ├── nacl-util.min.js  # UTF-8 / Base64 encoding helpers
│   └── sealedbox.js      # Libsodium crypto_box_seal implementation
└── sync-template.yml     # Scheduled GitHub Actions workflow template
```

---

## Setup Instructions

### 1. Repository Workflow Setup
1. Create or open your LeetCode solutions repository.
2. Copy `sync-template.yml` to `.github/workflows/sync.yml` in that repository.

### 2. Chrome Extension Setup
1. Generate a **GitHub Personal Access Token (Classic)** with `repo` and `workflow` scopes.
2. Open `chrome://extensions/` and enable **Developer mode**.
3. Click **Load unpacked** and select the `chrome-extension/` folder.
4. Click the extension icon, enter your GitHub PAT and target repository (`owner/repo`), and click **Save**.
5. While signed in to `leetcode.com`, click **Push Cookie to GitHub Now**.

Your GitHub Action will now export new accepted submissions automatically every day with zero manual cookie updates.
