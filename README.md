# GTA 6 Clipped: chat spike detector

Listens to live chat on Kick and Twitch, learns each channel's normal chat speed,
and flags moments when chat suddenly explodes (laughing, "NO WAY", "clip it").
Each moment is logged with a suggested clip window and, optionally, sent to a
Discord channel on your phone.

The chat bot only reads public chat and never downloads video. The one exception is
**Lacy mode** (below), which cuts short segments from Lacy's own Twitch VODs because
his clipping programme allows it.

## What it records for each moment

| Field | Meaning |
|---|---|
| `onset_uk` | When chat started surging, UK time |
| `stream_offset_start` / `_end` | Where to cut in the VOD, e.g. `02:14:05` to `02:14:50` |
| `score` | How strong the moment was. Roughly: 3+ worth a look, 6+ strong, 10+ big |
| `peak_rate` vs `baseline` | Chat messages per second at the peak vs normal |
| `clip_mentions` | How many people typed "clip" |
| `sample` | The most repeated chat messages, which tell you what happened |
| `vibe` | Top hype words/emotes in the spike, spelling variants merged (LOOOL → LOL) |
| `vod_url` | Link to the VOD at the clip start (`?t=`), or empty if the VOD wasn't published yet |
| `status` | `candidate`, `low_score`, or `filtered_category` (streamer was not playing GTA) |
| `programme` | The clipping programme for that streamer, or empty if none |

Results go to `data/spikes.jsonl` (one line per moment) and `data/spikes.db` (SQLite).

## Install on the server

The server needs a **git clone** (not an `scp` copy) so it can auto-update. Clone it as
your normal login user (not root); the updater pulls with that user's GitHub access
(an HTTPS token saved by git, or a read-only deploy key for SSH).

```bash
ssh YOUR_USER@YOUR_SERVER_IP
git clone https://github.com/timzwang/spikebot.git ~/spikebot
cd ~/spikebot && sudo bash deploy/install.sh  # one command: packages, venv, service, auto-update
nano /opt/spikebot/.env                 # TWITCH_CLIENT_ID / TWITCH_CLIENT_SECRET
nano /opt/spikebot/config.json          # add channels + Discord webhooks
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.main --check
systemctl start spikebot
journalctl -u spikebot -f               # live log, Ctrl+C to exit
```

`install.sh` is safe to re-run and never overwrites an existing `config.json` or `.env`.
(`setup.sh` still works; it just calls `deploy/install.sh`.)

### What gets installed

| Unit | Does |
|---|---|
| `spikebot.service` | Runs the bot in the background from `/opt/spikebot`, starts on boot, restarts 10s after a crash |
| `spikebot-update.timer` | Every minute runs `deploy/auto_update.sh` |
| `spikebot-tokyo-girl.timer` | 06:47 UK daily: makes the Tokyo Girl edits (see below) |

`deploy/auto_update.sh` does `git pull --ff-only` in the clone. **Only if there are new
commits** it copies `spikebot/` to `/opt/spikebot`, updates the venv if `requirements.txt`
changed, and restarts the bot. A commit with a Python syntax error is refused and the bot
stays on the old code. `config.json`, `.env` and `data/` are never touched.

```bash
systemctl list-timers spikebot-update.timer   # next/last check
journalctl -u spikebot-update -n 50           # what the updater did
systemctl start spikebot-update               # check for updates now
sudo bash ~/spikebot/deploy/auto_update.sh --force   # redeploy even with no new commits
```

**Pause switch.** A file named `PAUSED` at the top of the repo, pushed to `main`, makes the
updater stop `spikebot.service` and `spikebot-tokyo-girl.timer` within a minute and hold every
deploy (no chat watching, clips, renders, posts or Claude API calls). Delete `PAUSED` and push
to resume: the next run redeploys and starts both again.

## Twitch keys (.env)

`TWITCH_CLIENT_ID` and `TWITCH_CLIENT_SECRET` are read from `/opt/spikebot/.env`
(template: `.env.example`, free keys at dev.twitch.tv/console). They override the
`twitch_client_*` fields in `config.json`. `.env` is gitignored: never commit it.

## config.json

