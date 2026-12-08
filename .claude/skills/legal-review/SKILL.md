---
name: legal-review
description: Pre-publication legal and fact-check review of a podcast episode transcript, run by the podcast-legal-counsel agent.
argument-hint: "[transcript path] [show notes path]"
disable-model-invocation: true
---

Run a pre-publication review of this podcast episode: $ARGUMENTS

1. **Find the transcript.**
   - A path was given → use it.
   - The user uploaded or pasted a transcript → save it as `podcast/transcripts/<episode-slug>.txt`, keeping speaker labels and timestamps.
   - Nothing given → use the most recently modified file in `podcast/transcripts/`, and name the file you picked in your reply.
   - The agent reads text, Markdown, SRT/VTT, JSON and PDF. Convert anything else (e.g. .docx) to plain text first, keeping speaker labels and timestamps.
2. **Delegate** to the `podcast-legal-counsel` agent. Pass the transcript path and any show notes, episode description, ad copy or sponsor briefs. If an earlier review of this episode exists in `podcast/reviews/`, say this is a re-review of an edited cut.
3. **Relay** the result: the decision, every must-fix item with its location, the open questions, and the path to the saved report. Don't soften or drop findings. If `podcast/show-profile.md` doesn't exist, say the review ran on default assumptions and suggest filling in the profile from `podcast/show-profile.example.md`.

Don't edit the transcript. Never commit transcripts, reviews or `podcast/show-profile.md`. They're gitignored because this repository is public.
