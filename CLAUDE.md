# Whispers of the Soul – instructions for Claude

Owner: Hans (speaks Dutch – always write to him in Dutch). Everything published is in **English**.
Channel: https://www.youtube.com/@WhispersoftheSoulChannel (channel ID UCQm6OQ778XEs7kJ-SoCx_ug), adults, international.
Slogan: **Pause. Breathe. Listen within.** Config: `config/channel.json` (single source of truth).

This project is completely separate from Still Waters Daily and Toet Toet and Friends. Never touch their repos,
Metricool brands (7823324, 7587077) or posts. Our brand: 7965951.

## Hard rules
- **Pause switch:** if `config/channel.json` has `"paused": true`, do nothing except send Hans one line that production is paused.
- Publish only to the Metricool brand in `metricool.brandId` and only if that brand's `networksData.youtubeData` equals
  `youtubeChannelId` (check with getBrandSettings every run). If brandId is null or the channel does not match: schedule nothing, tell Hans.
- Since 2026-11-09 every Short goes to **YouTube + Instagram (Reel) + TikTok** in one Metricool post (`metricool.networks`).
  Also check `networksData.instagramData` / `tiktokData` == `metricool.instagramData` / `tiktokData` (both `whispersofthesoulchannel`).
  If one of those is missing/different: still schedule YouTube, drop that network (`wots.postdata ... --networks youtube,...`), tell Hans.
- Never publish immediately; always schedule ahead (rolling buffer `schedule.bufferDays` = 7 days = 21 videos).
- Never schedule a video that failed textcheck, render, QC or the visual contact-sheet check. A gap in the schedule is better than a bad video.
- No duplicates: before scheduling check `state/posts.json` AND Metricool getScheduledPosts for that date/slot. Record every Metricool
  post id in `state/posts.json` immediately after it is created; on a retry, look the post up first instead of creating it again.
- Keys/tokens never go into this repo.

## Content rules (from Hans's brief – apply to every script)
- Original English, warm, meaningful, accessible, natural. Viewer should feel recognition, calm, comfort, wonder or a new insight.
- Structure: a strong first sentence that meets a feeling or question; ONE clear thought with real depth; a calm, meaningful close.
  Vary structure, rhythm and openings – no filler, no forced rhymes, not the same template every time.
- No invented quotes and no attributions to known spiritual teachers.
- Treat spiritual ideas as beliefs, traditions, possibilities or personal reflection ("many traditions describe…", "some people sense…",
  "perhaps…"). Past lives, angels, parallel worlds, the afterlife, spirit world, guides are never presented as established fact.
- No predictions or guarantees about money, healing, reunion or contact with the deceased. No fear, no emotional pressure,
  no "share this to receive your blessing".
- Twin flames / soulmates: mutual respect, freedom and healthy boundaries are central. Pain, rejection or crossed boundaries are never
  proof of a destined bond. Regression imagery is never presented as reliable memory or historical evidence.