- `channels`: `platform` is `kick` or `twitch`; `name` is the channel slug from the URL
  (kick.com/**adinross**, twitch.tv/**kaicenat**); `programme` is a note for yourself,
  `null` means no clipping permission. Optional `display` is the name shown in Discord
  (e.g. `"Adin Ross"`); it defaults to `name`.
- `require_category_contains`: moments are only alerted if the stream category contains
  this text. Kick category is read automatically; Twitch needs the Twitch keys
  (`.env`, see above), otherwise Twitch moments are never filtered.
- `min_score_to_alert`: raise to 5 if Discord gets too noisy, lower to 2 if too quiet.
- `impact` (**is it a real moment?**): a chat surge that only happened because the streamer asked
  chat something ("type 1 or 2", a poll, "spam W", "say hi"), or chat was busy with subs, a raid,
  giveaway entries (`!enter`) or bot commands, is not a moment. Such surges are saved with status
  `chat_prompt` but never alerted in #moments and never clipped (`chat_prompt_share`, default 0.45:
  that share of messages being answers / commands / sub-raid-greeting messages, with little hype and
  no "clip it"). Stream clips get two more checks after the speech is transcribed and **before any
  editing**: if the streamer turned to chat (or thanked subs / read an ad) just before the peak and
  nothing happened after it (no reaction words, nothing loud), the clip is skipped; with
  `ANTHROPIC_API_KEY` Claude then rates the moment 0-10 (funny / shock / skill / fail / rage /
  social vs chat prompt / thanks / ad / idle / just talking) and anything under `min_score`
  (default 5) or not a real moment is skipped (Haiku, well under 0.1p a clip; an API failure lets the clip
  through). Skips show on the progress bar as "low impact: ..." and the daily summary has a
  🧹 Filtered out line. `"impact": {"enabled": false}` turns it all off; `"ai": false` keeps only
  the free checks.
- `discord_webhook_url`: Discord server → channel settings → Integrations → Webhooks → New → Copy URL.
  This is #moments: clip moments only. Each alert is a coloured card (grey under score 3,
  orange 3 to 5, red above 5) with a "Watch moment" link straight to the VOD at the clip start,
  or the live stream if the VOD isn't published yet. Twitch VOD links need the Twitch keys (`.env`).
  Times in Discord show in each viewer's own time zone; the log shows UK time.
- `status_webhook_url`: a second webhook (e.g. #status) for bot health. Alerts: bot started/restarted,
  a streamer went live or offline (with category), a channel's chat disconnected for 5+ minutes
  and when it reconnects, Kick error 4001 (chat key rotated), disk under 20% free. The same alert
  is never repeated within 30 minutes. Twitch live/offline needs the Twitch keys (`.env`).
- `summary_webhook_url`: a third webhook (#daily-summary). At 22:00 UK time every day: moments
  per streamer and the top 3 by score for the last 24 hours, plus the server's CPU (average, peak
  and how long it was maxed out, sampled every 5 minutes). Maxed out for 2 hours or more in a day
  shows a ⚠️ "a bigger VM would help" line; otherwise "no upgrade needed".
- `detector`: tuning. `ratio` and `z` control sensitivity (higher = fewer, bigger moments);
  `pre_roll_s` / `post_roll_s` control how much footage either side of the reaction.

After editing `config.json` or `.env`: `systemctl restart spikebot`.

## Auto-watch (launch day: many streamers at once)

All Twitch chat now runs over a few shared connections (50 channels each), and live/category
checks are one Twitch request per 100 channels, so the bot can follow dozens of streams.

Turn on auto-watch with `DISCOVERY_MODE=true` in `.env` (needs the Twitch keys). Every 5 minutes
it looks up the biggest live **Grand Theft Auto VI** streams on Twitch (English, 3000+ viewers)
and reads their chat too, up to `max_channels` (40) on top of your `channels`. A stream that leaves
the top list or the GTA category is dropped after 30 minutes. #status gets one line when the
list changes; auto-watched streamers never send live/offline alerts.

- Auto-watched streamers have **no programme**: their cards say "check permission before
  posting", and nothing is ever downloaded from them (only a VOD link).
- Every moment is ranked against all moments from all streamers in the last hour
  ("Rank #2 of 14" on the card).
- #moments cap: at most `max_alerts_per_hour` (12) cards per hour from no-programme streamers;
  after that only a moment that beats every one already sent gets through. Programme streamers
  are never capped. Held-back moments are still saved (`data/spikes.db`, `alerted: false`).
- `discovery` block in `config.json`: `categories`, `languages` (`[]` = any), `min_viewers`,
  `max_channels`, `interval_s`, `drop_after_s`, `exclude` (logins never to auto-watch),
  `max_alerts_per_hour`. `--check` shows which streams it would pick right now.

## Lacy mode (Lacy clipping campaign)

Turns Lacy's GTA chat spikes into finished Shorts for the Lacy campaign (Reach / Content
Rewards). Off by default. It only ever touches `twitch.tv/lacy`.

**What it does**

1. When chat spikes on Lacy's stream, it asks Twitch (Helix Get Streams) for his category
   **right then**. Only `Grand Theft Auto V` and `Grand Theft Auto VI` count (exact match,
   `lacy.allowed_categories`). Anything else, or Twitch keys missing, means no clip.
2. About 5 minutes later (`vod_delay_s`, so the VOD has caught up) it cuts that moment
   (max 59s) from his Twitch VOD. It does not download the whole VOD.
3. Skips the clip if it shows a BRB/away screen (screen or facecam frozen), his camera is
   off (facecam black), the speech isn't English, or there's almost no speech, and if it isn't a
   real moment (chat only spiked because he asked chat something, thanked subs or read an ad, or
   Claude rates it under 4/10: see `impact` above). All before any editing.
4. Renders 1080x1920: **his facecam full-width in the top third for the whole clip**
   (trimmed to shape, never squashed), **gameplay in the bottom two thirds**, a short hook as
   on-screen text and captions (no facecam on screen: a 4:5 video of the whole frame instead). Captions only appear when they add something: lines that
   are just reactions ("bro", "no way", laughing) are cut, and if nothing meaningful is
   said there are no captions at all. No end card unless you ask for one. **No watermark,
   logo or "6" overlay** in Lacy mode.
   **No sound effects** (removed 20 Nov: only the stream's own sound).
   **Voiceover teaser** (off for every current campaign: they ban AI content) (version C, setting `opening`): the hook line is written by Claude
   from the transcript (5-14 words, the streamer's name, no banned words; else the clip
   title) and read by a free neural voice (`edge-tts`, Microsoft Edge voices, no key), or
   Google Cloud Text-to-Speech through the VM's service account if Edge fails (needs the
   Text-to-Speech API enabled; 1M characters a month free). Optional `clips.voice` in
   `config.json`: `edge_voice` (default `en-US-AndrewNeural`), `edge_rate` (`+8%`),
   `google_voice`, `engines`. If no voice works the teaser still plays with the line on
   screen (the card shows 🎞️ instead of 🎙️).
5. Title always contains "Lacy" and is neutral or funny (it never uses negative,
   mocking or drama words; see `TITLES` / `BANNED` in `spikebot/lacy.py`). Description
   includes `#Lacy #Shorts`.
6. Thumbnail is a frame from that clip (near the chat peak). It's compared with every
   earlier thumbnail and a different frame is picked if it looks too similar.
7. Renders **3 variants (A/B/C)** with different colour grade, pacing (clip length and jump
   cuts), text style and hook/title, and posts them in #ready-to-post for approval (see
   "Approval in Discord" below). Check for story spoilers/cutscenes (Rockstar policy) before
   approving. **Nothing is uploaded until you press Approve** (`LACY_AUTO_UPLOAD` is ignored).

On approval the bot uploads to YouTube (inside the posting window, max
`LACY_MAX_UPLOADS_PER_DAY` a UK day; extra approvals queue for the next slot), sets the
thumbnail, posts the Instagram Reel (if set up), appends a row to
`/opt/spikebot/logs/lacy_submissions.csv` for Content Rewards, and puts the TikTok file +
caption in #tiktok-queue with the `lacy posted` command. Live links are replied in the clip's
thread. After posting on TikTok, log the link so the CSV has all three platforms:

```bash
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.lacy posted 20261119-061502 \
  --tiktok https://www.tiktok.com/@gta6.clipped/video/...
```

The CSV has `tiktok_url` and `instagram_url` columns (older files are upgraded in place).
`lacy list` shows `NOT YET ON: TikTok` for any Short still missing a platform.

**Setup**

1. `.env`: `LACY_MODE=true`, `LACY_MAX_UPLOADS_PER_DAY=3`, Twitch keys (required), and the
   YouTube keys below. `.env` values override the `lacy` block in `config.json`.
2. YouTube keys: in Google Cloud Console enable **YouTube Data API v3**, create an OAuth
   client of type **Desktop app**, put its id/secret in `.env` as `YOUTUBE_CLIENT_ID` /
   `YOUTUBE_CLIENT_SECRET`, then get the refresh token (saved into `.env`, not printed):

```bash
ssh -L 8765:127.0.0.1:8765 YOUR_USER@YOUR_SERVER_IP
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.youtube auth --env .env
```

   Open the link it prints on your laptop and sign in as the channel's Google account.
3. Facecam position: `lacy.facecam` is the box around his camera as fractions of the
   frame (`x`, `y` = top-left, `w`, `h` = size). The default is the top-left quarter. Check
   it against a real clip (any Lacy VOD segment saved as an mp4) and adjust:

```bash
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.lacy layout clip.mp4 --out /tmp/check.jpg
```

4. `systemctl restart spikebot`, then `--check` shows "Lacy mode ON" and whether ffmpeg,
   yt-dlp, faster-whisper and the YouTube keys are present.

Notes: YouTube only shows custom thumbnails once the channel is phone-verified; until then
the upload still works and the review card says the thumbnail wasn't set. A Google Cloud
project that hasn't passed YouTube's API audit can only upload **private** videos (#25).
Clips live in `data/lacy/jobs/<id>/`; the cut segment is kept while the clip is in review
(Redo/Feedback re-render from it) and deleted once it is posted, rejected or expired.
The Whisper model (~150 MB) downloads on the first render.

## Clipping campaigns (who gets clipped, and each campaign's rules)

Every campaign you've joined is listed in `spikebot/campaigns.py` (`CAMPAIGNS`), with the rules from
its page. The bot adds them to the channels it watches itself, so **the live `config.json` doesn't need
editing** when a campaign is added. `/campaigns` in Discord shows them all.

| Streamer | Where | Campaign | Pays | Posts to | Must have |
|---|---|---|---|---|---|
| Kai Cenat | twitch.tv/kaicenat | Content Rewards (Clipped & Shipped) | $10K pool by views (750K total views min) | YT, TikTok, IG | #KaiCenat; his GTA 6 marathon only; Kai the main focus |
| YourRAGE | twitch.tv/yourragegaming | Reach | $5K pool (500K min) | YT, TikTok, IG | #yourrage; Rage's name in the caption; Rage the main focus; no logos / AI |
| Clix | twitch.tv/clix | Reach | $5K pool (400K min) | YT, TikTok, IG | #Clix; his name in the caption; no logos / AI |
| Dasgasd3m | kick.com/dasgasd3m | Content Rewards (Ruckus) | $2 / 1K views | YT, TikTok only | GTA 6 account; 1 hidden requirement: check it on the campaign page |
| Bobby Vanriper | twitch.tv/bobby_vanriper | Content Rewards (Clipping Nation) | $1.50 / 1K | YT, TikTok, IG | #bobbyvanriper + twitch.tv/bobby_vanriper in the caption; no AI; likes visible; Submit Demographics ticket at 1,500 views |
| KreekCraft | twitch.tv/kreekcraft | Content Rewards (ClipLaunch) | $1 / 1K | YT, TikTok, IG | his stream overlay in every clip (the whole frame is kept); CTA to his stream |
| BrettLiftsXP | twitch.tv/brettliftsxp | Content Rewards (Funnel Clips) | $2 / 1K TikTok, $0.50 IG/YT | YT, TikTok, IG | recent streams only; 1 hidden requirement + doc |
| Lauren Hamden | twitch.tv/laurenhamdenn | Reach | $1.50 / 1K (10K min) | TikTok, IG | **off**: pays only accounts dedicated to her, with her link in the bio |
| Lacy, Adin Ross, Seal | | | | YT, TikTok, IG | as before |

What the bot does with the rules:
- **Captions**: every campaign's required hashtags/mentions and a "watch X live on Twitch: link"
  line are added to the YouTube description and the TikTok/Instagram captions. **Calls to action are
  never put in the video** (no "follow" end card). Edit caption refuses a caption without the tags.
- **Platforms**: a clip only goes to the platforms its campaign pays on (Dasgasd3m: YouTube + TikTok).
- **No AI content**: every Reach and Clipping Nation campaign bans AI-generated content (Reach removes
  you from *all* its campaigns for it), so the AI voiceover teaser is off for every campaign
  (`ai_allowed: false`).
- **KreekCraft** (`layout: "full"`): the whole stream frame is kept in a 4:5 video so his overlay stays in.
- **Budget**: every 30 min the bot reads each campaign page (`curl_cffi`). When a Content Rewards
  campaign isn't `active` any more, its budget is spent, or a Reach page stops saying *Live*, that
  streamer gets **no more clips**: queued and waiting clips are cancelled, open review items closed
  (approved ones still post) and #status says so. `/campaigns end:<name>` / `resume:<name>` does it by
  hand. State: `data/campaigns/state.json`.
- Switch one off in `config.json`: `"campaigns": {"clix": {"enabled": false}}` (any field can be
  overridden there, or a new campaign added the same way).

**ClipUp (logo campaign)**: $0.30 per 1K Tier-1 views for ClipUp's logo on screen for the whole clip. It
goes top-right on clips of streamers whose own campaign doesn't ban logos (Kai Cenat, Adin Ross, Seal,
Dasgasd3m, Bobby, KreekCraft, Brett) with `#gta6 #Clipup` added; **never** on Lacy, Clix or YourRAGE (Reach
bans logos of any kind). Review cards show 🏷️ ClipUp logo. Logo file: `spikebot/brand/clipup_logo.png`
(their sign, from their Drive). Off: `"campaigns": {"clipup": {"enabled": false}}`. It stops when its budget
runs out. For Instagram, ClipUp wants the analytics uploaded at min views (forms.gle/3pwRKfejyz79vKtAA).

**Brett** clips need his face (no facecam = no clip) and tag @BrettLiftsXP; join whop.com/clips-by-jai and put
his Twitch + YouTube links in the bio. **Dasgasd3m** captions say "Sponsored" (their disclosure), original
audio only; his campaign stops taking clips after 19 Dec 23:59 Pacific.

Things only you can do: join each campaign on Content Rewards/Reach, submit every post link within
30 minutes, check the hidden requirements on the Dasgasd3m and BrettLiftsXP pages, and for Bobby open
the Submit Demographics ticket at 1,500 views. **Check the `kreekcraft` and `brettliftsxp` channel logins**
(they weren't on the campaign pages).

## Stream clips for the campaign channels

The same pipeline as Lacy mode, for **every campaign above** and every channel in `config.json`
`channels` that has a `programme`, plus channels you cleared yourself in `clips.allow`.
On by default; `CLIPS_MODE=false` in `.env` switches it off. Any other `"programme": null`
channel (and auto-watch channels) never gets clips.

- **Only the day's best**: each streamer gets at most **4 clips a UK day** (`max_renders_per_day`; it was
  10 until 25 Nov: more than anyone can review, and every clip costs API calls and CPU), and they are the
  best-rated moments of the day, not the first four (`spikebot/picker.py`). A moment
  that clears the streamer's usual top-4 score (from the last 7 days) is made straight away; weaker
  ones wait (`standby`) and fill the slots left when the stream ends or after 23:00 UK, best first.
  Without history yet, a moment waits 20 min for better ones first.

- Chat spike -> the category is checked **right then** (Kick channel info / Helix): only GTA V
  or VI (Kick's "GTA V"/"GTA VI" names too). Gambling and anything else: no clip.
- **Highlights without chat** (`spikebot/highlights.py`, `HIGHLIGHTS_MODE`, on by default): every
  10 min the bot reads the newest VOD *audio* of each clip streamer and turns the loudest moments
  (shouting, laughing, crashes) into clip jobs too, max 2 per stream-hour, only while the stream
  was in GTA, never near a chat-spike clip. Job ids end in `-a`.
- A 150 s sample around each moment is cut from the VOD (`sample_before_s` / `sample_after_s` /
  `sample_s`); the editor picks the Short from inside it and **never starts or ends mid-word or
  mid-sentence**. Kick often publishes the VOD only when the stream ends, so a job without one
  waits (`waiting_vod`, checked every 10 min for up to 14 h) instead of failing.
- **Layout**: with a facecam it sits on the top third, gameplay below (1080x1920). **No facecam = no
  facecam panel**: the whole stream frame, nothing cropped off, in a **4:5 (1080x1350)** video with the
  hook in the band above the picture and the captions in the band below.
- **The facecam is found automatically** in each clip (the face that stays put), unless you set a
  box for that streamer. If the box shows no face, the clip is made 4:5 without one. To check, with no file needed (grabs a few seconds of the live stream):

```bash
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.lacy layout --streamer adinross --out /tmp/check.jpg
```

  It writes the Short's layout plus `/tmp/check_frame.jpg` (whole frame, box + grid). To fix a box:
  `"clips": {"streamers": {"adinross": {"facecam": {"x": 0.75, "y": 0.0, "w": 0.25, "h": 0.3}}}}`.
- Same review as Lacy: 3 variants in #ready-to-post (labelled with the streamer's name).
  **Captions are always on** for stream clips, in **TikTok's own text style**: TikTok Sans (bundled,
  `spikebot/fonts`), white on a see-through dark box over the gameplay (`text_box`; plain outline on the
  4:5 black band), the hook as black text on a white box. Nothing moves, pops or fades; each line stays
  1.5 s after it's said (the hook too) so it can be read.
  **No sound effects** on any clip or edit. Titles, post captions and a short on-screen hook (the
  setup, never the payoff) are written by Claude from what was actually said (with
  `ANTHROPIC_API_KEY`), templates otherwise. The prompt asks for a curiosity gap, stakes or a line he
  actually said, never a flat summary like "Lacy takes on another security job in GTA 6".
- **Never too dark**: each clip's brightness is measured once (`look.json`); no grade may lower the
  brightness or push contrast past 1.12, there's no vignette, and dark footage (night, dark rooms) is
  brightened with a gamma lift. A/B/C only try the bright grades (natural, clean, punchy, vivid, warm,
  cool); moody / muted only when you pin them.
- Each streamer has its own daily cap (`max_uploads_per_day`, default 3) and its own
  submissions CSV: `logs/<channel>_submissions.csv`. Job ids are `<channel>-YYYYMMDD-HHMMSS`.

## Nudity check

Every rendered version (clips and edits) is scanned with NudeNet (`spikebot/safety.py`) before
it reaches #ready-to-post: anything with nudity (or a sustained sexual close-up such as strip-club
or twerking framing) is **deleted and never shown**; #announcements says what was blocked. It is
checked again right before posting, and nothing posts if the check can't run. Tokyo Girl / trend
edits never use trailer shots that were flagged. Stream clips get a quick 1 fps pre-check of the
downloaded VOD segment first: clear exposed nudity near the chat peak (e.g. a strip club) = the
clip is skipped before any rendering (bikinis and anything outside the clip window are left to the
full check). Manual check: `venv/bin/python -m spikebot.safety scan VIDEO`.

## TikTok auto-post

After Approve, stream clips go to YouTube, Instagram **and TikTok** automatically. Silent edits
(Tokyo Girl, trending sounds) go to your **TikTok inbox as drafts**: open TikTok, tap the
notification, add the sound, post (the sound has to be added in the app for the edit to count on
the sound's page). Until TikTok audits your app, public direct posts aren't allowed, so clips also
arrive as inbox drafts; after the audit they post straight to the profile.

Setup, once:
1. developers.tiktok.com > Manage apps > Connect an app. Add **Login Kit** and **Content Posting
   API** (turn on Direct Post), scopes `user.info.basic`, `video.upload`, `video.publish`, and a
   redirect URI on a site you control (e.g. your GitHub Pages URL).
2. `.env`: `TIKTOK_CLIENT_KEY`, `TIKTOK_CLIENT_SECRET`, `TIKTOK_REDIRECT_URI`.
3. Consent (saves `TIKTOK_REFRESH_TOKEN`, never printed), then check:

```bash
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.tiktok --env .env auth
```

```bash
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.tiktok --env .env check
```

4. For public direct posts, submit the app for TikTok's audit (Content Posting API > Apply).
`TIKTOK_MAX_PER_DAY` (15) caps posts per UK day; `"tiktok": false` in `review.modes.<mode>`
turns TikTok off for that kind.

## #updates

Every change to the bot, one short line each, grouped by day. The bot creates a read-only
`#updates` channel if there isn't one (needs **Manage Channels**; or set
`review.updates_channel_id`) and posted all past updates there once. New ones appear after each
deploy. The list lives in `spikebot/updates.json`.

## #announcements

New rules, what the rule compiler built, videos going live, blocked videos and what a deploy
changed go to the server's channel with "announcements" in its name (or
`DISCORD_ANNOUNCEMENTS_CHANNEL_ID`). #status keeps bot health only.

## Instagram Reels (auto-post) and the TikTok folder

After you approve a clip in Discord (see "Approval in Discord"), for Lacy Shorts and any mode
set to auto-post Instagram:

1. **TikTok:** the file is copied unchanged to `exports/tiktok/lacy_<id>.mp4` with
   `lacy_<id>.txt` (caption) beside it. Upload by hand, then log it with `lacy posted ID --tiktok URL`.
   Files older than 14 days are deleted (`instagram.tiktok_keep_days`).
2. **Instagram:** posted as a Reel through the Instagram API (graph.instagram.com):
   - the video goes to your private bucket (`VIDEOS_GCS_BUCKET`) and Instagram gets a
     signed link that works for 60 minutes; the copy is **deleted right after publishing**
     (or failing);
   - container (`media_type=REELS`) > wait until `FINISHED` > `media_publish`;
   - the caption uses a **different hook from the YouTube title** (`HOOKS` in
     `spikebot/instagram.py`, same banned-word rules as titles) plus GTA hashtags (5 at most, Instagram's limit; campaign-required tags are always kept)
     (`#Lacy #GTA6 #GTAVI #GTA6Clips #GTA6Gameplay`; GTA V clips get `#GTA5` ones);
   - **max 3 Reels a UK day** (`IG_MAX_REELS_PER_DAY`) inside the Instagram posting window.
     Over the cap, the Reel waits and the bot posts it when the cap and window allow. A failed post is retried hourly, up
     to 3 tries, with an alert in #status;
   - each attempt is logged to `logs/instagram_posts.csv`
     (`posted_uk, status, job_id, mode, instagram_url, media_id, hook, error`) and the Reel
     link is added to `instagram_url` in `logs/lacy_submissions.csv` for Content Rewards.
3. **Token:** Instagram Login (`IGAA...`) tokens last 60 days. The bot refreshes it every 50 days
   (`refresh_access_token`) and writes the new one back into `.env` (it always reads the
   token from `.env`, so no restart is needed). If a refresh fails, #status gets an alert
   and it retries every 6 hours. Unified login
   (`EAA...`) tokens don't expire by default and are checked once a day instead.

**Setup (once)**

1. The Instagram account must be a **Professional** account (Creator or Business). Switch in
   the Instagram app: Settings > Account type and tools.
2. At developers.facebook.com create an app with the **Instagram API** use case. Under App
   roles > Roles add the Instagram account as an **Instagram Tester** and accept the invite in
   the Instagram app (Settings > Website permissions > Apps and websites > Tester invites). The
   app can stay in Development mode because it only posts to your own account.
3. Get a token. New apps only get **API setup with Unified login** (Facebook Login for
   Business). Its tokens start with `EAA` and work on graph.facebook.com; the bot picks the host
   from the token. In Use cases > Instagram API > Customize > API setup with Unified login:
   - the login configuration must include `instagram_basic`, `instagram_content_publish` and
     `business_management`. The Unified login editor doesn't offer `business_management`: add
     the **Facebook Login for Business** product, then edit the same configuration under
     Facebook Login for Business > Configurations;
   - **2. Generate access tokens** > add the Instagram account > generate the token;
   - `python -m spikebot.instagram check` then lists the Instagram accounts the token can use,
     with the id to put in `IG_USER_ID`.
   These tokens don't expire by default, so the bot checks the token daily instead of
   refreshing it and alerts #status if it stops working. (Older apps that still have **API
   setup with Instagram login** give `IGAA...` tokens: graph.instagram.com, refreshed every 50
   days as described above.)
4. In `/opt/spikebot/.env`: `IG_USER_ID=...`, `IG_ACCESS_TOKEN=...` (and `VIDEOS_GCS_BUCKET`,
   see "Finished videos on your phone"). Then check and restart:

```bash
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.instagram check
sudo systemctl restart spikebot
```

Other commands:

```bash
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.instagram retry            # post waiting Reels now
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.instagram retry 20261119-061502
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.instagram refresh          # refresh the token now
```

Set `INSTAGRAM_AUTO_POST=false` to pause auto-posting (TikTok export carries on). Reels
use the same file as YouTube: 1080x1920 H.264/AAC, under 60 s, no watermark.

## Tokyo Girl mode (TikTok / Instagram campaign edits)

Makes short, **silent** GTA 6 edits for the Tokyo Girl sound campaign, which you post by
hand. On by default, 4 a day (`TOKYO_GIRL_PER_DAY` in `.env`, or `tokyo_girl.per_day`).
**No on-screen text**: Tokyo Girl and trending-sound edits are always clean (`text_level` none;
no captions, story cards or hook box), whatever a rule or preset says.

**What each edit is**

- **1080x1350 (4:5)**, 15-30 s, **no audio track at all**. Add the official "Tokyo Girl" sound in
  TikTok/IG. **Cuts follow the real song**: in #inspiration paste the TikTok sound link
  (on the sound's page: Share > Copy link; `name: tokyo-girl` optional), or write `sound:`
  before a link to any TikTok/Reel/Short that uses it (only its audio is pulled, the video is
  thrown away), or upload an audio file (or put it in `/opt/spikebot/data/music/`). If
  TikTok won't hand over the sound page's file, the bot says so: use the `sound:` way. The bot finds its beats and
  the drop (librosa), starts the edit one bar before the drop (the logo intro fades away
  exactly on it) and every card says **where to start the sound** in the app, e.g. "start
  it at 0:42". Tokyo Girl edits **only** use the Tokyo Girl song: a sound titled
  "Tokyo Girl", or anything posted with `name: tokyo-girl` (`tokyo_girl.song` changes the
  name). Any other sound is saved as a trending sound and never touches these edits.
  A sound saved as "original-sound" can get its real name (the beat map is kept and edits that
  used the old name still find it):
  `cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.music rename original-sound Dragonfly`. No
  Tokyo Girl song yet = an even 120 BPM grid. The song itself is only measured, never put in the file.
- **Rendered with Remotion** (motion design) when it's installed: eased push-ins and
  drifts, spring punch-ins with motion blur, eased flashes, words popping in one by one,
  the logo resolving from blur and scaling away into the edit, film grain, vignette,
  cinema bars. Installed automatically on deploy (`deploy/setup_remotion.sh`: Node 22,
  `npm ci` in `remotion/`, Remotion's headless Chrome; about 500 MB disk). About 2 minutes
  per 15 s edit on the VM. If Remotion isn't there or a render fails, the ffmpeg renderer
  is used, so an edit is never lost. Force one with `tokyo_girl.engine`: `auto` (default),
  `remotion` or `ffmpeg`. Tokyo Girl / trend / comparison edits render at **60 fps when every clip in
  the edit really is 60 fps** (official videos are downloaded at 60 fps when Rockstar offers it), else
  30 fps: doubling 30 fps trailer frames to 60 stuttered on TikTok, and real interpolation costs about
  10 CPU minutes per version. CRF 18. Stream clips: 1080p60 is picked when the stream had it, and the
  clip keeps the VOD's own rate up to 60. A Remotion render that prints nothing for 5 min, or runs over
  40 min, is killed and falls back to ffmpeg. `tokyo_girl.remotion_concurrency` sets frames
  rendered in parallel (default: half the CPUs, max 4).
  `remotion_cache_mb` sets Remotion's decoded-frame cache; `remotion_tmp` (e.g. `/dev/shm/spikebot-remotion`)
  renders in a RAM disk (media is copied there per render). Several renders at once (e.g.
  multiple `/trend`) split the frame slots and cache evenly instead of each taking all of it. Remotion is free for individuals and teams of up to 3.
- Footage: only official Rockstar GTA VI trailers and screenshots. No stream clips, no
  voices or dialogue. Vice City views, cars, Jason & Lucia.
- Big on-screen text telling a short story (news, theory, meme or Jason & Lucia joke),
  always ending in a question to get comments. Stories that mention the launch date only
  run before 19 Nov 2026; "it's out" ones only after. List them with `stories`.
- No logo, watermark or channel name. Rockstar's logo intro and end cards are cut off
  (`trailer_head_s` / `trailer_tail_s`) and very dark shots (title cards) are skipped.
- Saved as `/opt/spikebot/exports/tokyo_girl/<date>_<time>-N_<kind>_<story>.mp4` plus a
  `.txt` with both captions:

```
IG: <hook> Song: Tokyo Girl by @PassiveBand #GTA6
TikTok: <hook> Song: Tokyo Girl by @Passive #GTA6
```

The `<hook>` is the story's hook plus its question, e.g. "Leonida looks insane. Which spot
are you visiting first?".

**On your phone**: each edit arrives in #ready-to-post as **3 variants** (different story/hook,
cut speed, grade, text style) for approval (see "Approval in Discord"). Approved edits go to
#tiktok-queue with both captions and are copied to `exports/tokyo_girl/`. They stay silent:
add the official sound in the app.

**When**: `spikebot-tokyo-girl.timer` runs at 06:47 UK and tops up to `per_day` edits for
that UK day (running it again the same day does nothing). Since 25 Nov `per_day` is **1** (it was 4 in
launch week): stream clips earn the money, trailer edits are the side line. The auto-update installs the
timer by itself; `install.sh` does too.

**Footage** lives in `/opt/spikebot/data/rockstar_media/`, a shared library of official
Rockstar media (not only for Tokyo Girl). Old configs that say `data/tokyo_girl/media` use
the new folder automatically unless the old one already has files. Once a week it tries to download the official media: images from
`rockstargames.com/VI/media` and the trailers from the Rockstar Games YouTube channel
(video only, 1080p max; anything not uploaded by Rockstar is refused). If the media folder
has no usable shots, `make` and the daily run fetch first; if there is still nothing, `make`
exits with an error and the daily run makes no review items (rather than failed ones). Google Cloud IPs
are sometimes blocked by YouTube, so if `scan` shows few shots, download the screenshots
and trailers yourself from rockstargames.com/VI/media and copy them in:

```bash
gcloud compute scp ~/Downloads/*.jpg YOUR_VM:/tmp/ && \
  gcloud compute ssh YOUR_VM -- 'sudo mv /tmp/*.jpg /opt/spikebot/data/rockstar_media/ && sudo chown -R spikebot: /opt/spikebot/data/rockstar_media'
```

Tags come from file names (`jason`, `lucia`, `vice`, `beach`, `car`, `chase`, ...). To tag
parts of a trailer, skip a file or cut out a part, create
`/opt/spikebot/data/rockstar_media/tags.json`:

```json
{
  "Grand_Theft_Auto_VI_Trailer_1_trailer_QdBZY2fkU-0.mp4": {
    "ranges": [{"start": 20, "end": 31, "tags": ["cars"]}, {"start": 60, "end": 75, "tags": ["couple"]}],
    "exclude": [[88, 95]]
  },
  "some_screenshot.jpg": {"skip": true}
}
```

**Commands** (run in `/opt/spikebot` as `sudo -u spikebot venv/bin/python -m spikebot.tokyo_girl ...`):

| Command | Does |
|---|---|
| `fetch` | Download official media now, then `scan` |
| `scan` | Analyse new files (shot cuts, letterbox) and print shots per tag |
| `make -n 3` | Make 3 edits now (on top of the daily ones) |
| `make --story lucia-boss` | Make one edit with a specific story |
| `stories` | All stories; LIVE = usable today |
| `deliver` | Send any edits that didn't reach #ready-to-post (or `deliver FILE.mp4` to resend one) |
| `daily` | What the timer runs |

Or copy today's edits straight to a laptop:

```bash
gcloud compute scp --recurse "YOUR_VM:/opt/spikebot/exports/tokyo_girl/$(date +%F)_*" ~/Downloads/
```

Before posting: watch it once (check nothing looks like a story spoiler), add the Tokyo
Girl sound in the app, paste the matching caption line from the `.txt`.

## Approval in Discord (#ready-to-post bot)

Every clip from every mode (Lacy, Tokyo Girl, and the stream-clip editor later) waits for
your approval. **Nothing is posted anywhere until you press Approve.**

**What you see in #ready-to-post**: **one board message** listing every video waiting for review
(stream clips first, then trailer edits; soonest to expire first within each). When a new video arrives and other messages have pushed the board up,
it is re-sent at the bottom (so you see it and get a notification). Under its title a small line
says what happened to the last 24 h of stream clips, e.g. `Clips (24 h): 2 made · 1 on the way ·
9 not used: low impact ×5, 🔞 nudity on screen ×2, BRB/away ×2`. Old failed/skipped progress
messages are deleted from the channel when the bot starts. Pick one in its drop-down and it **expands in that same message**: its
**3 preview videos A/B/C**, one header line (streamer · category · VOD time · id), then a single box with
🟢 A | 🔵 B | 🟠 C side by side as columns (length, the sound and where to start it, or the
clip title; 🎙️ marks the voiceover teaser), then the buttons. Captions and hashtags are in
#tiktok-queue after approval, not on the card.
A is the look you approve most, B is built on one of your most-approved #inspiration
presets of that kind (rotating), C is **🧪 experimental** (settings it has tried least) so you
keep seeing new ideas. On stream clips C also **opens with a voiceover teaser**: the clip's
big moment (the loudest reaction just before chat peaked) plays first for 2.5-4.5 s while an
AI voice reads a hook ("Lacy thought this heist was easy..."), shown on screen too, then a
white flash into the clip itself (only for campaigns that allow AI content: none of the current
ones do). Buttons work in place and the board is edited as clips arrive, re-render and close:
no new message per clip (Collapse closes it; `"review": {"board": false}` brings back the old
one-message-per-clip cards).

| Button | What happens |
|---|---|
| **Approve A/B/C** | That version is posted: YouTube Shorts + Instagram Reels automatically (posting windows and daily caps; queued if needed), TikTok file + caption to #tiktok-queue. Live links are replied in the thread. |
| **Redo** | 3 new variants (avoiding the looks you just saw). |
| **Reject** | Dropped; files deleted. |
| **Feedback** | Pick a variant, type notes in your own words, it is re-rendered and posted in the thread for approval. The re-render changes only what you asked for: Tokyo Girl / trend edits keep **exactly the same clips** in the same order (the card says "🎞️ Same clips as B1") unless you ask for new ones, and "switch the song to impulsive" cuts that edit to any sound in the music library (later re-renders keep it). With `ANTHROPIC_API_KEY` set, Claude reads the notes (anything: "too much text", "feels cheap", "darker and slower", a new hook in quotes); anything you say should apply *from now on* is also saved as a rule (see `/feedback`). Without a key the rule parser understands: bigger/smaller text, text higher/lower/middle, faster/slower, more/less colour or contrast, warmer/cooler, a colour, a font, no flashes / add zoom / add flash, no captions / less text / full captions, logo intro, end with a CTA / a question, and `hook: new wording`. The reply says what changed and what it can't do yet. |
| **Edit caption** | Change the YouTube title and IG/TikTok captions before approving (Lacy rules still checked). The burned-in hook only changes via Feedback `hook: ...`. |

Unapproved clips **expire 48 hours** after their latest round (buttons grey out, files deleted).

Posting rules (`config.json` `"review"` block): windows `07:00-23:00` YouTube and
`08:00-22:30` Instagram (UK time), `youtube_max_per_day` 6 (all modes; Lacy also keeps its own
cap), Instagram cap `IG_MAX_REELS_PER_DAY`. Failed uploads retry 3 times, then #status is told.
Tokyo Girl edits are **silent**, so all three platforms go to #tiktok-queue by default (add the
official Tokyo Girl sound in each app). To auto-post them anyway set
`"review": {"modes": {"tokyo_girl": {"auto": ["youtube", "instagram"]}}}`.

**Learning**: every approve / reject / redo / feedback / caption edit goes to
`data/style_profile.json`. `/style` shows what variant A uses now per mode, the approval
counts, recurring feedback and presets ranked by approvals. Pin a setting with
`/style setting:font value:montserrat` (all variants then use it); `value:auto` unpins.

**`/help [category] [search]`**: every slash command, review button and #inspiration action with
a one-line explanation and how to use it, grouped by category (style & rules, making & stopping edits,
presets, review buttons, channels, server). `/help category:Presets` shows one group;
`/help search:caption` finds commands by any word. Only you see the reply. New commands must get a line
in `spikebot/help.py` (a test fails otherwise).

**`/trend [song] [per_song]`**: trailer edits cut to your **trending sounds** (every sound
saved from #inspiration except the Tokyo Girl song; `song:` picks one, `per_song` 1-3). Same
official Rockstar footage, styles and 3 versions as the Tokyo Girl edits, but labelled
"Trending sound", with plain GTA captions and no Tokyo Girl credit. Silent: each card says
which sound to add in the app, where to start it, and links the sound. Each edit is
cut to fit inside the sound (a short sound gives a shorter edit, keeping the hook and the
question). On the server: `python -m spikebot.tokyo_girl trend [--song NAME] [-n N]`.
Approved ones are also copied to `exports/trend/`.

**Automatic:** the bot also makes one trending-sound edit at **18:40 UK**
every day (`review.trend.times`, a list of UK times; it was four a day until 25 Nov;
`review.trend.enabled: false` turns it off), rotating through
your sounds (least used first, newest wins ties). If the bot was down, only the latest
missed slot runs. These never count towards the Tokyo Girl daily edits.

**Live progress:** every long job shows a message with a rounded progress bar (the bot uploads
its pieces once as its own emojis; a text bar if that fails), the time so far and about how long
is left, updated every 2 s (less often when several bars share a channel, to stay inside Discord's
edit limit): renders (Lacy clips, Tokyo Girl, trending sounds, redos) in #ready-to-post,
#inspiration analysis in its thread, sound downloads under your message. It disappears when
the job finishes (the review card or reply replaces it) or is skipped (BRB, not English, low
impact, nudity on screen, VOD not there yet). #ready-to-post only ever holds clips: a failure
there is removed and reported in #status instead (bars in a command's own channel keep the
reason). A clip still waiting for its VOD shows no bar until the footage has downloaded.

**Cancelling (`/cancel`):** every progress bar shows a run id (e.g. ``run `a1b2c3` ``) and a
**Cancel** button. `/cancel` on its own lists what's running, including queued re-renders
(`q-<clip id>`); `/cancel run:a1b2c3` stops one (autocomplete lists them), `/cancel run:all`
stops everything. Only approvers can cancel. A cancel stops just that run: in a batch (Tokyo
Girl daily, several trend edits) the next edit still goes ahead. The clip is marked
`cancelled` (no failure alert), the half-rendered files are deleted and finished rounds stay
reviewable. A worker that doesn't stop within 30 s (stuck in Whisper, say) is killed together
with its ffmpeg/Chrome. Queued Lacy jobs (still waiting for the VOD) can't be cancelled until
they start rendering.

**Stats channels:** a **📊 Stats** category at the top of the server with locked voice
channels whose names show live numbers: live streamers (of those watched), moments today,
waiting for review, approved today, total views / likes / followers, bot uptime and the GTA 6
countdown (to the minute, to the UK unlock at 00:00 GMT Thu 19 Nov, then time since launch).
The bot creates them itself and checks them every minute; each channel is renamed at most once
per ~5 minutes (Discord allows 2 renames per channel per 10 minutes). `/stats` refreshes now
(still within Discord's limit). It needs **Manage Channels**; without it #status says so.

- **Live streamers** count a channel as live from a live/offline lookup in the last 10 minutes
  (Twitch Helix, Kick channel info; auto-watched streams are live as soon as they're added).
  A channel with no recent lookup (no Twitch keys, Kick blocked by Cloudflare) counts as live
  only if its chat was busy in the last 5 minutes, and the name says how many are
  `unchecked`. Failed lookups are logged as warnings (`journalctl -u spikebot | grep "live status"`).
- **Views / likes / followers** add up the platforms the bot can read, shown in brackets
  (`YT+IG`). YouTube: put a free **API key** in `.env` as `YOUTUBE_API_KEY` (Google Cloud
  Console > APIs & Services > Credentials > Create credentials > API key, restricted to YouTube
  Data API v3; read fresh from `.env`, no restart needed); the channel is found from a video the
  bot uploaded, else from the upload login, else tell it once: `/stats youtube_channel:@yourhandle`
  (or `review.stats.youtube_channel`). The channel also gets its own line, **▶️ YouTube: views ·
  subs · Shorts**, and `/stats` replies with what each platform reads (or why it can't). Without a key it uses the upload login,
  which only works after re-running `python -m spikebot.youtube auth --env .env` (it now also
  asks for read-only access). Instagram uses `IG_ACCESS_TOKEN`; views need the insights
  permission and are only counted once every post has a number (25 posts per refresh).
  TikTok isn't counted yet (its API needs the `user.info.stats` / `video.list` scopes, which
  the TikTok app doesn't ask for). A platform that fails keeps
  its last numbers for 6 hours. Refreshed every `social_every_s` (15 min); check by hand with
  `python -m spikebot.socialstats --config config.json`.

Settings: `review.stats` (`enabled`, `category`, `social_every_s`, `youtube_channel`,
`gta6_launch`).

**`/feedback text:<anything> [mode]`**: tell the editor what you think in plain words, e.g.
*"the captions are AI slop, only caption when he says something that matters"* or *"open the
trailer edits on the GTA 6 logo, add film grain, cut harder on the beat"*. Each setting, note
and "can't do yet" item is added to one **numbered rules list**, and every future edit (all
three variants) follows it. For each setting the **newest entry that's on wins**, whether it
was for all edits or one mode. The reply lists the new numbers with **Turn off** buttons.

The **Feedback** button on a clip does the same (the re-render shows the new numbers with
buttons), unless you say it's only for that one, e.g. *"darker, just this one"*.

**What a rule applies to:** every rule has an **Applies to** menu under it with ticks for
**Lacy clips**, **Tokyo Girl edits** and **Trend edits** (trailer edits cut to a trending sound:
the same editor as Tokyo Girl, but their own rules). Only the kinds where the setting exists are
offered (an end card is Lacy only; framing, logo intro... are Tokyo Girl and Trend). Rules saved
before this applied Tokyo Girl rules to Trend edits too, so they start with both ticked. The
reply to `/feedback` (pick *Trend edits*, *Lacy*, *Tokyo Girl* or all) and the message under a
Feedback re-render list each saved rule with what it applies to and the same ticks. The Feedback
button on a clip applies to that kind of clip only, unless you say "all edits" or name another kind.

**`/rules`** shows the whole list by category (🎨 colour & look, ✂️ pace & cuts, 🎬 footage &
camera, 🔤 text, 🪝 hook/intro/ending, 🔊 sound, 📝 notes, 🚫 not possible yet). Each rule has a plain
name and a line saying what it does on screen (e.g. **Transition: cut**, "a straight cut, no effect").
Rules saved more than once (same setting and value, or the same note) show as one line (`#3 · #9`);
its button switches all of them. `/rules search:cut` (words, or a number like `#12`) shows only the
matches, and paging/buttons keep the search. Off ones are ~~crossed out~~, and _replaced by
#N_ marks a setting a newer entry overrides. Every rule has its own **Turn off / Turn on**
button beside it (long lists have ◀ Prev / Next ▶ pages, about 11 rules each: Discord's
limit). For several at once: `/rules disable:3, 5-7` / `/rules enable:4`. Turning an entry
off brings back the one before it. If Discord ever refuses the list, it comes as `rules.txt`. **Notes** and **not possible yet** items are compiled automatically (the *rule compiler*,
`spikebot/rules.py`): at start, right after each `/feedback` and every few minutes, Claude reads each
one against what the editor can do now. If settings achieve it they are added as new rules and the
note is switched off ("now #N"); if the editor already does it, "built in now"; if it needs new code
it stays on, marked _needs new editor code_, goes into `data/rules/needs_code.json` and, with
`GITHUB_TOKEN` in `.env` (a fine-grained token with Issues read/write on this repo), is filed as a
GitHub issue labelled `rule-request`. Filing it starts the **Build rule request** GitHub Action
(`.github/workflows/rule-request.yml`) at once: Claude Code builds the rule as a real setting, runs
the tests and pushes to `main`, which deploys in 1-2 minutes, and the bot then switches the rule on by
itself. It **only builds by itself with the repository secret `CLAUDE_CODE_OAUTH_TOKEN`** (run
`claude setup-token` on your computer, then GitHub > Settings > Secrets and variables > Actions > New
repository secret): that runs on your Claude plan, not API credits. Without it each new issue gets a
quick green "check" that skips the build (no failure emails). `ANTHROPIC_API_KEY` (pay per use) is
only used for a run you start by hand. It only runs for issues your own account opened. Run one by
hand: Actions > Build rule request > Run workflow > issue number. Each verdict
is stamped with a hash of the settings menu (`ai.settings_menu()`) and `style.BUILT_IN`, so when new
code adds a setting every open note is read again and switches itself on. #status gets one line per
rule handled.
`/style setting value` also adds an entry. Version C (experimental) never tries an option
you've rejected more often than you've picked it.

Needs `ANTHROPIC_API_KEY` in `/opt/spikebot/.env` (console.anthropic.com > API keys). Without a key
the rule parser is used (fewer phrasings).

**Claude API costs** (24 Nov). Each job uses the cheapest model that does it well:

| Job | Model | Override |
|---|---|---|
| Stream-clip titles, captions, hooks; voiceover lines | `claude-sonnet-5-5` | `SPIKEBOT_COPY_MODEL` |
| `/feedback`, Feedback button, rule compiler | `claude-sonnet-5-5` | `SPIKEBOT_FEEDBACK_MODEL` |
| #inspiration analysis (was Opus) | `claude-sonnet-5-5` | `SPIKEBOT_AI_MODEL` |
| Shot labels, GTA 5 vs 6 labels, impact ratings, game-audio lines | `claude-haiku-5-5` | `SPIKEBOT_CHEAP_MODEL` |

Every request is logged with its tokens and cost in `data/ai_usage.json`, and #daily-summary has a
🤖 line with the day's spend per job. A **daily budget** (`"ai": {"daily_usd": 0.75}` in
config.json, or `SPIKEBOT_AI_DAILY_USD` in `.env`; 0 = no limit) stops shot labelling and the rule
compiler at half of it and the per-clip checks and titles at all of it (they fall back to the free
checks and templates until midnight UK). `/feedback` and #inspiration always run. The rule compiler
no longer re-sends every saved note after each deploy (at most once a day, and never notes it judged
"not about the editor").

**On-screen text** (`text_level`, varied across A/B/C and learned like the others):
`none` = no captions, hook or end card at all; `minimal` = a 2.5 s opening hook and captions
only for the lines around the payoff (Lacy) / only the opening card (Tokyo Girl); `full` =
every word (Lacy) / every story card (Tokyo Girl); `plain` (Tokyo Girl) = one short factual
line such as "2 days until GTA 6", never a question or a story card. **Logo intro**
(`intro: logo`, Tokyo Girl): the official GTA VI logo builds up over `logo_s` seconds (default
one bar) over the calmest trailer clip, then on the song's drop grows quickly while fading to
transparent, never wider than `logo_size` of the screen (e.g. 0.6). The sound note on each card
says where to start the song so the drop lands there. Put Rockstar's official transparent logo
PNG at `/opt/spikebot/data/brand/gta6_logo.png`; without the file the intro is skipped.
`intro: countdown` shows a plain "N days left until GTA 6 releases" line instead.
`intro: rockstar_presents` opens with the trailer's own "Rockstar Games Presents" shot (over the ocean
and skyscrapers, where the text fades in) up to the drop; the plain black title card is never used.
It may play up to 12 s and comes **on top of** `max_s`, so the edit after it keeps its full length.
`intro_mix` (0-1) sends that share of logo-intro edits to the Rockstar opening instead, so not every
edit starts with the logo. `logo_fade_s` sets how fast the logo bursts away (default 0.4 s), and
`end_fade_s` (default 3) fades the last seconds slowly to black; the card's sound note reminds you
to fade the sound out over the same seconds in the app (the files stay silent). GTA 5 vs GTA 6
comparisons never fade out.

**Movement, framing and footage** (all settings, so `/feedback` and `/rules` control them):
`motion` `none` (every shot completely still: no pans, push-ins, punch-in zooms or animated
stills; a zoom transition becomes a cut) / `subtle` / `full`, for every mode. Tokyo Girl only:
`framing` **`box45`** (the default: since 20 Nov every edit IS 4:5, 1080x1350, so the picture fills
the frame), `box11` (a 1:1 picture on black bars: more of each wide shot), `stack` (two clips at
once, one above the other, each whole, on black), `fit` (the whole 16:9 trailer frame on black)
or `fill` (same as box45 now). **Nothing is cut off**: a shot whose 4:5 crop would cut off on-screen
text (title cards, text overlays: the vision labels) or a subject wider than the crop is shown whole
(`fit`) instead. Text cards use TikTok's own style (TikTok Sans, white with a thin outline, the
question as black on a white box), never pop or fade, and stay 1.5 s longer when the next card
isn't due yet. **Text over the picture always sits on a see-through dark box** (stream-clip captions
over the gameplay, comparison captions over a full picture); `text_box` (0-1, default 0.55) sets how
dark, 0 = the old outline only. Text on a black band keeps the plain outline. Version A uses 4:5; B and C try 1:1 and stacked, so your
approvals show which works (older `fill`/`fit` rules were switched off once; turn them back on in
`/rules`). **Smart fill** (`smart_fill`, on unless set to 0): a close-up of one person goes full
screen, and every crop is centred on the subject instead of the middle of the frame (faces come
from the same pass as the nudity check, once per file); trailer edits use trailer **video only, never
screenshots** (there is no setting for stills any more); `transition` `fade` (a soft crossfade, `fade_s` seconds); `hold_beats` (no clip shorter
than that many beats, and each shows the middle of its clip so the action stays intact);
`max_s` (the longest a Tokyo Girl edit may be, logo intro included; trending-sound edits
ignore it and are only limited by their sound: an edit never runs past the end of the sound
from its start point). Footage is picked by each story's
tags, least-used first, and never two clips from within 30 s of the same video in one edit (so
long videos give variety); the logo intro uses the calmest clip (measured once per trailer).
Besides the trailers, `tokyo_girl.searches` finds official videos by title on Rockstar's own
YouTube channel (default: *Grand Theft Auto VI: An Extended Look*, lots of cinematic and ambient
shots; its animal part from 7:44 is tagged `animals` for the wildlife story). A new source is
fetched on the next daily run instead of waiting for the weekly refetch.

**GTA 5 vs GTA 6 (`/compare [count]`; `compare_per_day` in `daily` is 0 = on demand only since 25 Nov)**: the same
kind of shot from both games, side by side. GTA 5 footage is Rockstar's original 2013 trailers and
gameplay video (never the PS5 remaster), kept in `data/rockstar_media/.gta5/` so GTA 6 edits never
use it. Each shot is labelled once by Claude from one frame (theme such as beaches, faces, night
city, police, wildlife, and how clear it is; `data/compare/labels.json`, about $0.15 for the whole
library, needs `ANTHROPIC_API_KEY`). An edit pairs up to 6 themes, biggest-difference first, after
a GTA 6 hook shot: versions A and B are stacked (GTA 5 on top, GTA 6 below), C shows the GTA 5
shot then the GTA 6 one. Corner labels "GTA 5 · 2013" / "GTA 6 · 2026", the theme as a caption
above the picture, a question at the end. Silent like the other trailer edits; approved ones are
copied to `exports/compare/`. Trailer shots are often short, so a pair plays 2.8 s when it can and
down to 1.4 s when it must, and close themes are merged when too few match exactly (beach + water,
skyline + crowd + police = streets, sunset + wildlife + weather = nature...). Shots under 1.4 s are
never labelled (saves API cost). The GTA 5 library also takes Rockstar's three 2013 character
trailers (Michael, Franklin, Trevor). When it still can't pair, nothing is queued and #status says
exactly what's missing (shots per game, usable ones, themes in both).

**Footage choice** (Tokyo Girl / trend, 0/1 unless a range is given): `unique_clips` (default 1: never
the same clip twice in an edit, and the same footage in two files, e.g. a trailer and its extended
look, counts as one); `crop_safe` (default 1, for the framings that crop the sides: fill, 4:5, 1:1: prefer
shots whose subject fits the crop and, when no face is known, move the crop onto the subject when the
middle would cut it off); `footage_match` (default 1:
only clips that fit the edit, never filler or title cards); `action_first` (most action-packed clips in
the first third); `ambient_bias` 0-1 (prefer calm, atmospheric shots); `palette_match` 0-1 (clips close
to the opening clip's colours); `impact_ending` (end on someone walking away or a car driving into the
distance); `opener_rotation` 0-20 (default 10: the opening clip is never one that opened the last N
edits); `glitch_check` (default 1: the finished edit is scanned for stray frames, broken fades and
off-beat cuts and re-rendered with the bad clip replaced or held). `sharpen` 0-1 works on every kind of
edit (the TikTok "4K look": unsharp mask plus a touch of contrast).

Every crossfade blends exactly the two clips next to it: a fade is never longer than half of either
clip, and a clip whose fade tail would run into another scene of the trailer holds its last clean
frame instead. Each trailer file is measured once (colour, where the detail sits, picture hashes:
`spikebot/shot_info.py`) and, with `ANTHROPIC_API_KEY`, every shot is labelled once by a vision check
(`spikebot/shot_labels.py`, Haiku, well under 1p per 16 shots, cached in `library.json`): action,
atmosphere, walking/driving away, title cards, "Rockstar Games Presents", and strip club / twerking /
suggestive, which are never used. The post caption line has to match the footage: lines that name
something ("vice city at night", "golden hour in vice city", "jason and lucia"...) steer the clip choice
towards shots with that label, and if under half the edit's clips show it, a line that fits (or a
general one) is used instead.

**Reusing another version's clips**: Feedback such as "use all the clips from B1" (or a pasted file
name / link like `B_tokyogirl-20261118-004557.mp4`, even from another item) rebuilds the edit from
exactly that version's clips in the same order, nothing added; the cuts are snapped to the new
sound's beats.

`variety` 0-1 (default 0.7) keeps a broad range of footage between edits: clips used in the last
few edits are rested, and the trailer / Extended Look used least lately (per shot it has) is preferred.

**Stream clips**: `lead_in_s` (0-5 s, default 0) starts the clip earlier and snaps back to the start of
that sentence, so the first words are never cut; `require_facecam` (default 1) skips a clip whose top
panel doesn't show a real face (e.g. a streamer whose "facecam" area is really part of the game);
`streamer_only` (default 1) keeps captions, titles and the teaser line to the streamer's own voice:
Claude marks which transcript lines are game audio (cutscenes, NPCs, radio) once per clip
(`speakers.json` in the job folder) and those lines are never captioned. Without a key every line stays.

Notes saved before these settings existed were turned into them automatically: in `/rules`
those notes show as off with "now #N" (the setting that replaced them). **Film look** (exact values, via `/feedback`,
`/style`-like pins or presets): `grain` (0-30), `vignette` (0/1), `letterbox` (0/1, cinema bars,
Tokyo Girl only).

**Set up the bot (once, ~10 minutes)**

1. https://discord.com/developers/applications > **New Application**, name it e.g.
   `GTA6 Clipped Review`, accept the terms, **Create**.
2. **Bot** tab: **Reset Token** > **Copy** and paste it into `/opt/spikebot/.env` as
   `DISCORD_BOT_TOKEN=...` (never in chat or git). On the same page turn **on** "Message
   Content Intent" (needed to read links in #inspiration) and turn **off** "Public Bot".
3. **OAuth2** tab > **OAuth2 URL Generator**: tick scopes `bot` and `applications.commands`,
   then bot permissions View Channels, Send Messages, Send Messages in Threads, Create Public
   Threads, Embed Links, Attach Files, Read Message History, Use Application Commands. Open the
   generated URL, pick your server, **Authorize**. (Same thing as a link:
   `https://discord.com/oauth2/authorize?client_id=APPLICATION_ID&scope=bot+applications.commands&permissions=311385246720`,
   with the Application ID from the General Information tab.)
4. In Discord create channels `#ready-to-post` (already there), `#tiktok-queue` and
   `#inspiration`. If they are private, add the bot to each (channel > Edit > Permissions).
5. User Settings > Advanced > **Developer Mode** on. Then right-click to **Copy ID** of each
   channel, the server, and yourself, and add to `/opt/spikebot/.env`:

```bash
DISCORD_BOT_TOKEN=...
DISCORD_REVIEW_CHANNEL_ID=...       # #ready-to-post
DISCORD_TIKTOK_CHANNEL_ID=...       # #tiktok-queue
DISCORD_INSPIRATION_CHANNEL_ID=...  # #inspiration
DISCORD_GUILD_ID=...                # the server (slash commands appear instantly)
DISCORD_APPROVER_IDS=...            # your user id (only you can press buttons)
```

6. `sudo systemctl restart spikebot`. `--check` shows "Discord approval bot: token set" and the
   channel ids. The bot comes online and `/help`, `/style`, `/feedback`, `/rules` and `/preset`
   appear when you type `/`.

Without a token, clips still render and wait in `data/review/`; nothing posts. Fallback
commands on the server (only while the bot is off, so nothing posts twice):

```bash
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.review list
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.review approve lacy-20261119-061502 B
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.review publish
```

Re-render an edit you already approved (e.g. after a renderer fix), as long as nothing went
out automatically to YouTube/Instagram. This one is safe with the bot running: it re-renders the
approved version unchanged (same clips, text, sound and style) and posts it in #ready-to-post
to approve again.

```bash
cd /opt/spikebot && sudo -u spikebot venv/bin/python -m spikebot.review reopen ITEM_ID   # ids from `review list`
```

Before rendering, every trailer clip is checked for scene cuts the library scan missed (dark
shots) and moved off them, so no other scene flashes up between two clips.

## #inspiration: copy the style of Shorts you like

Post a TikTok / Instagram / YouTube link, or upload the video, in #inspiration. Optional notes
in the same message: `copy: pacing, colour` (parts: pacing, colour, text, transitions, hook,
structure, music-sync, look, framing; default all), `name: night-drive`, `type: edit / clip /
other`, and anything about what you like in it ("love that there's no text until the drop").

**It works out what kind of video it is** and only teaches the matching editor (the reply's
**Type** line says which and why):

| Type | How it's spotted | What it teaches |
|---|---|---|
| **edit** | a montage cut from footage, usually to music: fast or beat-synced cuts, no webcam | Tokyo Girl and trend edits (every part, incl. framing and beat sync) |
| **stream clip** | a livestream moment: the streamer talking, a webcam that stays put, speech captions | stream clips (Lacy, Adin Ross, Seal): pacing from the clip's length, captions, hook, colour, transitions; never framing or beat sync |
| **other** | anything else (vlog, podcast, news, meme...) | nothing automatically: kept as a reference, used only with `/preset apply` |

Claude decides from the frames when `ANTHROPIC_API_KEY` is set, otherwise the measurements do
(webcam check, cut rate, beat sync). `type:` in your message always wins; send it again with
`type:` if it guessed wrong. Presets saved before 19 Nov have no type and still apply everywhere. The bot opens a thread, measures
the style (including its **framing**: full screen, a 4:5 or 1:1 picture over blur or bars, a 16:9
frame in the middle, or two clips stacked, read from where the sharp picture sits) and replies with
a breakdown and a thumbnail strip, and saves the preset to
`data/presets/<name>.json`. **On-screen captions are noted too** (with the Claude key): where they
sit, size, case, words per line, lines at once, the look (e.g. white with a black outline like
TikTok's), colours, font feel, how they appear, roughly how long each stays up, and how the hook text
is styled: the reply's **On-screen captions** / **Hook text** lines, saved in the preset (`captions`)
and turned into its text settings (position, size, words per caption, outline). Never their words. If a link can't be downloaded (Instagram often needs a login) it
asks you to upload the file in the thread instead.

Threads tidy themselves away: after 12 hours with no new message the bot archives them, so
they leave the channel list and sit under the channel's **Threads** button (posting in one
reopens it). Change it with `review.inspiration_archive_hours` in `config.json` (0 = off).
The bot needs the **Manage Threads** permission if Discord refuses (it logs a warning).

**Channel descriptions**: on every start the bot writes a one-line how-to under the name of #ready-to-post,
#tiktok-queue, #inspiration, #moments, #status, #daily-summary and #announcements (the last four found by
name), only when the text has changed. Needs **Manage Channels**; without it the log says so and nothing
else changes. The texts are `CHANNEL_TOPICS` in `spikebot/discord_bot.py`.

It measures **style only** and never reuses their footage, audio or words: the video is
deleted straight after the analysis and the preset holds numbers (average shot length, cuts on
the beat, grade, text size/position/colour, hook *type* such as POV/question, hook length,
where the payoff lands, ending type, zoom/shake/flash).

With `ANTHROPIC_API_KEY` set it also does an **artistic read**: Claude looks at ~8 small frames
plus the measured numbers (and your note) and writes a second reply, **Why it works**: how it
opens, the rhythm, how text is used or deliberately left out, mood, the techniques it uses
(marked ✅ when our editor can do them, otherwise "not in our editor yet"), and what to avoid.
The closest text level / logo intro / grain / vignette / cinema bars are saved as the preset's
`look` part. It describes the *type* of choice only, never their words or footage, and the
frames are never stored.

- `/preset list` · `/preset show name` · `/preset rename name new_name` · `/preset delete name`
- `/preset edit name setting value`: e.g. `pace fast`, `saturation 1.3`, `text_px 96`,
  `position middle`, `ending cta`, `copy pacing,colour`
- `/preset combine new_name pacing:A colour:B text:C ...`: parts from different presets
- `/preset apply name [variant]` inside a clip's thread re-renders that clip with the preset
  and posts it for approval
- Variant B of every new clip uses your most-approved presets in rotation; approvals and
  rejections per preset are tracked in `style_profile.json` (`/style` shows the ranking).

Text measurement uses OCR (easyocr), which needs PyTorch (~1 GB disk), so it is optional.
Without it everything else is measured and the breakdown says text was skipped. To add it:

```bash
cd /opt/spikebot && sudo -u spikebot venv/bin/pip install -r /home/YOU/spikebot/requirements-ocr.txt
```

## Big files and the Google Cloud Storage bucket

The approval bot attaches files up to the server's Discord limit (10 MB unboosted). Bigger
TikTok-queue files (and previews, if three don't fit) go to your private bucket and Discord
gets a 7-day download link. The old webhook delivery below is only used when review is
switched off (`REVIEW_ENABLED=false`) or for `lacy deliver` on old clips:

- **Tokyo Girl**: each edit, with the IG and TikTok captions.
- **Lacy**: each Short once it's on YouTube, with the captions still to post by hand.

Text to copy is in code blocks (long-press to copy). The video is **never re-encoded or
compressed**; you get the exact file the server made:

- Up to `videos.discord_max_mb` (10 MB on a server without boosts; set 50 or 100 if you boost
  to level 2 or 3) the original file is attached.
- Bigger files are uploaded, unchanged, to your own private Google Cloud Storage bucket, and
  Discord gets a **Download the original** link that works for 7 days. Uploads older than 8
  days are deleted from the bucket automatically. Cost: well under £1 a month.
- With no bucket set, big files get a card with their path on the server instead.
- If Discord or the upload fails, nothing is lost: Tokyo Girl retries on the next run (or
  `python -m spikebot.tokyo_girl deliver`), and a Lacy Short is kept on disk until
  `python -m spikebot.lacy deliver ID` gets it through. The YouTube upload is never undone.

Setup:

1. Discord: create a `#ready-to-post` channel, then Edit Channel > Integrations > Webhooks >
   New Webhook > Copy URL. Put it in `/opt/spikebot/config.json` as `"videos_webhook_url"`.
   (The older name `tokyo_girl_webhook_url` still works.)
2. Bucket (once). Open **Cloud Shell** (the `>_` button at the top of console.cloud.google.com)
   and paste:

```bash
PROJECT=$(gcloud config get-value project); B=$PROJECT-videos; SA=spikebot-uploads@$PROJECT.iam.gserviceaccount.com
gcloud services enable iamcredentials.googleapis.com
gcloud storage buckets create gs://$B --location=europe-west2 --uniform-bucket-level-access --public-access-prevention
gcloud iam service-accounts create spikebot-uploads --display-name="spikebot video uploads"
gcloud storage buckets add-iam-policy-binding gs://$B --member="serviceAccount:$SA" --role=roles/storage.objectAdmin
gcloud iam service-accounts add-iam-policy-binding $SA --member="serviceAccount:$SA" --role=roles/iam.serviceAccountTokenCreator
echo "Bucket name: $B"
```

   No key file: the VM itself runs as `spikebot-uploads`, which can only touch that one
   bucket (and the bucket must hold nothing else: old files in it are deleted). Attach it
   to the VM. This needs the VM stopped for a minute (the bot restarts on boot; an
   ephemeral external IP may change). `gcloud compute instances list` shows the name and zone:

```bash
VM=YOUR_VM; ZONE=YOUR_ZONE
gcloud compute instances stop $VM --zone $ZONE
gcloud compute instances set-service-account $VM --zone $ZONE --service-account=$SA --scopes=cloud-platform
gcloud compute instances start $VM --zone $ZONE
```

   (A `gcs-key.json` service-account key next to `config.json` is still used if present,
   for servers outside Google Cloud. New Google Cloud organisations block key creation.)
3. Add `VIDEOS_GCS_BUCKET=<the bucket name it printed>` to `/opt/spikebot/.env`.
4. Test: `sudo -u spikebot venv/bin/python -m spikebot.instagram check` uploads a tiny
   file, opens its signed link and deletes it. `--check` sends a test message to #ready-to-post, and
   `sudo -u spikebot venv/bin/python -m spikebot.tokyo_girl deliver <file.mp4>` re-sends one edit.

## Useful commands

```bash
systemctl status spikebot                      # running?
journalctl -u spikebot --since "1 hour ago"    # recent log
tail -n 5 /opt/spikebot/data/spikes.jsonl      # latest moments
sqlite3 /opt/spikebot/data/spikes.db \
  "select onset_uk, channel, score, stream_offset_start from spikes where status='candidate' order by score desc limit 20"
```

## If Kick chat shows 0 messages in `--check`

Kick chat uses an unofficial connection that Kick can change without notice.
The bot asks Kick for its current chat key on every connect, so a key rotation
normally fixes itself. Leave `kick_pusher_key` and `kick_pusher_cluster` empty.
1. If the log shows `pusher error 4001`, open the streamer's Kick page in Chrome,
   press F12, go to Network, filter `pusher`. Put the key after `/app/` in
   `kick_pusher_key` and the `ws-XXX` part in `kick_pusher_cluster`.
2. If the log says the channel lookup failed (Cloudflare), open
   `https://kick.com/api/v2/channels/SLUG` in your browser, find `"chatroom":{"id":12345`,
   and add `"chatroom_id": 12345` to that channel in the config.

## Tests

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt -r requirements-dev.txt
.venv/bin/python -m pytest -q
```

Simulated-chat tests (no false alarms in steady chat, bursts caught with the right timing,
spam scored low, big chats need a real jump) plus tests for status alerts and the daily summary.
