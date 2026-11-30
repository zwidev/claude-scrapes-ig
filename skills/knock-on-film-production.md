---
name: "knock-on-film-production"
description: "Make, fix and package a long-form film for The Knock-On Effect / DeFi Truth (Burke-style documentary or investigative): script, sourcing, AI gap shots, narration, edit, sound, burned-in captions, QC, then thumbnail, Short, Postiz posts and the YouTube Studio upload. Use for any request to make, redo, cut, fix, package or post one of Conrad's films."
---

# Knock-On film production

Conrad makes six 25-30 minute films a month for two YouTube channels. He reviews finished work, not process. A film that breaks one of the gates below gets rejected whole (the first cut of "The Receipt" scored 1/10 for exactly these reasons), so the gates are checked by script before he ever sees a frame.

## 0. Read first, every time

1. `C:\Users\wayne\sourced-build\binance\VIDEO-RULES.md` — the house rules. Authoritative. Where this skill and that file differ, that file wins; where Conrad's latest instruction differs from both, Conrad wins.
2. The film's own brief and locked script in its project folder.
3. This file's gates (section 3). They exist because each one was broken once.

Nothing is uploaded, published, scheduled, sent or paid for without Conrad's explicit yes. Price every paid job, log it in SPEND-LOG.md before running it, never double-submit, never re-roll without approval.

## 1. Roles

The session lead acts as CEO: owns the script, the shot list, spend, and the final QC. It does not do bulk work itself. Spawn agents on Opus for parallel work, one job each, with a written brief and a file to return:

- Footage researchers (one per group of links): find clean, usable moving footage and return URLs, rights line, timecodes.
- Interview researchers (more than one if the topic is big): find every interview on the topic you can (the people in the story, witnesses, historians, experts, later retrospectives), with exact in/out times and a transcript of each chosen section of 15 s to 2 min. Return more than the film needs, so the edit can choose.
- Shot matcher: for every narration sentence, propose the picture that shows what the words say.
- QC reviewer (must not have seen the edit being made): watches contact sheets against the script and fails any shot whose picture does not match its words.

Agents cannot spend, publish or contact anyone. They return lists; the lead decides.

## 2. Where things live

All media for every film goes under `D:\films\<film-slug>\`:

```
D:\films\<film-slug>\
  script\        locked script, fact log
  narration\     Arthur takes + word timings (json)
  footage\real\  downloaded real clips, original filenames kept in SOURCES.md
  footage\ai\    generated shots + prompts
  gfx\           moving charts/diagrams built from real data
  sound\music\ sound\sfx\ sound\amb\
  captions\      the .srt/.ass caption file that gets burned in
  build\         specs, segment renders, QC sheets
  out\           review cuts and masters
  SOURCES.md  SPEND-LOG.md  QC-REPORT.md
