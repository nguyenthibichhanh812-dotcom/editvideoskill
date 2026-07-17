---
name: editvideoskill
description: Recipe for building and shipping a Windows desktop video-editing app (FastAPI + React + PyInstaller) for a Vietnamese solo creator — jump-cut/karaoke, AI voice, AI makeup, brand-kit overlays, drag-and-drop upload ordering, offline packaging, and a launch sales page. Read this before building or extending an app of this shape instead of re-deriving the architecture or re-hitting the same packaging/deploy bugs.
---

# Edit Video Skill

This is the build log for **Edit Video Nhanh - Bích Hạnh AI**, a local-first Windows
desktop app that lets a non-technical content creator drag in raw clips and get a
graded, captioned, voiced, branded video out — no cloud upload, no subscription
account, no video-editing knowledge required. Everything below is what actually
worked (and what broke first) across the real build. Apply it directly instead of
re-deriving the stack or re-discovering the same bugs.

This kit also carries forward the four overlay generators from
[video-brand-kit](https://github.com/PhongMenly/editvideoskill) (`helpers/`) — the
"Thương hiệu" (brand) tab's hook/badge/keyword-tag features are this creator's own
implementation of that same recipe, so the original generator scripts are included
here rather than re-invented.

## When this applies

Building, extending, or packaging a similar single-user, offline-first, sellable
desktop video tool — especially for a Vietnamese-language audience with the same
"drag file in, get finished video out" expectation and no tolerance for subscriptions,
cloud upload, or command-line steps.

## Architecture

- **Backend:** FastAPI (Python), one process, serves both the API and (once built)
  the static frontend. Business logic lives in `services/` as one module per
  capability — `jumpcut.py`, `transcribe.py` (faster-whisper), `tts.py`
  (ElevenLabs), `makeup.py` (mediapipe face landmarks), `overlay.py`, `watermark.py`,
  `music.py`, `filters.py`, `assemble.py` (final ffmpeg render), `projects.py`
  (project history). Keep `main.py` thin — routing only, no business logic — so the
  desktop launcher and any future API consumer share the same core.
- **Frontend:** React + Vite, one panel component per feature tab (Upload, Brand
  Kit, Voice, Music, Filters, Makeup, Projects, Render bar). Panels talk to the
  backend over plain HTTP (`api.js`), no websockets needed for this feature set.
- **Desktop shell:** `desktop_launcher.py` boots uvicorn in-process and opens a
  `pywebview` window pointed at it — this is what turns "a local web app" into
  "an app the customer double-clicks," with no browser chrome, no localhost URL
  visible to a non-technical user.
- **Packaging:** PyInstaller (`EditVideoNhanh.spec`) bundles the Python backend,
  vendored `ffmpeg.exe`, ML models, and the built frontend (`frontend/dist` copied
  in as `datas`) into one folder; Inno Setup (`setup.iss`) wraps that folder into a
  single customer-facing installer `.exe`.
- **Storage:** everything — uploads, renders, TTS cache, project history — lives
  under the user's own `%APPDATA%\EditVideoNhanh`, never uploaded anywhere. This is
  a real selling point ("Video ở lại máy bạn"), not an afterthought, so don't
  introduce any cloud round-trip for core editing.

## Feature notes worth keeping

- **Voice AI is BYO-key, not a proxied/metered service.** The user pastes their own
  free ElevenLabs API key into the app. This avoids the app itself needing a paid
  backend relay and matches the "one-time purchase, no subscription" pricing model
  — don't add a shared/pooled key later without re-discussing the business model.
- **Makeup AI is real-time mediapipe face-landmark tracking** (lipstick, eyeliner,
  lashes, skin smoothing, teeth whitening), each effect its own intensity slider —
  distinct from the brand-kit's `helpers/pip_circle.py`-style ffmpeg post-process
  overlays. Don't conflate the two: makeup is per-pixel face tracking on the source
  footage; brand-kit is compositing pre-rendered alpha overlays on top.
- **Jump-cut + karaoke captions** run on faster-whisper transcription: cut filler
  words/dead air automatically, then drive gold-text karaoke-style captions off the
  same word-level timestamps. This is the single feature that most replaces a
  human editor's grunt work — prioritize its accuracy over any other panel if
  triaging bugs.
- **Upload zone auto-arrange + manual reorder:** multi-file drag-drop needs both a
  heuristic auto-sort (`sortKeyFor` / `autoArrangeClips` — e.g. by filename
  timestamp/sequence patterns) *and* native HTML5 drag-and-drop for manual
  override, because heuristics guess wrong often enough that manual override isn't
  optional polish. Remember to set `draggable={false}` and `pointerEvents:"none"`
  on the inner `<img>/<video>` tags in the sortable list — otherwise the browser's
  native image/video drag hijacks the reorder drag before your handler sees it.

## Packaging pitfalls (hard-won)

- **Never delete the user's storage/uploads directory** — not in the uninstaller,
  not in a "clean temp files" helper, not in a reset-to-defaults feature. It's live
  user data (their source clips and finished renders), not scratch/test-only state.
  The Inno Setup script leaves `%APPDATA%\EditVideoNhanh` untouched on uninstall
  specifically so a reinstall doesn't wipe a customer's rendered videos — keep that
  comment and behavior in `setup.iss` if you ever touch it.
- **`uvicorn --reload` can leave zombie processes serving stale code.** If a fix
  "isn't taking effect" during dev, check the running server's actual PID and
  start-time before assuming your code change is wrong — a leftover reloaded
  process on the same port is a more common culprit than a real bug.
- PyInstaller needs explicit `collect_all(...)` for `mediapipe`, `faster_whisper`,
  `ctranslate2`, and `webview` in the `.spec` file — these ship non-Python
  data/binaries that PyInstaller's default import scanner misses. Copy the pattern
  in `EditVideoNhanh.spec` rather than re-discovering which packages need it.
- Vendor `ffmpeg.exe` under `backend/vendor/ffmpeg/` and reference it by that
  relative path everywhere (never assume ffmpeg is on the customer's PATH — it
  usually isn't).

## Distribution (no app store, no auto-update service)

- Ship the installer via a plain file link (e.g. Google Drive), not an app store —
  there's no code-signing budget at this stage, so Windows SmartScreen will warn on
  first run. Tell customers this in advance ("More info → Run anyway") rather than
  letting them discover it cold and assume the app is malware.
- There is **no mobile version** and no realistic path to one without a full
  separate rebuild (this is a native Windows desktop app, not a responsive web
  app) — say so plainly in FAQ copy instead of hedging.

## Sales page: build once, deploy to two different hosts

The same landing-page HTML needs two different builds because of two different
constraints:

1. **Claude Artifact** (private-by-default share link): strict CSP blocks all
   external requests, so fonts and images must be inlined as base64 data URIs.
2. **Public host (e.g. Vercel)**: no CSP restriction, so fonts should be a normal
   Google Fonts CDN `<link>` (smaller payload) and images should be plain files —
   *or, better, external URLs where one exists (see below).*

Keep one `template.html` with `{{placeholder}}` tokens and two small build scripts:
one that inlines assets as data URIs for the Artifact version, one that swaps in
CDN font links and relative image filenames for the host version. Don't hand-edit
two divergent copies of the page.

### The base64-image-upload trap (read this before embedding any binary asset in a deploy call)

If your deploy tool takes a file tree with `{file, data, encoding}` entries:

1. **Always set `encoding: "base64"` explicitly for binary files.** Omitting it
   silently defaults to `utf-8`, which uploads the *literal base64 text* as the
   file's bytes — the resulting "image" is a few KB of ASCII, not a picture. This
   was the actual root cause of a reported "blurry image" bug that looked at first
   like a resolution problem and wasn't.
2. **Retyping a long base64 string is not perfectly reliable, even the second
   time.** A local check (write the string to a file, `cmp` it against a
   known-good reference) only proves *that one copy* is correct — if the deploy
   call requires you to produce the same text again as a separate tool-call
   argument, that second production is an independent chance to introduce a
   single-character error, and a local verification of the first copy says
   nothing about the second. This was proven directly: the same 3-byte
   corruption, at the identical file offset, occurred twice across two fully
   independent re-reads and re-deploys of the same source image.
3. **The actual fix is to stop re-embedding the binary at all wherever a stable
   external URL already exists.** For a payment QR code, don't generate a PNG and
   upload it — point the `<img>` straight at the QR provider's public image API
   (e.g. VietQR: `https://img.vietqr.io/image/<bankBIN>-<account>-<template>.png?accountName=<name>`).
   This is higher resolution than anything worth hand-embedding, has zero
   transcription risk, and needs no re-upload if the account ever changes.
4. If you must embed a binary and there's no external URL alternative, keep it
   short (a few KB of base64) and verify the *live deployed* file byte-for-byte
   against the source after every deploy (`curl` it back down, `cmp` against the
   original) — a local pre-deploy check is not sufficient proof by itself.

### Pricing/copy pattern used

- Launch price time-boxed (e.g. "$2 for the first 7 days"), explicitly **not** a
  per-customer trial — a limited-time early-bird window that converts to a higher
  list price afterward, with early buyers locked into the launch price
  permanently. State this contrast plainly in the copy ("mua sớm không bị tính bù
  về sau").
- State the local-currency equivalent as a **fixed number**, not a live
  exchange-rate estimate, if the price itself is a marketing decision rather than
  a currency conversion.
- The Vercel project's `name` parameter determines both the team-scoped deploy URL
  and the `<name>.vercel.app` alias automatically — set it once to the exact
  subdomain you want, don't configure aliasing separately.

## Helper scripts in this kit

Carried over unmodified from `video-brand-kit` (see that repo's own `SKILL.md` for
the full parameter reasoning behind each):

- `helpers/keyword_tag.py` — short keyword-callout overlay generator
- `helpers/corner_badge.py` — short corner-badge overlay generator
- `helpers/hook_overlay.py` — opening kinetic-type hook overlay generator
- `helpers/pip_circle.py` — circular picture-in-picture + branded background
  generator/compositor

All four are standalone Python + Pillow, shell out to `ffmpeg` for the alpha-video
encode, and output a file droppable straight into an EDL/overlay pipeline.