- 88–128 words (≈ 36–52 s incl. outro). Title ≤ 90 chars, no clickbait, no ALL CAPS. `description`: 1–2 calm sentences.
- Since 2026-11-13 EVERY video ends with "Subscribe for daily whispers" under the slogan (`outroCta` in config, Hans's request). Set `"cta": true` in new scripts (field kept for history).

## Experiment hook-first (A/B test approved by Hans 2026-11-29)
Organic reach was low (most early views were ads; viewers swiped away after 2–20 s). Test: **slot C (18:00 New York) is made as
the hook variant**, slots A and B stay exactly as before, so the two can be compared. Settings: `config/channel.json` → `experiment`.
- Applies to every slot C script dated on/after `experiment.from` (2026-11-30). `wots.plan` marks these with `"variant": "hook"`.
  Keep making slot C as hook variant after `experiment.to` too, until Hans decides (the evaluation task reports on ~14 Dec).
- Extra script fields: `"variant": "hook"`, `"hook"` (≤ 44 chars, ≤ 8 words, shown big in gold for the first 2.8 s, max 2 lines;
  a direct line that speaks to the viewer – a question or a recognisable moment, never clickbait, never a promise, never ALL CAPS),
  `"comment"` (one gentle question that invites a reply, ends with "?", ≤ 150 chars; posted as Metricool firstCommentText).
- Text: **50–78 words** (≈ 22–33 s). The FIRST spoken sentence lands the hook immediately (no slow scene-setting), then one clear
  thought, then an ending that flows back into the opening (repeat or echo the hook) so the Short loops. Title: phrase it as a gentle
  question where it is natural (≤ 90 chars). Every other content rule applies unchanged (belief framing, no promises, no pressure).
- textcheck/qc know the variant (word range, hook/comment fields, duration 18–40 s). Render: `wots/render.py` draws the hook (HOOK_Y).
- Subscribe outro stays on every video (Hans).

## Script file
`content/scripts/<date>-<slot>-<topic>.json`:
`{"id","date","slot","category","topic","title","core_idea","text","description","cta"}` (optional `"scene"` from the topic's scene list).
After it is scheduled, append one line with the same fields to `content/archive.jsonl` (the memory against repetition).

## Pipeline
- `python3 -m wots.plan` → which date/slot/topic is missing in the buffer + recent hooks/ideas per topic (avoid them).
- `python3 -m wots.textcheck content/scripts/<id>.json` → must print OK (length, banned claims, pressure language, invented quotes,
  belief framing, overlap with the archive, repeated openings/titles/core ideas). Rewrite until OK – never weaken the checker.
- Push to main → GitHub Actions `.github/workflows/render.yml` renders each new script (Kokoro voice af_heart, generative music,
  procedural visuals, captions, thumbnail), runs `wots.qc`, makes the contact sheet and publishes a release with tag = script id:
  `https://github.com/Hansieman-SM/whispers-of-the-soul/releases/download/<id>/<id>.mp4` (+ `_thumb.jpg`, `.meta.json`, `.qc.json`, `_sheet.jpg`).
  Rendering runs in 4 parallel shards; failed items go to the prereleases `render-logs-<shard>` (logs per id).
- Local render is also possible (`bash tools/get_models.sh; python3 -m wots.render content/scripts/<id>.json out/<id>`).
- Visual check: download `<id>_sheet.jpg` and LOOK at it: captions readable, inside the frame, nothing covering them, no artefacts,
  no black/empty frames. Reject and fix otherwise.
- `python3 -m wots.postdata <id> <id>` → exact Metricool payload: blogId, date (with the correct UTC offset for that day), info, and
  videoThumbnailUrl. Call Metricool createScheduledPost with blogId, date and info, after adding `"videoThumbnailUrl"` into the info object
  (works on this channel, tested 2026-11-08). If Metricool rejects it (VIDEO_THUMBNAIL_NOT_APPLICABLE), schedule without it.
  YouTube: type "short", madeForKids false, isAiGeneratedContent true (synthetic narration), category PEOPLE_BLOGS.
  Instagram: type REEL, showReelOnFeed true, isAiGenerated true. TikTok: PUBLIC_TO_EVERYONE, isAigc true, `title` REQUIRED (= script title).
  One caption for all three networks (no #shorts; base hashtags #spirituality #selfreflection).
- Times: `schedule.slots` in America/New_York (06:30 Inner Wisdom, 12:00 Soul Connections, 18:00 Beyond the Visible). Metricool gets the
  IANA zone per post, so daylight-saving changes are handled automatically.

## Daily run (scheduled task)
1. `git pull`. Pause switch. getBrandSettings: brand + channel check.
2. Failures: getScheduledPosts for the past 2 days and the next 8 (extendedRange). IMPORTANT: a provider with status ERROR but a
   `publicUrl`/`id` and detailedStatus "published with some warnings: Could not upload video thumbnail" IS PUBLISHED – never retry or
   re-create it (that would be a duplicate); just mark it published in state. Cause: custom thumbnails need a phone-verified channel.
   Any other provider in ERROR (no publicUrl), or PENDING > 30 min after its
   time: fix if possible (updateScheduledPost to a time ≥ 15 min ahead, same content) – max 2 attempts per post, tracked in state.
   If it needs Hans (disconnected account, permissions, limits), tell him exactly what to do.
   MIXED STATUS (e.g. YouTube PUBLISHED but Instagram/TikTok ERROR): NEVER updateScheduledPost that post – it could re-publish to the
   networks that already succeeded (duplicate). Instead create ONE new post with only the failed network(s), same media/caption, time
   ≥ 15 min ahead, after checking state + getScheduledPosts that no such retry post exists yet; record its id in state under
   `retries` of that script id (max 2 per network). Every post is per-network in state: `networks`, and per-network status where known.
3. Reconcile `state/posts.json` with Metricool (published / scheduled / failed).
4. `wots.plan` → write the missing scripts (normally 3: day +7), textcheck until OK, commit + push, wait for the Actions run
   (`gh` is not authenticated in scheduled sessions; poll `https://api.github.com/repos/Hansieman-SM/whispers-of-the-soul/releases/tags/<id>`
   with curl, max ~25 min). Retry a failed render once via a small fix + push. Still failing → do not schedule, tell Hans.
5. QC json pass + sheet looked at → schedule → save post ids in state → append to archive → commit + push.
6. Stock check: count scheduled future posts. Fewer than 15 → catch up (up to 9 scripts in one run).
6b. Long videos: make sure the long videos of the next 7 days exist and are scheduled (see "Weekly long videos"): write the missing
   script(s), longcheck, push, wait for render-long (poll the release API, max ~60 min), check QC + sheet, schedule, record in state.
7. Report: if everything is fine, end with one Dutch line `Whispers: N video's ingepland t/m <datum>, geen problemen.` (no push).
   If anything failed or needs Hans: SendUserMessage + PushNotification in Dutch: what failed, what was fixed, what he must do.

## Weekly long videos (16:9, built 2026-11-15 – Hans: "ja natuurlijk een lange video")
Three per week, YouTube only (type video, 1920x1080, custom thumbnail 1280x720, chapters in the description):
| Day (New York) | kind | what | time |
|---|---|---|---|
| Wednesday | `reflection` | new guided reflection/meditation, 3–6 sections, 1100–2200 words (≈ 9–14 min), af_heart, phrase captions | 20:00 |
| Friday | `music` | 60 min original calm music over a slowly moving scene (title card + subscribe card) | 21:00 |
| Sunday | `compilation` | the Shorts of the previous Sunday–Saturday back to back (blurred 16:9 backdrop), chapters per Short | 15:00 |
Script: `content/long/<date>-<kind>-<slug>.json` (`date` = publication date in New York):
- reflection: `{"id","date","kind","topic","title","thumbTitle","description","scene","sections":[{"heading","text"}]}` – every Content rule
  above applies (beliefs framed as beliefs, no promises, no pressure, no attributed quotes). Rotate topics over all three categories;
  never repeat a reflection topic within 6 weeks; vary the scene.
- music: `{"id","date","kind","title","thumbTitle","minutes":60,"scene","description"}` – vary scene and title every week.
- compilation: `{"id","date","kind","from","to","title","thumbTitle","scene","description"}` with from/to = the previous Sunday–Saturday.
Gate: `python3 -m wots.longcheck content/long/<id>.json` must print OK. Push → `.github/workflows/render-long.yml` renders
(`wots.long`, ~10–30 min per video), runs `wots.qc` (long branch) and makes the contact sheet; release tag = id, same URL pattern.
LOOK at `<id>_sheet.jpg` and the thumbnail. Then `python3 -m wots.postdata <id>` (no tag argument for long videos) → ONE Metricool
createScheduledPost (YouTube). Save the Metricool id in `state/posts.json` under the id (`"slot": "long"`). Keep the next long videos
produced at least 3 days before they go live; failed render → one fix, still failing → tell Hans, never schedule a failed video.

## Playlists (separate scheduled task "Whispers afspeellijsten", set up 2026-11-29)
Metricool cannot add videos to playlists, so a separate daily task does it through Composio (YouTube toolkit, connected account
alias `whispers-of-the-soul` = channel UCQm6OQ778XEs7kJ-SoCx_ug – NEVER the default account, which is Toet Toet). The production
task does not touch playlists. Playlists (public; create once if missing, ids stored in `state/playlists.json`):
| playlist title | what goes in |
|---|---|
| Inner Wisdom – Short Spiritual Reflections | Shorts slot A (topics inner-knowing, soul-purpose, acceptance, letting-go) |
| Soul Connections – Soulmates, Nature & Animals | Shorts slot B |
| Beyond the Visible – Angels, Dreams & the Spirit World | Shorts slot C (and the 2026-11-08 launch Shorts by their topic's category) |
| Guided Reflections & Meditations | long `reflection` |
| Calm Music for Sleep, Rest & Meditation | long `music` |
| Weekly Whispers – Calm Spiritual Compilations | long `compilation` |
Each video is added once (`state/playlists.json` → `added: {youtubeVideoId: playlistKey}`), only after it is published (YouTube
provider PUBLISHED or ERROR-with-publicUrl). YouTube video id = last part of the provider publicUrl.

## State
`state/posts.json`: `{"posts": {"<id>": {"date","slot","status": "scripted|rendered|scheduled|published|failed","release","metricoolId","plannerUrl","attempts"}}}`

## Status log
- 2026-11-08: pipeline live. Test publication trial-03 (Metricool 421032749, 21:30 Amsterdam). First stock of 21 Shorts scheduled 9–15 Nov
  (ids in state/posts.json). Daily scheduled task "Whispers dagelijkse productie" keeps the 7-day buffer.
- Planned (approved by Hans 2026-11-08): weekly long videos, 1920x1080 – A weekly compilation (Sun), B new long reflection/meditation (Wed),
  C 30–60 min calm music video (Fri). BUILT 2026-11-15 (wots/long.py, see "Weekly long videos"); first ones: 18 Nov reflection, 20 Nov music, 22 Nov compilation.
- 2026-11-08: launch set of 5 extra Shorts (Hans approved) 21:55–23:35 Amsterdam, slot 'S' ids 2026-11-08-S1..S5.
- 2026-11-08 21:30: first Short live (https://www.youtube.com/shorts/L6XgrruqbJw). Metricool reported 'published with warnings: Could not upload video thumbnail' → channel needs phone verification for custom thumbnails (asked Hans). Hans verified the phone at 21:46 – custom thumbnails should work from then on.
- 2026-11-09: Instagram + TikTok (whispersofthesoulchannel) connected to brand 7965951 (Hans). All 23 still-scheduled posts (9 Nov 18:00
  Amsterdam → 17 Nov) updated to YouTube+Instagram+TikTok (new Metricool ids in state). wots.postdata now builds all three networks.
- 2026-11-08 21:55: first post after verification published cleanly with custom thumbnail (lLVeCUmRBGI).
- 2026-11-13: Hans asked for a subscribe call at the end of every video. render.py now always shows `outroCta` ("Subscribe for daily whispers") under the slogan; applies to every newly rendered video.
- 2026-11-13: Hans approved re-rendering the 21 already-scheduled Shorts (13–19 Nov) with the subscribe outro (workflow_dispatch run 43379886132).
  All 21 Metricool posts updated in place (same times/captions, new media); new Metricool ids in state (`previousMetricoolIds` kept).
- 2026-11-29: Hans approved the hook-first A/B test (slot C hook variant, A/B unchanged). The 7 already-scheduled slot C Shorts of
  30 Nov–6 Dec (New York dates) were rewritten as hook variant (`previousTitle` kept in the script), re-rendered and their Metricool posts
  updated in place; the 6 Dec compilation was already rendered with the old versions (left as is). Evaluation scheduled task ~14 Dec.
- 2026-11-29: Composio YouTube account for this channel connected by Hans (account id `youtube_shiah-parky`, alias whispers-of-the-soul,
  verified channel UCQm6OQ778XEs7kJ-SoCx_ug). Six playlists created and all 72 published videos added (state/playlists.json).
  Note: Composio now marks this account as its default YouTube account – always pass the account explicitly.
