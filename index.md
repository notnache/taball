---
title: Privacy Policy — TABAll
description: Privacy Policy for the TABAll Chrome extension
---

# Privacy Policy for TABAll

**Last updated:** July 15, 2026  
**Contact:** [gglobusreport@gmail.com](mailto:gglobusreport@gmail.com)

---

> **Summary:** TABAll does not collect, sell, or transfer your personal data to the developer. Track detection runs locally in your browser. Songsterr is contacted only when you search for or open a tab.

---

## Overview

**TABAll** is a Chrome extension that detects music playing in your browser tabs and helps you open matching guitar tabs on [Songsterr](https://www.songsterr.com).

TABAll is an **unofficial** extension and is **not affiliated with, endorsed by, or sponsored by Songsterr**.

---

## Data collection

This extension **does not collect, sell, or transfer personal data** to the developer or third parties.

We do not use analytics, advertising trackers, or external servers operated by the developer.

---

## Local processing

TABAll reads **now-playing metadata** from tabs that are playing audio in your browser. This may include:

| Data | Purpose |
|------|---------|
| Song title | Show in the popup and search Songsterr |
| Artist name | Show in the popup and search Songsterr |
| Album artwork URL | Display cover art in the popup |
| Page URL / hostname | Show the source site (e.g. YouTube, Spotify) |

This information is processed **locally on your device** to populate the extension popup. It is **not sent** to servers operated by the developer.

Metadata is read from supported sites (such as YouTube, Spotify, and Yandex Music) and from other sites where audio is playing, using scripts injected only into tabs that are currently audible.

---

## Third-party services

When **you** click a track or choose a search result, TABAll may send a **search query** (song title and/or artist) to the **Songsterr public API** at `songsterr.com` to find matching tabs.

If you continue, Songsterr pages open in your browser. Songsterr’s own privacy policy applies to your use of their website.

TABAll does **not** send your browsing history, account credentials, or other personal data to Songsterr beyond the search terms needed to find tabs.

---

## Local storage

The extension uses `chrome.storage.local` to save data **on your device only**:

| Setting | Purpose |
|--------|---------|
| Currently playing tracks | Show the now-playing list in the popup while tabs are audible |
| Songsterr window bounds | Remember the size and position of the Songsterr popup window |

This data stays on your device and is **not transmitted** to the developer.

---

## Permissions

| Permission | Why it is used |
|------------|----------------|
| `tabs` | Detect which tabs are playing audio and read tab URLs |
| `activeTab` | Access the active tab when you use the keyboard shortcut |
| `scripting` | Read now-playing metadata from audible tabs |
| `storage` | Save the local data listed above |
| Host access (`*://*/*`) | Inject metadata reading on audible tabs on any site |
| Host access (`songsterr.com`) | Search Songsterr and open tab pages when you request it |

The extension does **not** read passwords, payment information, or unrelated page content.

---

## Third-party links

The extension includes an optional link to [Buy Me a Coffee](https://www.buymeacoffee.com/antonskladq). If you open it, you leave the extension and that website’s privacy policy applies.

---

## Limited Use

TABAll’s use of information received from Google APIs will adhere to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the **Limited Use** requirements.

---

## Changes

This policy may be updated from time to time. The **Last updated** date at the top of this page will change when it does.

---

## Contact

Questions about this policy: **[gglobusreport@gmail.com](mailto:gglobusreport@gmail.com)**
