# Page Refresher Pro

A Chrome extension that automatically refreshes browser tabs at a custom time interval.

## Features

- Set a custom refresh interval using hours, minutes, and seconds
- Starts refreshing the active tab immediately on click
- Tracks all currently refreshing tabs in the **Active Tabs** panel
- Persists state across popup open/close using `chrome.storage.local`
- Auto-cleans up when a refreshing tab is closed

## Project Structure

```
page-refresher-pro/
├── manifest.json       # Extension manifest (MV3)
├── background.js       # Service worker — manages intervals and tab state
├── content.js          # Popup script — handles UI interactions
├── index.html          # Popup markup
├── index.css           # Popup styles
└── page-refresher-pro.png  # Extension icon
```

## Installation

1. Clone or download this repository.
2. Open Chrome and go to `chrome://extensions/`.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the project folder.
5. The extension icon will appear in the toolbar.

## Usage

1. Navigate to the tab you want to auto-refresh.
2. Click the extension icon to open the popup.
3. Enter the desired interval (hours / minutes / seconds). Default is 5 seconds.
4. Click **Start Refreshing** — the tab reloads immediately and then on every interval.
5. Click **Stop Refreshing** to cancel.
6. Switch to the **Active Tabs** tab to see all tabs currently being refreshed.

## Permissions

| Permission | Reason |
|---|---|
| `tabs` | Query and reload browser tabs |
| `storage` | Persist interval and tab state across popup sessions |

## Tech Stack

- Manifest V3 Chrome Extension API
- Vanilla JavaScript
- HTML / CSS (Inter font via Google Fonts)
