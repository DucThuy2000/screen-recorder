# Pro Screen Recorder (Next.js)

A production‑minded, client‑first screen/camera **capture & recording** app built with **Next.js**.  
Focus: **tab/window/screen capture**, **mic mix**, **optional webcam overlay**, **chunked recording**, **resilient storage**, and **long‑duration reliability**.

> This README is designed for a **solo developer** workflow. It avoids code listings for capture logic and focuses on structure, checklists, and decisions. You can paste this file at your repo root as `README.md`.

---

## TL;DR

- **Stack:** Next.js (App Router) + React (Client Components), no backend required initially.
- **MVP goals:** screen capture, chunked recording, write to disk safely, thumbnails/chapters, quality profiles, privacy‑friendly UX.
- **Local dev:** `localhost` counts as a secure context, so camera/screen APIs and File System Access work in dev.
- **Target browsers:** modern Chromium/Edge; Safari is supported for many features but stricter about codecs and screen capture. iOS Safari has limitations (no screen capture at the time of writing). Plan fallbacks.

---

## Features & Scope

### Core (Milestone 1)

- [ ] **Screen capture** (tab/window/screen) with optional **system audio** (if supported by OS/browser)
- [ ] **Mic capture** with echo/NS toggles; **device picker** with persistence
- [ ] **Recording pipeline** via chunking (robust for 60–120 min sessions)
- [ ] **Save to disk** via File System Access / OPFS with crash‑resilience and space checks
- [ ] **Webcam overlay (PiP)** composited over screenshare preview
- [ ] **Chapters & thumbnails** (manual markers + periodic stills)
- [ ] **Quality profiles:** _Crisp UI Text_ (1440p/30), _Smooth Motion_ (1080p/60), _Battery Saver_ (720p/30)
- [ ] **Privacy/permissions UX** (clear start/stop, live indicators, track.stop on exit)

### Optional (Milestone 2)

- [ ] **Live share** over WebRTC (basic signaling, adaptive bitrate)
- [ ] **Insertable Streams watermark** or simple transform path
- [ ] **Viewer page** using MSE for segmented preview/seek

---

## Quick Start

### 1) Create the app

```bash
npx create-next-app@latest pro-screen-recorder --ts
cd pro-screen-recorder
pnpm dev   # or npm run dev / yarn dev
```

> **Note:** `localhost` is treated as secure, so capture APIs work. For custom HTTPS dev, use a proxy or a cert—**not required** for localhost.

### 2) Project structure (suggested)

```
pro-screen-recorder/
├─ app/
│  ├─ page.tsx                 # Landing/marketing
│  ├─ recorder/                # Client-only route
│  │  ├─ page.tsx              # ("use client") main UI shell
│  │  └─ components/           # UI pieces (no capture logic here)
│  ├─ viewer/                  # (optional) MSE-based player route
│  └─ api/                     # (optional) upload/signaling endpoints
├─ packages/
│  └─ recorder-core/           # Framework-agnostic hooks/types (no UI)
├─ public/
├─ docs/
│  └─ backlog.md               # Optional detailed checklist (from earlier)
├─ .env.local                  # Optional env flags
└─ README.md
```

### 3) Scripts (package.json)

- `dev` – run Next.js dev server
- `build` – production build
- `start` – run production server
- (Optional) `lint`, `typecheck`, `test`

---

## Architectural Notes

- **All capture/record logic lives in `packages/recorder-core`** (pure React or even vanilla). This keeps it portable and testable.
- **Next.js pages are UI shells** that render client components and wire state.
- **SSR guards:** Any `window`, `navigator`, or media API usage must be inside client components or guarded in effects.
- **Dynamic import heavy bits:** If a feature is large (e.g., transforms), lazy‑load it to keep first load snappy.

---

## Environment Flags (optional)

Put in `.env.local` (all optional—set to `true`/`false` or a number as needed):

```
NEXT_PUBLIC_ENABLE_SYSTEM_AUDIO=
NEXT_PUBLIC_ENABLE_MSE_VIEWER=
NEXT_PUBLIC_DEBUG_LOGS=
NEXT_PUBLIC_DEFAULT_PROFILE=CRISP_UI_TEXT
NEXT_PUBLIC_RECORD_TIMESLICE_MS=5000
```

> Use flags to quickly A/B test behaviors without editing code paths all over.

---

## Permissions & Privacy UX

- **Single Start button** to request permissions and begin preview.
- **Live indicators**: Red mic/cam dots and a “Recording” status bar pinned.
- **Explicit Stop**: A visible Stop Recording control. On navigation/close, call `track.stop()` and finalize files.
- **No surprise capture**: Everything gated by user gestures.
- **Data control**: Export/delete flow for local files and metadata (chapters, thumbnails).

