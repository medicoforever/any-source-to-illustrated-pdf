# Any Source to Illustrated PDF (`any-source-to-illustrated-pdf`)

An AI agent skill that turns articles, YouTube videos, uploaded videos, links, documents, and notes from **any field** into a complete, beginner-friendly, plain-English illustrated PDF guide.

## Key Capabilities

- **Visual-first video understanding**: Views actual video frames alongside transcripts so diagrams, charts, demos, slides, and on-screen numbers are never missed.
- **Exact video frame extraction**: Extracts crisp, completed frames from YouTube links, uploaded video files (`.mp4`, `.mov`, `.webm`, etc.), and other streamable video URLs using two-stage `ffmpeg` seeking and contact-sheet visual QA.
- **Clickable timestamp-linked frames**: Clicking any embedded frame from an online video jumps straight to that exact timestamp (e.g., YouTube `&t=<seconds>s`, Vimeo `#t=<seconds>s`, Loom `?t=<seconds>`, Twitch `?t=...`), falling back to the main video URL when timestamp links aren't supported.
- **Zero-omission coverage**: Preserves every important concept, step, number, example, caveat, and takeaway so reading the PDF alone is enough.
- **Universal plain-English clarity**: Explains specialist terms on sight with everyday analogies so anyone outside the field (tech, medicine, law, finance, science, engineering, etc.) can read it effortlessly.

## Files

- [`SKILL.md`](./SKILL.md) — Full agent skill definition and workflow instructions.
