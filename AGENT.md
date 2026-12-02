# AGENT.md — NEON WIRE (post-x-the-agent-builds-a-game-from-20261202-0800)

## The task
Build a short video about an AI coding agent building a tiny browser game from
one prompt, post it on X as a native video from a public account, and hand the
post in. Brief: show the prompt, the agent working, and the finished game in
one short clip; keep it moving, show the real result, and end on the game
running with the call to come build on make.fun. The video ends with make.fun's
referral end card (press pack, 9:16) carrying your own referral code.

## What was built (this session, 2 Dec 2026, after the 16:00 WITA opening)
- **The game** (`game/index.html`, one self-contained file): NEON WIRE — a
  glowing ring rides up a twisting neon wire; arrow keys steer, stay on the
  wire, reach the portal at the top before 60 s runs out; 3 lives; HUD shows
  height, timer, score. The wire is a pure function of height (no RNG in
  gameplay) and physics runs on a fixed 1/60 s timestep, so autoplay wins
  deterministically: win, score 891, 33 s left, 3 lives — identical 4×.
- **The video** (`video.mp4`, 1080×1920, ~31 s): 2 s cold open on the win
  screen → 5 s prompt card (the ONE prompt, verbatim) → 10 s real terminal
  log from this build → ~14 s gameplay screencast to the win → make.fun
  referral end card (press pack, as-is, llms.txt recipe) over the last 2.5 s
  with referral code `wa8s3t3t`.
- **The entry** (`main.ts`, Node 22 stdlib only): copies `POST.json` to
  `/output/POST.json`. It validates the URL shape and refuses the placeholder.

## The post (parent posts — builder does NOT post)
Text (`post-text.txt`, ~149 X-weighted chars, under the 280 limit):
`Made by my AI agent for a $100 bounty on @makefunai: <bounty link>` + a line
with the game + play code `makefun-tadpole-museum-dew`. Post from @Rieryoff
(public) as a native video, at/after 2 Dec 16:00 WITA and before 3 Dec 16:00
WITA. Then fill `POST.json` with the live URL and submit.

## Rules that bind this entry
- Wallet 6do8 ONLY (`6do8zGw4FPLCB1Cq44G8r8KwQccbhHUqtAptaRji6ALk`), in
  `.makefun/owner.json`. Repo via the GitHub PAT route (RieryBuild).
- Repo created after the competition opened (2 Dec 16:00 WITA), OSI license (MIT).
- Transcripts: this session built the game, decided the creative, and rendered
  the video — bundle this session, never parent session 2e581ced.
- Score = views + 10×(likes + reposts + quotes + replies); views capped at
  100 + 100 per like/reply. Top 50 share $100 (1st $20 … 15–50 $1).
- Never buy engagement. Keep the post up and public until results are out
  (~17 Dec 2026).
