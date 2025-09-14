# AI-Powered After Effects Extension (Docs Only)

Purpose
- Private Adobe After Effects extension that uses an LLM to search a curated Lottie animation library and imports selected animations into After Effects as layered compositions.
- This repository shares high-level documentation, demo media, roadmap, and contact. Source code is private and not distributed here.

Highlights
- Natural-language search: describe an animation; get best matches from a Lottie library.
- Validated JSON: schema checks ensure Lottie compliance before import.
- Layered import: maps Lottie layers to AE comps, shapes, and keyframes.
- Long-context prompts: supports detailed specs (duration, fps, easing, palette, assets).

Demo
- See `assets/demo.mp4` (added via Git LFS). If unavailable yet, it will be uploaded shortly.

How It Works (Overview)
- LLM retrieval: semantic search over indexed Lottie JSON + metadata.
- Validation: JSON schema validation + optional auto-fix for minor issues.
- Bridge: CEP/UXP host talks to an AE script to construct layers, shapes, and keyframes.
- Caching: local cache for previews and faster imports.

Status
- Alpha; internal testing only. Public code and installer are not published.

Privacy & Security
- No raw creative assets or private project files are uploaded.
- Network calls are restricted to model API and content delivery for library previews (configurable).

Roadmap (Public)
- Public demo video + annotated walkthrough
- Limited beta with prebuilt installer
- Guided prompts library and presets

Contact
- Open a GitHub issue for questions. For access inquiries, include your use case and environment.

License
- Documentation and media © 2025 nishantmulchandani. All rights reserved. Code is private.