---

## Feature Detection Checklist

Add a small “Support” panel (or a `/support` route) that prints booleans and details for:

- `navigator.mediaDevices.getUserMedia`
- `navigator.mediaDevices.getDisplayMedia`
- `MediaRecorder` + `MediaRecorder.isTypeSupported` for your fallback list
- `navigator.storage.estimate()` (quota/usage)
- **File System Access API** (show if available; OPFS fallback if not)
- **WebCodecs** (optional)
- **Media Source Extensions** (for the viewer, optional)

> This panel is your first troubleshooting stop.

---

## Quality Profiles (initial defaults)

- **Crisp UI Text (default screenshare)**
  - Target: **1440p/30** where available; fps stable; higher bitrate path.
  - Notes: better legibility for code/text.
- **Smooth Motion**
  - Target: **1080p/60**; higher fps, moderate bitrate; ideal for animations/demos.
- **Battery Saver**
  - Target: **720p/30**; lower bitrate; gentle on CPU/thermal.

**Switching:** If supported, allow profile switches mid‑session without restarting capture (may not always be possible).

---

## Storage & Long Recording Strategy

- **Chunking:** Always record with a `timeslice` (e.g., 5–10s) to avoid giant in‑memory blobs.
- **Write path:** Append chunks to disk as they arrive via File System Access; OPFS as a fallback.
- **Crash resilience:** Keep a rolling index/manifest (JSON) with chunk names and timestamps. On load, detect partials and offer to recover/merge.
- **Quota awareness:** Use `navigator.storage.estimate()` before/during recording. Show warnings and offer to pause or delete old chunks.
- **Naming scheme:** `{sessionId}/{timestamp}-{index}.{ext}` and a final manifest `index.json` with chapters, thumbnails, and metadata.

---

## Thumbnails & Chapters

- **Manual chapters:** Hotkey or UI button to drop markers (timestamp + note).
- **Auto thumbnails:** Every N seconds extract a still for a thumbnail strip.
- **Export:** Write a `chapters.json` (array of markers) and a `/thumbnails` folder (or a sprite sheet).

---

## Optional: Live Share (WebRTC)

- **Basic signaling**: Use a trivial API route or a hosted service later.
- **Controls**: Mute/unmute, pause video, swap screen/tab without renegotiation if possible.
- **Adaptive bitrate**: Verify graceful quality changes on unstable networks.

---

## Accessibility & UX

- Keyboard access for Start/Stop, chapter markers, webcam toggle.
- Visible focus states, ARIA roles on controls, and captions for indicators.
- Clear error states: Permission denied, device missing, unsupported codec, low storage, etc.
- “What to do if text looks blurry” tip and a one‑click **Crisp UI Text** preset.

---

## Testing & Benchmarks

### Manual test list

- [ ] Start/stop flow works without console errors
- [ ] 60+ min recording produces playable output (no memory creep)
- [ ] Low‑storage warning triggers appropriately
- [ ] System audio toggle behavior matches browser/OS support
- [ ] Webcam overlay doesn’t tank fps during 1080p/60 screenshare
- [ ] Chapters and thumbnails exported alongside the media
- [ ] Tracks properly stopped on exit; no ghost indicators

### Targets (tune per your machine)

- **CPU median:** keep below ~35% on a typical laptop for 1080p/60
- **Dropped frames:** minimal on default machine; no stutter at 1080p/60 preview
- **File size:** matches expected bitrate range for chosen codec/profile

---

## Troubleshooting (Common)

- **Autoplay/preview doesn’t start:** Ensure a user gesture triggered it (click).
- **Permission prompt didn’t appear:** Page must be in focus; try again after a refresh.
- **System audio option missing:** Browser/OS may not support it for the chosen capture target.
- **Recorded file won’t play:** Try a different `mimeType`; some browsers prefer different containers/codecs.
- **Text looks smeared:** Switch to **Crisp UI Text** profile; raise capture resolution and bitrate; suggest zooming content.

---

## Roadmap (suggested order)

1. **Support panel** + basic app shell (client‑only route)
2. Device picker (camera/mic) → Screen capture preview
3. Recording pipeline with chunking (hold in memory)
4. Storage: write chunks to disk + crash recovery index
5. Webcam overlay (PiP) + minimal layout controls
6. Chapters & thumbnails + export of metadata
7. Quality profiles + profile switch UI
8. 2‑hour reliability test harness
9. Privacy UX polish (indicators, copy, confirmations)
10. (Optional) MSE viewer route for stitched playback
11. (Optional) WebRTC live share + simple signaling
12. (Optional) Insertable Streams watermark

---

**Generated:** 2025-08-16
