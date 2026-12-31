# War Studio — Claude ke liye

## 🟢 FIRST RUN

When the project folder is opened for the first time:

1. Confirm that Python, FFmpeg, yt-dlp, edge-tts, faster-whisper, Pillow, and the optional thumbnail tools are available.
2. Run `python3 CHECK-MY-PC.py --fix` and repeat the check until the required tools report success.
3. If the thumbnail workspace is enabled, run `npm install` inside `thumbnail-gpt/` and complete any browser sign-in directly in the user’s browser.
4. Use the local source indexes, templates, and project data included in this repository.
5. Run the menu or choose a format, then ask what kind of video should be created: long-form, Shorts, compilation, or documentary-style story.

## WORKFLOW

The assistant selects a source, prepares the script, creates subtitles and narration when requested, renders the video with FFmpeg, and prepares a thumbnail and metadata package. Review the final output for source attribution, sensitive imagery, captions, audio, and platform requirements before publishing.

