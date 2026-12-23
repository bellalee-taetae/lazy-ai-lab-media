# lazy-ai-lab-media

Public media host & archive for the Instagram account **귀차니즘 AI 오피스 (@lazy.ai_lab)** carousels.

- `posts/YYYY-MM-DD_slug/slide_01.jpg …` — finished carousel slides.
  - **JPEG only** (`.jpg` / `.jpeg`), exported directly from the template.
  - The Meta Content Publishing API accepts JPEG only, so slides are uploaded as-is with no conversion.
- Served via GitHub Pages:
  `https://bellalee-taetae.github.io/lazy-ai-lab-media/posts/<slug>/slide_01.jpg`

## What is (and is not) stored here

- **Only finished JPEG slide images** (`.jpg` / `.jpeg`) are uploaded, by
  `upload_to_github_pages.py` (extension allowlist, no conversion). `.png` and other files are blocked.
- No tokens, passwords, `.env` files, prompts, captions, templates, logs or personal data.
- Posts are kept permanently as a media shelf and backup (nothing is auto-deleted).