```

Copy small text files (script, captions, SOURCES, SPEND-LOG, QC-REPORT) to the Drive folder "Knock-On Effect films" as well, so the film can be picked up on another machine.

## 3. The gates (all must pass before Conrad sees a cut)

Each gate has a check that prints PASS or FAIL. A reviewer's opinion is not a check.

| # | Gate | Why | Check |
|---|---|---|---|
| G1 | **Picture matches the words.** Every shot shows the thing the sentence under it is about. | Conrad's most repeated complaint: a telephone under "a helicopter", deposit boxes under "stolen crypto". | Shot table lists, per shot, the sentence and what is literally on screen; independent QC agent marks each row match/no-match from contact sheets. Zero no-match. |
| G2 | **No stills.** Only real moving footage, hyperreal AI footage, or moving charts/diagrams built from real data. No photo pans, no title cards, no typeset cards. | Zoomed stills jitter and look cheap. | Spec lint: no image inputs except gfx renders. |
| G3 | **No shot twice.** No overlapping segment of any source file anywhere in the film, recaps included. Visually near-identical shots (same building, same angle) count as repeats. Allowed: a fixed-camera interview or speech returning inside its own link, the closing recap, the hero object returning at the very end. | He notices every repeat. A time-range check alone passed a cut with the same skyline four times. | `respec.py` refuses overlapping ranges and any AI clip used twice; `lookalike.py` compares one frame per shot against every other and lists pairs above 0.80 (pairs of pillarboxed 4:3 archive score high falsely; read pairs at 0.93 and over first). |
| G4 | **No logos, bugs, watermarks, burned-in third-party captions or timecode** from any broadcaster or library. Never crop or blur a mark out: footage that carries one is not used. | Marked footage is unlicensed and looks like theft. | Source whitelist check on SOURCES.md + corner-crop scan of every shot. |
| G5 | **Nothing on screen but our own burned-in captions.** No lower-thirds, dates, name plates or figure captions. Names and numbers are spoken. | VIDEO-RULES standing rule 2. | Spec lint: no drawtext except the caption pass. |
| G6 | **Interviews carry it.** Use as many interview clips as can be found for the topic. Every interview clip runs **at least 15 s and up to 2 min** where the speaker needs it, unbroken, with no narration over it. Never trim one below 15 s; if a usable section is shorter, drop it or find a longer take. No run of charts/graphics over 12 s. | VIDEO-RULES 12; "much more interview footage"; Conrad, 30 Nov 2026: "use as much interview clips as you can find for the topic, the clips must run at least 15 secs up to 2 mins if required". | Timeline scan: list every interview span with its length, and fail any under 15 s or over 2 min. |
| G7 | **Sound is a mix, and audible.** Narration, music, scene atmosphere and spot effects all present and measured: narration -16 LUFS integrated; music -30 to -26 LUFS under voice and up to -18 in pauses; atmospheres -34 to -28 LUFS; effect peaks -12 to -6 dBFS. | "Soundtrack and SFX are inaudible." | Render each stem alone and measure; fail outside range. Then listen-check is Conrad's. |
| G8 | **Transitions are designed.** Into the stinger: music out, riser, hit, black, then the knock. Between links: a held pause (script beat) with sound carrying across. No bare straight cut into or out of a title. | Review note on the stinger. | Checklist per transition in QC-REPORT. |
| G9 | **Arthur at natural speed.** Never time-stretch. If the cut runs long, the film gets longer. | Standing rule. | Narration files untouched (hash logged). |
| G10 | **Captions are burned into the picture.** One bottom track, max two lines, inside the safe area, covering every spoken word: narration, interviews, and an English translation of foreign speech. Built from the word timings, read against the script, then rendered into the video itself (not a separate subtitle file, not YouTube auto-captions). | Conrad's instruction, 24 Nov 2026. | Caption file covers every speech span; frames sampled at 20 speech points all show caption text; a frame in a silent pause shows none. |
| G11 | **Every fact verified and logged**; real people only in their own real footage; AI never invents a real person's face, a real document or a banknote. | VIDEO-RULES 1, 7. | Fact log complete; AI prompt review; every delivered AI clip looked at before use. |
| G12 | **Sound, picture and captions are in time.** Every interview is heard when its speaker is on screen, never early and never under the narration; every caption appears with its words. | Conrad, 25 Nov 2026: "vo not matching captions and the clip playing too soon so the vo overlays the speech". | `synccheck.py` transcribes each BUILT section and compares every caption word's time with the audio: no word more than about 1.2 s out. `durcheck.py` confirms every shot file has picture and an audio stream of the planned length. Run both after every rebuild, before burning captions. |

If a gate cannot go green, say which one and why in one line and stop. Do not ship around it.

## 4. Sourcing policy

Order of preference for each shot:

1. Conrad's own recordings.
2. Public-domain real footage: US government works (National Archives, presidential libraries, Federal Reserve, Treasury, White House, Congress committee video), archive.org items marked public domain (United News, Universal Newsreel, Prelinger, ECA films).
3. Free-licence footage with no watermark: Wikimedia Commons video, Pexels, Pixabay, Mixkit, Coverr. Record author and licence.
4. Hyperreal AI footage (Flow Omni, then MiniMax H3 on Higgsfield). Must be indistinguishable from real; never a real person, document or banknote.
5. Third-party interview clips (broadcasters, podcasts, conference talks, documentaries): use as many as can be found for the topic. Each must be a clean section with no bug or caption on screen, 15 s to 2 min long, and flagged in SOURCES.md for Conrad's go/no-go.

Never: AP Archive, Pathé, Movietone, Getty, Reuters or any rip that carries a logo. Free public copies only; no enquiries, no purchases, no sign-ups.

For every recurring subject (gold, the Fed, the Treasury, trading floors) collect at least as many distinct shots as the script mentions it, plus two spare, before editing starts. Running out is what causes repeats.

### What the first film taught about sourcing

- **Research agents cannot reach the stock sites.** Pexels, Pixabay, Coverr and Wikimedia are refused in the agents' sandbox. The lead searches those itself in a browser on Conrad's laptop (on Pexels, fetch `/search/videos/<query>/` from the page and read the `/video/<slug>-<id>/` links, then download the file URL in the laptop shell). Agents do the archive.org and government-site research.
- **Verify every timecode with a labelled contact sheet before it goes in a spec.** Agent timecodes and file names are leads, not facts. This caught a film's own title card, name banners, map graphics, a steel mill inside a Fed film, a hooded "hacker" stock clip, a logo on a bank front and a ticker showing another country's shares.
- **Expect no clean free footage for most named officials and closed-door meetings** (for the 1971 film: Connally, Burns, Giscard, Simon, the Smithsonian meeting, 1968 London, the 1973 war, Volcker in 1979). Plan those lines from the start as one of: the person's own later interview, the object or place the sentence names, or an AI reconstruction. Do not discover the gap at the edit.
- **One archive film must not carry the picture.** A reviewer reads twenty shots from one 1969 film as one film. Cap any single source at about ten shots and spread them.
- **Period matters.** Modern stock under a dated line (a glass skyline under 1968, a drone suburb under 1981) is marked weak. Prefer archive or a period AI shot.
- **Silent talking heads confuse.** A person mouthing words under the narration reads as a sound fault. Keep silent cutaways of interviewees to about 4 s, and set natural sound to zero on any clip where someone is speaking.

### AI gap shots

Conrad's standing answer to a footage gap is "use AI to fill the gaps". Rules that came out of doing it:

- Engines: Flow Omni 1.2 Flash (15 credits per 5 s clip, monthly allowance, driven in a browser on the laptop, five shots per prompt, approve each single request, never "Always approve") and MiniMax H3 through kie (about 40 credits, roughly $0.20, per 5 s 768P clip). Those kie figures are from the first film. From the Lehman film on, the order is: Flow on its included credits first (about 1,000 a month plus 50 a day that do not carry over; download each clip as "1080p Upscaled"), then MiniMax H3 at 2K on Higgsfield for whatever Flow cannot cover (10 credits a 5 s clip, native 2560x1440). Conrad's Higgsfield plan is $1,632 a year for 9,000 credits a month, so a credit is 1.51 cents and an H3 clip is 15 cents; the old "£1.20 a Seedance clip" figure was wrong. Budget 27 AI shots a film. Take a live quote with `estimate_video_cost` before any batch, run one test shot and check it beside the Flow clips, log before submitting, never re-roll a failed shot without asking. AI clock faces rarely show the time asked for: check them, and prefer a real picture.
- Prompt for the room, the object or figures seen from behind. Say "no recognisable faces, no text, no logos" in every prompt. State the year and the film stock.
- Look at every delivered clip. Reject any that shows a banknote or document design, a readable sign, or a face that could stand for the named person. Crop off the rounded film-frame border some clips arrive with.
- A figure from behind under a named person still reads as a stand-in to a strict reviewer. Use the person's own real footage where any exists, and tell Conrad which lines run on stand-ins.
- A 5 s AI clip stretched past about 6 s looks slowed. Use two shots instead.

## 5. Pipeline

1. **Script** (Burke chain per VIDEO-RULES 11; investigative films use their own structure). Lock with Conrad. Longer pauses where the subject changes.
2. **Shot table** before any downloading: one row per sentence: words, what must be on screen, source class, candidate. Run G1 on paper here.
3. **Research in parallel** (agents). Fill every row with a real candidate; mark the rows only AI can fill.
4. **Price the AI list and the narration**, compare against the present setup (Seedance on Higgsfield), get Conrad's yes.
5. **Narration**: Arthur, natural pace, one take per link; word timings by local transcription; read the transcript against the script.
6. **Download and log** every clip into `footage\real\` with its SOURCES.md row. View a contact sheet of each clip; note clean in/out ranges.
7. **Build by spec**: each link is a spec file of blocks (narration span or pause) with their shots, atmosphere and effects. Render at 1080p. The builder refuses stills, text overlays and reused ranges. Working tools from the first film are in `D:\films\the-receipt\build\`; copy them into the new film's `build\` rather than rewriting: `respec.py` (the whole shot table as code, one line per block, with reuse and timing checks), `mk3.py` (resumable shot renders and the mix), `mkcap.py` (captions from word timings), `durcheck.py`, `synccheck.py`, `lookalike.py`, `dump.py` (prints each block's words beside its shots). Three builder faults already fixed there, to keep fixed: a clip with no sound track must get silence, never a missing audio stream (a missing stream slides every later clip's own sound early); cached narration pieces are keyed by time range, not block number; a shot asked to run past the end of its source comes out short and pulls the picture early. The laptop's shell allows 180 s per call and cannot delete: build section by section, write new files rather than removing old ones.
8. **Sound**: per-scene atmosphere, spot effects on visible actions (doors, rotors, pours, crowds), music that follows the narration's mood and ducks under voice, natural sound kept under real footage. Sound is what Conrad judges first and the lead cannot hear, so follow section 5a to the letter and send a sound proof before the full build.
9. **Captions**: build the caption file from the word timings (script spelling, not the transcriber's), add interview and translated lines, then burn it into the final picture. House style: Montserrat or Lato Bold, white with a soft dark edge, bottom safe area, two lines maximum, phrases of roughly 3-7 words timed to the voice.
10. **End card**: the stinger reversed, with any disclosures.
11. **QC**, in this order because each step is cheaper than the next: `durcheck.py`, `synccheck.py`, `lookalike.py` (which also writes one labelled frame per shot into contact sheets and a shot-against-words table), then the independent Opus reviewer reads those sheets and that table cold and returns WRONG/WEAK per shot, repeats, and a score. Fix every WRONG, re-run the three scripts, and send the changed sections back to a reviewer. Write QC-REPORT.md with PASS/FAIL per gate. If the last fix pass has not been re-reviewed, say so in the report and to Conrad.
12. **Deliver**: 1080p review cut with captions burned in + a small preview, the QC report, the spend to date, and an honest list of anything still weak. Never describe a cut as finished if a gate is red.

## 5a. Sound craft

These rules come from Conrad's notes on the Lehman film (27 Nov 2026) and from a study of a David Attenborough nature film he chose as the model (`D:\films\_reference\SOUND-STUDY_attenborough-tasmania.md`). The study is a model's account of what it heard, so its numbers are starting points to measure against, not facts.

**Process**
- Send a sound proof first: the cold open, the stinger and Link 1 complete with music, atmospheres and effects, as a small 720p file in the chat. Set the whole film from his notes, then send each further pair of links the same way.
- Choose tracks by their mood tags, check each one's level second by second with `volumedetect` (a slow intro leaves the first lines bare), and say plainly that the choice was made without hearing it.
- To have a reference film listened to, use Higgsfield video analysis with a YouTube link and a sound-editor's question list (about 11 credits for 50 minutes). It gives no quote in advance: read the cost from the balance before and after.

**Music and the voice**
- Music is clearly present under the voice, never competing. When narration starts, bring the music down 4-6 dB over 1.5-2.5 s; when it stops, let it swell back over 2-4 s. No sudden snaps.
- The narrator never speaks over a hit, a swell or a peak. Make a valley in the music before each line.
- After an important line, leave 3-5 s with music or scene sound alone. The script's held pauses are for this.
- Give a new section at least 2 s of picture and atmosphere before its first sentence.
- Music follows the narration's mood, not the section. Where the script turns, change the track at that sentence, even mid-link: a nostalgic bed under a dramatic line is wrong (Conrad's note).
- Match mood by instrument: solo cello and cold strings for hardship, low brass and sub hits for danger, pizzicato and marimba for curiosity or a clever trick, celesta and harp for wonder, pulsing strings for a clock running down.
- Keep the music out of the voice's range: dip it a few dB between about 1.5 and 3.5 kHz while Arthur speaks.

**How music changes**
- Never butt two tracks together: it reads as a cut (Conrad's note). Build one continuous music bed per link.
- Mood change: crossfade of 3-6 s, the old track going down while the new one comes up, centred on the turning sentence.
- Reveal: a sting or hit of about 1.5 s on the cut, then drop the music so scene sound takes over.
- Scene change: let scene sound bridge the gap, leading the picture cut by 0.5-1.5 s, then bring in the new cue.
- Put a low hit under a big reveal or a threat, and on the first frame after the stinger.

**Music blackouts**
- Leave 15-20% of the film without music. In those stretches close, detailed scene sound carries the picture: the unanswered phone, the printer at night, the empty boardroom. Never true silence.

**Effects and atmosphere**
- An effect starts and stops with its shot. Trim every effect to the action it belongs to; a six-second coin roll under a three-second coin shot plays on over the next picture (Conrad's note). Give the next shot its own sound.
- Close shots: the effect sits above the music. Wide shots: below it.
- Match the effect to the shot size: dry and detailed for a close-up, distant and roomy for a wide.
- Never put a clock, a calendar or any object that states a fact under a line that states a different one. Read every such shot against its sentence (Conrad's note: the clock on screen did not read the "four o'clock" being spoken).

**Opening and ending**
- The stinger is the rising-music version (section 6), followed by a hit on the first frame of Link 1.
- The closing recap brings back the film's main theme; the last line is followed by a resolved chord whose tail rings for 3-4 s before the end card.

**Levels to measure**: narration -16 LUFS; music -27 LUFS under voice and up to -19 in pauses; atmospheres -31 LUFS; effect peaks about -8 dBFS scaled by importance; whole mix about -14.5 LUFS.

## 6. Standard opening

Cold open (the viewer's own world, hero object in the first shot, teaser list by 0:30) → designed lead-in → the 8-second stinger `C:\Users\wayne\sourced-build\binance\assets\stinger\STINGER_knock-on-effect-documentaries_v6_8s_rising-music.mp4` (Conrad's standard for every film from 27 Nov 2026: dark, mysterious music rising to the last frame over the dominoes; the older v5 has no music and is no longer used), which reads "KNOCK ON EFFECT DOCUMENTARIES" with "in association with DeFi Truth" beneath, its own sound only, then a deep hit on the first frame of Link 1 → Link 1. Never at 0:00. Captions are not burned over the stinger.

## 7. Fixing a note from Conrad

A note like "00:48 has no relevance" names one shot. Find the shot at that time in the spec, read the sentence under it, replace it with footage of what that sentence says, re-run G1 and G3 for that link, re-render only that link, and report the one change. Then check whether the same fault exists elsewhere, because one note usually stands for a pattern.

A note about timing ("the voice doesn't match the captions", "the clip plays too soon") is measured, not guessed: run `durcheck.py` and `synccheck.py` on every section, find the cause in the builder, fix it there, and re-run both before re-cutting anything.

## 8. Packaging, once Conrad says the cut is OK

All of it goes in the film's `out\` folder. Every claim in a title, thumbnail or post comes from the film's own verified facts.

- **Master and captions file**: copy the approved cut to `<slug>-long.mp4`; write `<slug>-long.en.srt` from the caption cues with each section's start offset added.
- **Titles and description**: three title-and-thumbnail pairings (title under 60 characters, no words repeated from its thumbnail). The description opens by restating the spoken hook, then chapters taken from the section start times, the AI disclosure, and credits by source. Recommend the pairing whose promise is on screen in the first 30 seconds.
- **Thumbnails: the design follows the channel the film is uploaded to.** A film going to **The Knock-On Effect** gets the Knock-On design and never the presenter layout below: near-black #0B0B0D background; one photoreal hero object on the right 55% (no faces, no real people, no logos, no banknote designs); one thin glowing red line (#E5202A) from the left edge through the object; a 2-4 word Anton headline on the left in cream #F2E6CF with exactly one word in red; the cream "KO" domino tile bottom-left; bottom-right left clear. The headline carries the film's opening hook and does not repeat the title. Generate on Higgsfield (gpt_image_2_6, 16:9, 2k, channel avatar media_id 96041143-ca7b-4f6f-a72b-93f6da325506 as the image reference); the full rules and the set so far are in the thumbnails project doc `knock-on-effect-thumbnail-system.md`. A film going to **DeFi Truth** gets the presenter layout (1280x720, three): frame from the film as background, darkened; Conrad's cut-out from `C:\Users\wayne\sourced-build\binance\thumbs\src\`; Anton headline in white with a black edge over a second line on a yellow bar; small "FINANCE" chip top left. **Conrad stands on the left and looks right, into the headline.** `cut_IMG_5688.png` (side glance) looks right, so it goes on the left; `cut_IMG_5678.png` (squint) looks left and only works on the right. Never mirror or alter his photo. Shrink the headline until it fits the frame, and look at the rendered sheet before sending. Before attaching any thumbnail, name the channel and check the design against it (Conrad, 27 Nov 2026: the Nixon film went up on The Knock-On Effect with the DeFi Truth layout). After saving in Studio, stay on the page until the image YouTube serves has changed.
- **Short** (vertical 1080x1920, 15-40 s, one surprising idea from the film, not a summary): cut it from Arthur's existing narration and public-domain or AI footage, so there is no new voice spend and no third-party interview clip to draw a claim. Cover hook in the first second, the same caption style lower in the frame, licensed music bed. Deliver titles, description and a cover frame with it.
- **Posts in Postiz** (the Postiz connector): list the channels, then write one post per relevant channel. History films go to The Knock-On Effect (YouTube), knockoneffectofficial and conrad zen (Instagram), Pulsezen (TikTok) and Conrad Zen (X); the ZenCore channels are for ZenCore, and DeFi Truth only if Conrad asks. Postiz cannot read files from the laptop: Conrad drops the Short and its cover into the upload box (or the media library), then the posts are created as drafts. X strips links, so write that post without one. Ask about the AI label per channel. Nothing is scheduled or published without his yes.
- **YouTube Studio**: the browser tool can only push files up to 3.8 MB, so open the upload dialog on the right channel and ask Conrad to drag the film in. Then fill in the title, description, thumbnail, "not made for kids", "AI was used: yes", no paid promotion, and save as **Private**. Attach the .srt after processing finishes. Give him the link, and remind him to read the copyright check before going public if the film carries third-party interview clips. Public only on his yes.