---
name: any-source-to-illustrated-pdf
description: Turn articles, YouTube videos, uploaded videos, links, documents, notes, or user-supplied data and images into a complete, beginner-friendly, plain-English illustrated PDF guide that anyone outside the field can read instead of watching or reading the original. Automatically views video frames (not just transcripts), extracts and embeds clickable timestamp-linked video frames, and covers every important point without omissions. Use when the user asks to create an easy-to-understand PDF, explain a complex topic in any field in simple terms as a PDF, convert a link or any video into a complete readable PDF guide, embed uploaded images with simple captions, or extract images from uploaded files or videos into a visual PDF guide.
---
# Any Source to Illustrated PDF

Convert complex articles, YouTube videos, uploaded videos, documents, or raw user data from any field into a complete, beginner-friendly illustrated PDF guide—so clear and thorough that anyone outside that field can read the PDF alone and get all the substantive information from the original source.

## When to Use

- The user shares a URL, YouTube link, uploaded video file (`.mp4`, `.mov`, `.webm`, etc.), uploaded document, or pasted notes and asks for an easy-to-understand or beginner-friendly PDF guide.
- The user uploads screenshots or photos alongside a source and wants them placed in narrative order with simple captions.
- The user wants embedded images extracted from an uploaded PDF, Word document, slide deck, or video and woven into a plain-English visual guide.
- The user wants a standalone, shareable PDF that explains technical, medical, legal, financial, scientific, AI, or any specialist topic without unexplained jargon and without omitting key points.

## Steps

### 1. Gather and Verify the Source Material Completely

Load the relevant built-in retrieval and PDF skills before starting (`pdf-processing` for compilation, and `youtube-video` when a YouTube URL is provided). For any video source, also expand `google:load_video` via `retriever:expand_tools` if deferred.

- **Web articles**: Read the full article via web browsing rather than relying on search snippets.
- **Any video (YouTube URL, uploaded video file, or other video link)**: Never rely on the audio transcript alone. Fetch metadata, chapters, and the full spoken transcript (skipping only sponsor ad reads unless requested), **and** inspect the actual visual content with `google:load_video` (`include_frames=true`) across all key chapters or time windows so every diagram, demo, chart, slide, code/UI walkthrough, and on-screen number is captured.
- **Uploaded documents or notes**: Read every uploaded file in full (or extract all text and tables in the VM with `pdfplumber` or `python-docx` for large files) so nothing important is skipped.
- **Complete, zero-omission coverage**: Cover every important concept, step, example, comparison, number, caveat, demo, and takeaway from the source file(s) or video so that **reading the PDF alone is enough** to get all the information from watching or reading the original. Let the PDF expand naturally to as many pages as needed rather than dropping substance to force a short page count.
- **Strict grounding**: Stay inside the supplied sources for all facts, quotes, names, and numbers unless the user explicitly asks for external fact-checking or extra research.

### 2. Handle Images and Clickable Video Frames

Choose the image path that matches what the user provided so visuals always reinforce the story instead of decorating it:

- **Extracting and embedding clickable frames from any video**: Whenever any video is provided (YouTube, uploaded `.mp4`/`.mov`/`.webm`/`.mkv`, or other streamable video URL), extract apt, high-signal frames (diagrams, UI walkthroughs, charts, architecture visuals, experiment results) directly from the video itself and save them to `artifacts/file_generation/ttl=63d/intermediate/frames/`:
  - *Uploaded video files*: Use `google:load_video` (`include_frames=true`) to locate key timestamps, then extract crisp frames locally with `ffmpeg` using two-stage seeking (`-ss <t-5> -i <file> -ss 5 -frames:v 1 -q:v 2`).
  - *YouTube or streamable video URLs*: Use `google:load_video` (`include_frames=true`) to identify the best visual moments, resolve a ≤720p MP4 stream URL via `yt-dlp` (install with `pip install -q yt-dlp` if absent; pass `--no-check-certificates` if the sandbox proxy triggers an SSL chain error, and always pass the required `User-Agent`), then extract exact frames with two-stage `ffmpeg` seeking (`-user_agent <UA> -ss <t-6> -i <stream_url> -ss 6 -frames:v 1 -q:v 2`).
  - *Mandatory frame QA*: Stitch the extracted frames into a quick contact sheet with Pillow and inspect it with `view_file` before writing HTML. Re-extract any frame that landed mid-animation, blurred, or on a talking-head cut.
  - *Clickable frame links to the exact video moment*: For every embedded frame from an online video, wrap the `<img>` (and its timestamp label in `<figcaption>`) in an `<a href="...">` link that jumps straight to that exact timestamp whenever the platform supports timestamped URLs (for example: YouTube `https://www.youtube.com/watch?v=<id>&t=<seconds>s`, Vimeo `<url>#t=<seconds>s`, Loom `<url>?t=<seconds>`, Twitch `<url>?t=<h>h<m>m<s>s`). If the video host does not support timestamped links, wrap the image in `<a href="<video_url>">` pointing to the video itself. (For local uploaded video files with no online URL, show the `Frame MM:SS` timestamp in the caption without inventing a URL.)
  - *Fallback if blocked*: Only if a third-party video host cannot be streamed or downloaded in the sandbox, fall back to clean inline SVG diagrams without looping on failed downloads, and note the limitation transparently.
