# editvideoskill

Build log and reusable recipe for **Edit Video Nhanh - Bích Hạnh AI** — a
Windows desktop video-editing app (FastAPI + React, packaged with PyInstaller +
Inno Setup) built for a Vietnamese solo content creator: drag clips in, get a
graded, captioned, voiced, branded video out, entirely offline.

See `SKILL.md` for the full write-up — architecture, feature notes, packaging
pitfalls that actually happened (and how they were fixed), distribution
guidance, and the sales-page/deploy lessons from shipping it.

## Setup

```bash
git clone https://github.com/nguyenthibichhanh812-dotcom/editvideoskill.git ~/Developer/editvideoskill
ln -sfn ~/Developer/editvideoskill ~/.claude/skills/editvideoskill
```

## Usage

Read `SKILL.md` at the start of a session building or extending an app of this
shape, instead of re-deriving the architecture or re-discovering the same
packaging/deploy bugs from scratch.

The four brand-kit overlay generators in `helpers/` (carried over from
[video-brand-kit](https://github.com/PhongMenly/editvideoskill), the recipe
this app's own "Thương hiệu" tab implements) are standalone and callable
directly:

```bash
python helpers/keyword_tag.py "EDIT VIDEO" --duration 1.34 -o kw1.mov
python helpers/corner_badge.py "1" "TUẦN" --duration 2.4 -o badge.mov
python helpers/hook_overlay.py "AI EDIT VIDEO" "DEMO TỰ ĐỘNG · TRỰC TIẾP" -o hook.mov
python helpers/pip_circle.py source.mp4 --ss 58.06 --duration 7.2 -o pip.mp4
```

## What's intentionally not included

No API keys, `.env`, customer data, uploaded videos, or built PyInstaller
output — see `.gitignore`. This repo is the reusable recipe, not the app's
source tree or any customer's rendered video.
