# Podcast pre-publication review

**`podcast-legal-counsel`** is a Claude Code agent (`.claude/agents/podcast-legal-counsel.md`)
that reads an episode's full transcript before it is published. It checks the episode for legal
risk and factual accuracy, then saves a review. The review contains a publish decision, exact cut
points and replacement wording, a fact-check table with sources, and a checklist to work through
during the edit.

> It is an AI risk screen, not a lawyer. It catches common problems and tells you when something
> needs a real media attorney. These include defamation, private information, off-the-record
> slips, unlicensed music and clips, undisclosed sponsors and affiliates, investment, fundraising
> and health claims, confidential business details, giveaways, and recorded calls. Its reviews are
> not legally privileged.

## Set up once
Copy `show-profile.example.md` to `show-profile.md` and fill it in. List your sponsors, affiliate
deals, what the hosts own, how you handle guest releases and music, and any sensitive people or
topics. Without the profile, an undisclosed sponsor mention looks like an ordinary product
mention, and the agent can't know which names to treat carefully.

## For each episode
1. Export the transcript as .txt, .md, .srt/.vtt or PDF. Keep timestamps and speaker labels if
   you can. Put it in `podcast/transcripts/`.
2. In Claude Code, run `/legal-review podcast/transcripts/ep12.txt`. You can also just ask:
   *"Have podcast legal counsel review ep12 before we publish."*
   A thorough review, including the fact-check, takes about 10–20 minutes.
3. Open the review in `podcast/reviews/` and work through **Required before publishing**,
   ticking off each item.
4. After the edit, run it again on the edited transcript for sign-off. It checks the edit
   against its previous review.

| Decision | Meaning |
|---|---|
| ✅ Clear to publish | Nothing required |
| ✏️ Publish after edits | Make the listed edits and disclosures, then publish |
| ⛔ Hold | Fix the High items, then re-review |
| ⚖️ Hold — attorney review | Needs a media attorney's judgment first |

Fact-checking uses web search. If Claude Code asks permission for each new site, allow web
fetches for the session.

## Privacy
This repository is **public**. `show-profile.md`, `transcripts/` and `reviews/` are gitignored, so
unpublished episodes, sponsor terms and legal notes never get pushed. Keep them on your machine.
In a cloud session, upload the transcript and your show profile at the start, and download the
review before the session ends.

## Outside the agent
- A signed release from every guest, and written consent before airing any call or voicemail.
- A license record for every music cue.
- Media liability (E&O) insurance, and a media attorney you can call for ⚖️ items.