- **User-uploaded images**: Inspect every attached image with `view_file` so captions match what is actually visible. Deduplicate repeated uploads, place each image in its exact narrative spot, and write a plain-English caption explaining what the reader is looking at and why it matters.
- **Extracting images from uploaded files**: When the user uploads a PDF, `.docx`, or `.pptx` and asks to reuse its images, extract embedded images in the VM (using `pypdf` for PDFs or `zipfile` for Office XML `media/` folders) into a temporary intermediate folder, inspect them with `view_file`, discard tiny icons or decorative artifacts, and embed only meaningful figures with plain-English captions.
- **Non-video sources without uploaded images**: Because outbound HTTP downloads from the sandbox shell may be blocked on some sites, do not loop on failed `curl` or `urllib` image fetches. Instead, build clean inline SVG diagrams (such as 3-step or 4-step workflow graphics) to clarify core concepts, and optionally note at delivery that the user can upload original webpage screenshots if they want exact article photos embedded.
- **"Watch the Video" callout box**: Because PDFs cannot play live video streams, always include a highlighted "Watch the Video" callout box near the end of any video-based guide with the verbatim clickable URL (when online), any companion code/source link, and a compact 2-column chapter timestamp grid (linking each chapter timestamp when the platform supports timestamped URLs).

### 3. Translate Into Plain English for Anyone Outside the Field

Write for a smart, curious reader with **zero background in whatever field** the source comes from (tech, AI, medicine, law, finance, science, engineering, etc.):

- **Lead with the big idea**: Open Page 1 with a short title, a one-sentence subtitle, and a 2-sentence "The big idea in one sentence" lead box so the reader grasps the whole story immediately.
- **Define every specialist term on sight**: Never assume field knowledge. Translate technical, domain, or academic jargon into everyday language and concrete analogies the first time it appears—while preserving 100% factual accuracy and completeness. If 3 to 6 key terms recur in the source, include a compact 3-column plain-English glossary strip early in the document.
- **Keep complete coverage scannable**: Use numbered blocks for sequential steps or mechanisms, clean comparison tables (e.g., what was tried, what worked, catch or trade-off) for nuances and results, and short 2 to 4 sentence paragraphs so dense material stays effortless to read.
- **Preserve source links**: Close with a compact source box showing the clickable original URL(s) and publication details.

### 4. Design, Compile, and Visually Inspect the PDF

Follow the `pdf-processing` workflow to produce a balanced, magazine-style A4 PDF:

1. Use a clean serif heading plus sans-serif body pairing, body text at `10.5pt` to `11pt`, generous whitespace, one primary editorial color, and one warm accent color for video or takeaway callouts. Give dark-background video frames a subtle light-tinted figure border so they sit cleanly on the page, and add a subtle visual cue in captions (e.g., *"Click image to jump to 06:15"*) when frames link to an online video.
2. Save the HTML to `artifacts/file_generation/ttl=63d/intermediate/<slug>.html` and compile to `artifacts/file_generation/ttl=63d/output/<slug>.pdf` using `compile_and_render.py --streamlined-qa`.
3. Inspect the rendered `<slug>_contact_sheet.png` with `view_file`. Check for readable typography, clean image aspect ratios, intact callout boxes, and balanced page fill.
4. If a final page has only a tiny orphan spillover (such as 1 to 3 stray lines or a split box), tighten spacing slightly in one consolidated pass and re-verify before delivering.
5. Present the final PDF with `google:show_file` and keep the chat handoff to a concise 1 to 2 sentence summary.

## Gotchas

- **Do not drop important details for brevity**: Never summarize away key arguments, steps, numbers, edge cases, or examples from the video or uploaded file(s). If covering everything cleanly takes more pages, let it flow naturally across pages.
- **Do not rely on transcript alone for videos**: Always inspect actual frames with `google:load_video` (`include_frames=true`) and verify extracted frames on a contact sheet with `view_file` so mid-animation or keyframe-shifted captures are fixed before compiling.
- **Use two-stage `ffmpeg` seeking**: Placing `-ss` only before `-i` jumps to coarse keyframes and often lands several seconds early or mid-transition; seek coarsely before `-i` and finely after `-i` to capture completed diagrams.
- **Verify clickable frame URLs**: Always build timestamped links from the exact verified video URL (never invent URLs for local uploaded files), and fall back to the base video URL when a platform does not support timestamp links.
- **Do not invent facts or claim unverified viewing**: Never fabricate statistics, quotes, or video descriptions for streams that could not be played. State transparently when a video summary comes from article text or screenshots.
- **Do not retry blocked image downloads**: If sandbox network policy blocks fetching remote images or streams, switch immediately to inline SVG diagrams or ask the user for screenshots rather than looping on failed HTTP requests.
- **Watch for duplicate user uploads**: Users often attach the same screenshot twice. Always inspect and deduplicate images before embedding.
- **Avoid sparse trailing pages**: Adjust figure `max-height`, pair related frames side-by-side, or use a 2-column timestamp grid inside video callout boxes so the final footer does not spill alone onto an almost-empty last page.
