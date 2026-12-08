# Nexora Cloud (Web)

Nexora Cloud is a unified multi-cloud file explorer and archive workspace built with **React 19, TypeScript, Vite, and Tailwind CSS v4**. It preserves the core features and business logic of the original Nexora Cloud client in a modern browser-first web application.

## Features

- **Unified Multi-Cloud Explorer & Gallery**: Browse, search, filter, sort, and batch-manage files across Telegram TDLib Cloud, Google Drive, Google Photos, GitHub Repositories, and Local Browser Storage (IndexedDB).
- **Immersive Viewer & Inline Editor**: Full-screen preview with zoomable images, HTML5 audio/video playback, PDF rendering, inline code/text editing, sibling filmstrip, offline session caching, and Web Share support.
- **Encrypted `.nexora` Backups**: Client-side PBKDF2-SHA256 + AES-256-GCM encrypted backup export/import with summary inspection and optional credential protection.
- **Duplicate Detection & Storage Analytics**: Detect duplicates via SHA-256 hash, name + size, cross-cloud overlap, or similar media, plus storage breakdown by provider, category, extension, and period.
- **Integrations**:
  - **Telegram App Configuration & Login Flow**: Factory client defaults (`TelegramAppConfiguration`), phone/OTP/2FA/registration steps, QR login (`qrcode`), proxy settings, and storage channel management.
  - **GitHub Repository Storage**: Browse trees, verify access, list/create repositories, and upload or sync local files via the GitHub Contents REST API.
  - **Nexora Link Bridge & Self-Hosted Backend**: PKCE OAuth bridge testing (`/health`, `/api/info`), Google Drive & Google Photos Picker API integration, Telegram Bot API proxy tester, and Backend QR device pairing & catalog sync.
- **Transfer Queue, Trash & Activity Logs**: Pause/resume/cancel/retry transfers, soft-delete to Trash with restore or permanent purge, and filterable activity history with UTF-8 BOM CSV export.

## Development

```bash
npm install
npm run dev
```

Runs on `http://0.0.0.0:3000`.

## Build & Lint

```bash
npm run build
npm run lint
```

## UI refinement (Capacitor retained)

The refined UI keeps the existing React + Vite application and the Capacitor Android container. It does **not** convert the project to a native Compose application or replace the WebView.

UI refinements include:
- A more consistent Liquid Glass surface treatment, tuned for lower blur cost on Android WebView.
- Improved app shell sizing with dynamic viewport units and Android safe-area handling.
- More consistent desktop sidebar, top bar, mobile floating navigation, form controls, tables, focus states, and card elevations.
- Reduced image entrance effects and lighter native-only background treatment to avoid unnecessary GPU work on mid-range devices.
- A runtime platform marker (`web` / `android`) so native-only styling can be applied without changing the app's business logic.

## Capacitor Android build

The existing Capacitor setup is retained:

```bash
npm ci
npm run build
npx cap sync android
cd android
./gradlew assembleRelease
```

The Android shell still uses `com.nexoracloud.app`, the `MainActivity extends BridgeActivity` entry point, and the existing Nexora TDLib, device, cloud HTTP, and foreground transfer implementations. Keep the existing Android project and custom plugins when making future UI changes.
