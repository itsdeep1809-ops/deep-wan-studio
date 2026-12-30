# Changelog

All notable changes to Deep Wan Studio are recorded here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- Contributing guide, security policy, issue/PR templates.
- GitHub Pages deployment workflow.
- Roadmap and live-demo links in the README.

## [1.0.0] - 2026-12-30

### Added
- Initial open-source release (MIT).
- Single-file mobile-first studio (`index.html`): text-to-video (free image
  first frame + Wan 2.2 animation, honestly labelled) and image-to-video.
- 9:16 / 16:9 aspect ratios, prehistoric/monster scene presets.
- Auto Film: scene script breakdown, per-scene animation, clip merging with
  burned subtitles and generated ambient music.
- Queue progress (SSE), cancel/retry, multi-backend fallback across free
  Wan 2.2 Hugging Face Spaces.
- On-device history and MP4 downloads; 720p/1080p/4K-class upscale export.
- Honest backend status panel; experimental Colab GPU-check notebook.
