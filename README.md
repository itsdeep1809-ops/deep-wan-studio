# Deep Wan Studio — Deep AI Video Production Studio v2

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Live demo](https://img.shields.io/badge/Live%20demo-Netlify-00C7B7.svg)](https://tangerine-tarsier-11e969.netlify.app)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-blue.svg)](https://itsdeep1809-ops.github.io/deep-wan-studio/)

**▶ Live demo:** <https://tangerine-tarsier-11e969.netlify.app> ·
**GitHub Pages:** <https://itsdeep1809-ops.github.io/deep-wan-studio/>

A free (₹0), mobile-first AI video production studio for iPhone Safari:
cinematic sea monster, Megalodon, Kraken and prehistoric creature videos in
**9:16 vertical** or **16:9 landscape**. Original single-file implementation
(`index.html`) — no build step, no server, no paid API, no API key in code.

Made for creators who only have a phone: no GPU, no paid video-generation
subscription. Bring your own free Hugging Face token (it never leaves your
browser except to Hugging Face itself) and generate with the open Wan 2.2
model on free ZeroGPU Spaces.

**Maintainer:** Deepak Kumar ([@itsdeep1809-ops](https://github.com/itsdeep1809-ops)) — creator and primary maintainer.
Bug reports and ideas are welcome in [Issues](https://github.com/itsdeep1809-ops/deep-wan-studio/issues); see [CONTRIBUTING.md](CONTRIBUTING.md).

Built from the open-source [NiftyVid](https://github.com/IgorCSIS/nifty-vid)
concept (MIT). No code from HunyuanVideo, LTX-2 or Video2X is copied into
this app; those projects were researched for backend feasibility only.

## What actually generates video (honest backend status)

| Backend | Status |
|---|---|
| **Wan 2.2 — free Hugging Face Spaces (ZeroGPU)** | ✅ Connected route this app calls. Real clips have been produced through the signed-in Space UI. The standalone app route uses your free daily ZeroGPU quota and fails when quota is exhausted. |
| **HunyuanVideo 1.5 (8.3B)** | ⚠️ Experimental, **not connected, not proven**. ~14 GB VRAM minimum with offloading, 24 GB comfortable, ~29 GB downloads. Free Colab T4 (16 GB VRAM, no BF16/FP8, ~12 GB RAM) is borderline / likely OOM or very slow. |
| **LTX-2 (19B)** | ❌ Not compatible with free tiers. Officially 32 GB+ VRAM (FP8 ~24–32 GB). Cannot run on free Colab T4. Not offered. |
| **Video2X** | ⚠️ Colab/offline enhancement route, not in-browser. Needs Vulkan GPU + Real-ESRGAN/RIFE. |

Research links (check each project's own license before use):
[HunyuanVideo 1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5) ·
[LTX-2](https://github.com/Lightricks/LTX-2) ·
[Video2X](https://github.com/k4yt3x/video2x)

## Features

- **Text-to-video** (honestly labelled): free image generation
  (Pollinations, experimental, may rate-limit) creates the first frame,
  then Wan 2.2 animates it. This is *not* native Hunyuan/LTX text-to-video.
- **Image-to-video**: upload an image + motion prompt.
- **Aspect ratio**: 9:16 (720×1280) or 16:9 (1280×720) — affects crop,
  generated scene images and export canvas.
- **Prehistoric/monster presets**: Sea Serpent, Megalodon, Kraken, T-Rex,
  Mosasaurus, Megalodon vs Kraken, Spinosaurus, Plesiosaurus, Velociraptor
  pack, Pteranodon, Ankylosaurus, Triceratops, Leviathan, Giant Squid.
- **Auto Film**: topic → automatic scene script/breakdown (in-browser
  cinematic templates, editable — not a cloud LLM) → AI scene images or
  uploads → Wan 2.2 animation per scene → automatic clip merging with
  burned subtitles, generated ambient music, optional user music/voiceover
  file, optional spoken voiceover during export.
- **Export resolution**: 720p / 1080p / 4K-class **upscale export**
  (browser upscale of ~720p clips — not native generation, not Video2X AI
  enhancement). MP4 where the browser supports it, otherwise WebM; scene
  clips are always MP4.
- Real queue/GPU progress (SSE), cancel, retry, multi-backend fallback.
- On-device history + MP4 downloads.
- Backend status panel in Setup with the honest table above.

## Installation

No installation or build step. Open `index.html` from any static host
(or a local server). Note: opening it as a downloaded `file://` page can
break fetch/localStorage on iPhone — use the hosted URL.

Local test:

```bash
cd site && python3 -m http.server 8000   # then open http://localhost:8000
```

## The one important setup step

Anonymous ZeroGPU quota is tiny and usually fails with an empty error.
Create a **free** Hugging Face account, make a **Read** token at
<https://huggingface.co/settings/tokens>, and paste it into the app's Setup
tab. The token is stored only in your browser's localStorage and sent as
`X-HF-Authorization` to Hugging Face Spaces, which use your own free daily
ZeroGPU quota. Never commit a token to this repository, and never send it
in chat.

## Workflow

1. Create tab: pick Text→Video or Image→Video, pick 9:16 or 16:9, use a
   preset or write your own prompt, generate, download the MP4.
2. Auto Film tab: enter a topic, create the scene script, generate/upload
   scene images, animate each scene, then assemble with subtitles/music
   at 720p/1080p/4K-upscale export.
3. Optional enhancement: run a downloaded MP4 through Video2X on Colab
   (see notebook).
4. Optional experiment: open
   `Deep_AI_Video_Studio_Colab_GPU_Check.ipynb` in Google Colab — it checks
   GPU/RAM first and stops honestly if HunyuanVideo 1.5 cannot fit.
   **The notebook is not tested on Colab.**

## Deployment (free)

- **Netlify Drop / any static host**: upload this folder (or the zip).
  Live demo: <https://tangerine-tarsier-11e969.netlify.app>
- **GitHub Pages**: Settings → Pages → Source: **GitHub Actions**; the
  included workflow (`.github/workflows/pages.yml`) publishes `index.html`
  on pushes to `main` at
  <https://itsdeep1809-ops.github.io/deep-wan-studio/>.
- No Cloudflare Worker is needed: the Wan Spaces allow cross-origin
  browser calls (CORS verified 2026-12-29).

## Roadmap

- [ ] Prove the in-app generation route end-to-end on iPhone Safari with a
      personal free Hugging Face token (direct Space UI generation is
      already proven; see backend status above)
- [ ] Backend health checks with clearer quota/queue error messages
- [ ] Hindi UI option for Indian creators
- [ ] More scene presets and consistent-character reference support
- [ ] Automated smoke tests for the queue/fallback logic

Progress is tracked in [Issues](https://github.com/itsdeep1809-ops/deep-wan-studio/issues).

## Contributing

Issues, ideas and pull requests are welcome — see
[CONTRIBUTING.md](CONTRIBUTING.md). Please never commit tokens or API keys;
report security issues as described in [SECURITY.md](SECURITY.md).
Changes are recorded in [CHANGELOG.md](CHANGELOG.md).

## Honest limitations

- ~4.5 s max per clip at roughly 720p on free Spaces; longer films need
  multiple scenes. Free ZeroGPU quota is daily and limited — when it is
  exhausted, generation stops until reset (observed 2026-12-29).
- Queues/cold starts can take minutes. Public Spaces can change or vanish.
- Text-to-video first frames come from a free experimental image service
  that may rate-limit (observed HTTP 402); uploading your own image always
  works. Creature consistency between scenes is not guaranteed.
- 1080p/4K export is upscale, not native detail. Real AI enhancement =
  Video2X route.
- HunyuanVideo 1.5 on free Colab is unproven/borderline; LTX-2 cannot run
  on free tiers. This app never claims either is running.
- Phone browsers cannot record speech synthesis into a file; upload a
  voiceover file to mix it in. Subtitles are burned in.
- Script generation is in-browser templates, not a cloud LLM.

## License

MIT — see [LICENSE](LICENSE). Original NiftyVid © 2026 Igor Lima.
Wan 2.2 by Alibaba Tongyi Lab. HunyuanVideo, LTX-2 and Video2X are
separate projects under their own licenses (links above); no code from
them is included here.
