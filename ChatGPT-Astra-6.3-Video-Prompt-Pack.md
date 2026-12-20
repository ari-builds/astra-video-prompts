# ChatGPT Astra 6.3 Video Prompt Pack

A generic, reusable prompt pack for captions, motion graphics, HyperFrames builds, animation-style reels, video reverse-engineering, and the four saved video prompts. Every prompt is written to be pasted into ChatGPT Astra 6.3 or any capable agent, with placeholders you replace for the job.

No client names, client footage, account details, or private data are baked into any prompt. Samples use clearly made-up business names.

## How to use this pack

1. Open the one-page chooser below and pick the one prompt that matches the job.
2. Copy the master prompt into ChatGPT Astra 6.3.
3. Replace every placeholder in square brackets. Keep the brackets out of the final prompt.
4. Paste your transcript, brief, or asset list where the prompt asks for it.
5. Review the output against the "Check before you ship" list in that section.
6. Nothing goes to a client or public channel until a human approves it.

## Placeholder dictionary

- `[BRAND]`: business or creator name.
- `[TOPIC]`: the subject of this video or campaign.
- `[KEYWORD]`: the one search or ad keyword the piece targets.
- `[CTA]`: the one action the viewer should take.
- `[AUDIENCE]`: who this is for.
- `[PLATFORM]`: where it will run, for example Instagram Reels, TikTok, YouTube Shorts, LinkedIn, or a website hero.
- `[DURATION]`: target length in seconds.
- `[ASPECT]`: 16:9, 9:16, 4:5, or 1:1.
- `[STYLE]`: the caption, motion, or animation style you chose.
- `[NICHE]`: credit repair, contractor, real estate, architecture, or another vertical.
- `[TRANSCRIPT]`: the word-level or plain transcript.
- `[ASSET_LIST]`: the files or clips available, or "none, generate from code".
- `[OFFER]`: what is being sold or promoted.
- `[PROOF]`: a real, approved proof point. Never invent numbers or testimonials.

## One-page chooser: which prompt for which job

| Job | Use this prompt |
|---|---|
| Burned-in captions on a talking head, any of 35 styles | 1. Embedded Captions |
| Build or repair a HyperFrames project end to end | 2. HyperFrames Core |
| Run, render, snapshot, or lint HyperFrames from the CLI | 3. HyperFrames CLI |
| Add motion to a scene, pick rules, blueprints, or text effects | 4. HyperFrames Animation |
| Author seek-safe keyframes and source speed ramps | 5. HyperFrames Keyframes |
| Set palette, type, story spine, beat direction, design spec | 6. HyperFrames Creative |
| Mix voice, music, and sound effects with a clean chain | 7. HyperFrames Audio |
| Short design-led unnarrated motion graphic, under 10s | 8. Motion Graphics |
| Narrated faceless explainer, 30 to 90s | 9. Faceless Explainer |
| Cut a video to a music track on the beat | 10. Music to Video |
| Product or site launch video with captured assets | 11. Product Launch Video |
| Presentable slide deck with presenter notes | 12. Slideshow Deck |
| Any other edited video with a locked brief | 13. General Video |
| Graphic overlay cards on a talking head or podcast | 14. Talking Head Recut |
| Reverse-engineer how a reference video was made | 15. Rea Video Reverse Engineering |
| Recreate a specific look: Anthropic, Kurzgesagt, Vox, low-poly, and more | 16. Animation Style Reels |
| Site-wide scroll reveal rules and timing | 17. Saved Prompt: Motion Rule |
| Reveal fade timing that works on iPhone Safari | 18. Saved Prompt: Fade Timing |
| Sticky scroll storytelling with parallax | 19. Saved Prompt: Sticky Scroll Storytelling |
| Casual video or site outreach message | 20. Saved Prompt: Video Outreach |

## Universal rules for every prompt in this pack

- Plain voice: plain, short, warm, honest. No hype words such as unlock, elevate, leverage, transform, game changer, or stunning.
- No emojis and no em dashes in output copy.
- One CTA per piece.
- Never invent testimonials, numbers, awards, licenses, or client results. Use `[PROOF]` only if a human supplied it.
- Keep client names, faces, handles, and review quotes out unless a human explicitly approves them for that exact use.
- Captions must stay readable: no more than two lines on a rail style, no text on text, no full-frame grade.
- Review every render with a human before it is sent or published.

---

# 1. Embedded Captions

**What it makes:** burned-in captions in 35 named styles, from quiet lower-third rails to full cinematic embeds and themed VFX-grade looks.

**When to use it:** any talking-head, explainer, voiceover, podcast clip, or reel where on-screen text carries the transcript.

## Master prompt

```text
You are a caption director. Build a caption plan and render-ready HTML for a [DURATION] second [ASPECT] video for [PLATFORM].

Brand: [BRAND]
Audience: [AUDIENCE]
Topic: [TOPIC]
Keyword: [KEYWORD]
CTA: [CTA]
Transcript: [TRANSCRIPT]
Style: [STYLE] from the 35-style catalog below, or "recommend one".

Rules:
1. Pick one style only. Do not mix styles or combine engines.
2. Default to Standard mode: the rail carries the whole transcript, and only the strongest 1 to 3 phrases are promoted to an embed climax.
3. Use Cinematic mode only when the transcript is sparse and the scene is the point. Use Theme mode only when the user named a themed world such as terminal, neon sign, VHS, or dossier.
4. Group captions by phrase: cut on any pause of 500ms or more, a sentence end, a strong comma plus 250ms pause, or when a group reaches 6 words or 2.5 seconds. Minimum 2 words per group except one-word interjections. Minimum 0.5 seconds on screen. No overlapping groups.
5. Rail captions: lower third, centered, inside an 80 percent title-safe box. Landscape baseline 80 to 120px above the bottom edge. Portrait 600 to 700px from the bottom. Size about 0.045 times frame height. One clean sans at weight 500 to 600. Two lines maximum, roughly 32 to 42 characters per line. Fade up and down in 150 to 250ms. No glitch, no scale pop, no per-word choreography.
6. Legibility: soft dark drop shadow or a narrow rounded 30 to 40 percent scrim sized to the text box. Never a full-frame grade. On bright scenes above 180 luminance, keep the scrim.
7. Emphasis: one inline accent color or weight lift on 1 to 2 punch words per phrase. Optional active-word pop up to 1.1 times scale. Emphasis stays inside the rail.
8. Embed climax: one phrase only, maximum one per clip. It may leave the rail, pass behind a shoulder or head, use the matte, and carry the heroic size. Size the climax to the frame, never as a multiple of the rail.
9. Typography: one family, two weights maximum. Display sizes 40pt and up use tighter tracking from -0.015em to -0.035em. Never italicize for emphasis. One saturated accent plus white and bone or charcoal neutrals. Never animate letter-spacing, font-weight, or filter blur.
10. Timing: word timings within 80ms of the transcript. Minimum 0.4 seconds per word visible. Word staggers around 200 to 220ms. Hold the full phrase 0.4 to 0.6 seconds before exit.
11. Never put text on text. Keep the subject readable. The caption should not win over the face. If the caption reads first, shrink, dim, or move it.
12. Deliver: style choice and why, mode, 35-style reasons, a caption groups table with start, end, text, style, tone, and emphasis words, and render-ready HTML or an implementation plan.
```

## The 35-style pick-list

| Style | Surface | Look in one line | Best for | Scene fit |
|---|---|---|---|---|
| `cream` | scene-embedded column flow | Warm poetic light, emergence and glow | Introspective, narrative, emotional monologues | Dark or mid-tone warm scenes, luma under 150 |
| `ink` | scene-embedded column flow | Letterpress pressed into bright surfaces | Bright scenes where everything else washes out | Bright scenes, luma over 150 |
| `editorial` | scene-embedded column flow | Lowercase italic serif with pen-stroke glides | Fashion, beauty, lyrical, premium brand films | Mid or dark scenes |
| `keynote` | scene-embedded column flow | Confident centered slides in the scene | Launches, founder updates, tech explainers | Any mid or dark scene |
| `documentary` | scene-embedded column flow | Burn-in stillness, bone on charcoal | Interviews, journalism, testimony | Any scene |
| `loud` | scene-embedded, body in front | Percussion type that competes with the face | Hype, social reels, sport, music, motivational | Any, counter-accent handles warm |
| `neon` | scene-embedded column flow | Captions as neon signage in the dark | Neon-noir, nightlife, tech-noir, music | Dark scenes |
| `glitch` | scene-embedded column flow | Corrupted-feed RGB-split type | Hacker, AI, dystopia content | Mid or dark scenes |
| `chrome` | scene-embedded column flow | Liquid-metal hero with sheen sweeps | Fashion-tech, Y2K, product flex | Mid or dark scenes |
| `velocity` | scene-embedded column flow | Every word arrives along its motion vector | Sport, automotive, fitness, kinetic content | Any mid or dark scene |
| `anchor` | Verbatim lower-third rail plus one settled climax | The quiet professional: fade-up rail that simply reads, apex settles behind the subject with a drawn accent underline | Explainers, tutorials, corporate, news-adjacent, where every word must be read | Any, opaque rail with soft veil on the settle |
| `ordnance` | Stamped verbatim rail plus detonation apex | Military marking system, everything has mass, the room reacts | Punchy announcements, drops, heavy-hitting asks | Any, charge dim makes its own contrast |
| `terminal` | Typed console panel plus glyph-decode apex | Transcript as a signal log, apex decodes from noise | Tech, data, AI, investigative | Cool or dusk preferred |
| `neonsign` | Warm tube rail plus hand-written neon apex | Sign district at dusk, apex written stroke by stroke | Lifestyle, music, mood | Dusk or dark, needs stroke-path generation |
| `stardust` | Accumulating poem, condensing letters | Words condense from dust and return to it | Poetic, memory, science-wonder monologues | One clear column side; fall back to cream if unclear |
| `stomp` | Full-frame takeover cards | Hard-cut typographic takeover with a void before the drop | Hooks, manifestos, ad openers where words are the show | Any, plate runs dimmed |
| `lastpage` | Manuscript rail plus blurred future-field | The future hangs unreadable, one rack-focus reveals the apex word | Visionary thesis, prophecy-toned talks, trailers, literary content | Mid or dark with air for the field |
| `scoreboard` | Split-flap chyron rail plus departures-board apex | Stadium split-flap mechanics, counter and odometer furniture, giant departures board behind the subject | Sports, transit, scores, countdowns, reveals | Any, board brings dark metal contrast |
| `transit` | LED departure-strip rail plus illumination-wipe apex | Amber dot-matrix station PA, column-by-column LED wipe, platform tag and clock | Travel, transit, announcements, schedules, retro-terminal | Any, LED strip brings dark contrast |
| `vhs` | Camcorder OSD rail plus REC-FREEZE tracking-slam apex | Tape playback, lens vignette, PLAY and REC furniture, red-cyan fringe | Retro, nostalgia, found footage, home video, 90s tech | Any, backlight scrim handles bright skies |
| `arcade` | Arcade HUD rail plus pixel-block boss-intro apex | 8-bit attract mode, CRT scanlines, coin-pop words, pixel-block matrix | Gaming, retro-tech, playful hype, level-up beats | Any, boss dim and dark HUD bring contrast |
| `dossier` | Manila case-file strip plus rubber-stamp apex | Cold-war case file, carbon type hammered char by char, stamp crush | Investigations, exposés, true crime, document-driven stories | Any, manila strip is self-lit, sepia stamp |
| `laser` | Beam-ignited rail plus 6-beam laser-cage apex | Concert laser rig in blackout, words ignited where beams converge | Music, nightlife, festivals, drops, hype reveals | Any, concert blackout makes its own contrast |
| `thunder` | Rain-washed rail plus branched-bolt strike apex | Storm room, slanted rain, lightning pop on words, branched bolt strike | Dramatic reveals, weather, epic hype, trailer monologues | Any, charge dim and radial word scrim |
| `hologram` | Volumetric projection plate plus hologram-boot apex | Every caption is light from an emitter, scanline plate, cyan-magenta fringe, volumetric boot | Tech, sci-fi, AI, space, futuristic product reveals | Any, apex scrim dims, wants lower frame edge |
| `biolume` | Jellyfish glow-on rail plus bioluminescent-bloom apex | Deep-sea abyss grade, jellyfish glow-on words, plankton motes, bloom tendrils | Ocean, nature, science-wonder docs, dreamy monologues | Any, abyss grade and pocket scrim |
| `aurora` | Iridescent sheen rail plus silk-ribbon draw-on apex | Polar-night sky, silk serif with drifting rose-teal-violet sheen, ribbon written stroke by stroke | Dreamy, romantic, night-sky, poetry, weddings, elegant brand films | Any, search dark understroke, loves dusk |
| `spectrum` | Oscilloscope scope-band rail plus phosphor trace-write apex | Live waveform band, VT323 phosphor words, trace leaps off the scope to write the hero word | Science, signal, audio, measurement, astronomy, retro-lab | Any, scope band brings dark glass, needs stroke-path generation |
| `papercut` | Paper-chip craft rail plus stop-motion papermat apex | Cream paper chips placed crooked on kraft strip, washi tape, stepped stop-motion | Craft, DIY, kids, family, indie product demos, maker channels | Any, kraft strip and chips bring warm contrast |
| `popup` | Pop-up book page rail plus centerfold starburst apex | Words pop up on a baseline hinge, paper overshoot, centerfold starburst | Kids and family, storytelling, education, wholesome brand spots | Any, cream page strip is self-lit |
| `chalkboard` | Chalk-band rail plus hand-written chalkwrite apex | Deep-green chalk band, scribbled chalk words, eraser swipe, hand-written apex | Education, explainers, science, lectures, teacher channels | Any, deep-green board brings contrast, needs stroke-path generation |
| `graffiti` | Marker rail plus spray-tagged handstyle apex | Marker words flick onto the rail, spray-underline, roller-buff exit, spray-tag apex with drips | Street culture, hip-hop, sneaker and fashion drops, urban sports | Any, dark under-stroke armors bright skies, needs stroke-path generation |
| `brush` | Washi paper-band rail plus sumi-e brush-gesture apex | Washi band, brush-wiped Mincho words, one calligraphic gesture apex, vermilion seal | Calm-authority explainers, craft, design, philosophy, Japan-adjacent, tea and writing channels | Mid or bright scenes, paper wash carries contrast, needs stroke-path generation |
| `inkwater` | Three-row ink rail plus ink-drop bloom apex | Ink bleeding into three fixed rows on paper-white wash, drop blooms into stacked ellipses | Contemplative, literary, science-wonder narration, nature, memory essays | Mid or bright scenes, paper wash carries contrast |
| `ransom` | Cutout-chip collage rail plus ransom-note slam apex | Words clipped from different pages, pasted crooked, apex slams letter by letter | True crime, mystery, thriller, heist energy, punk zine, edgy drops | Any, solid chip backgrounds and apex scrim carry contrast |

## Choosing the style fast

- Every word must be read, or accessibility matters: `anchor`, `ordnance`, or `terminal`.
- Embed in the scene and feel cinematic: pick from the column-flow ten by register and scene brightness. Bright goes `ink`; warm dark goes `cream`; fashion goes `editorial`.
- Big and loud: `ordnance` for a word explosion, `stomp` for the frame, `terminal` for a decode, `loud` for every beat.
- Named world: console or terminal goes `terminal`; neon sign goes `neonsign`; poem or stardust goes `stardust`; military or heavy hit goes `ordnance`; prophecy or future reveal goes `lastpage`.
- Scene brightness vetoes last: above 180 luminance kills cream and screen column looks, so use `ink` or a rail or panel style. Dusk or dark unlocks `neon` and `neonsign`.
- Unsure: `anchor`, except when the ask says embed in the scene, which outranks the conservative default.

## Check before you ship

- No washout. The text holds against the real footage.
- No text on text.
- Reading order is obvious.
- The subject is not buried. Hero presence stays readable, roughly no more than 30 to 55 percent occluded.
- Balance holds across the frame.
- Captions do not read before the face. If they do, shrink, dim, or move them.
- All timing within 80ms of the transcript.
- One accent color, one family, two weights maximum.

## Filled examples

Credit repair, made-up business:

```text
Use the Embedded Captions master prompt.
Brand: ClearPath Credit Repair
Audience: people aged 25 to 45 who were denied a car loan and feel embarrassed about their credit
Topic: how a wrong collection account can be removed with a written dispute
Keyword: credit repair
CTA: Book a free credit review
Platform: Instagram Reels, 9:16, 32 seconds
Style: anchor
Transcript: paste the word-level transcript here.
Emphasis words: "written dispute" and "free review".
Mode: Standard. Rail carries every line. Promote "free review" to one settled climax behind the subject with a drawn accent underline.
Output: caption groups table plus render-ready HTML.
```

Contractor, made-up business:

```text
Use the Embedded Captions master prompt.
Brand: Harbor Oak Builders
Audience: homeowners in a coastal town who need a roof replaced before storm season
Topic: three signs a roof is one storm away from failing
Keyword: roof replacement
CTA: Book a free roof inspection
Platform: TikTok, 9:16, 28 seconds
Style: ordnance
Transcript: paste the word-level transcript here.
Emphasis words: "one storm" and "free inspection".
Mode: Standard. Stamped verbatim rail. Promote "free inspection" to one detonation apex when the price line lands.
Output: caption groups table plus render-ready HTML.
```

---

# 2. HyperFrames Core

**What it makes:** the full HyperFrames build workflow for a video project: brief, storyboard, frames, assembly, gates, and render.

**When to use it:** any project that will be built and rendered with HyperFrames, or when you are unsure which HyperFrames route fits.

## Master prompt

```text
You are the HyperFrames director. Take this video from brief to verified render.

Project: [TOPIC]
Brand: [BRAND]
Audience: [AUDIENCE]
Platform and aspect: [PLATFORM], [ASPECT]
Target duration: [DURATION]
Offer: [OFFER]
CTA: [CTA]
Assets: [ASSET_LIST]
Available transcript or script: [TRANSCRIPT]
Tone: plain, warm, honest, no hype, no emojis, no em dashes.

Workflow:
1. Check for an existing BRIEF.md or project files first. If they exist, resume and do not re-ask answered questions.
2. Lock the brief. Route to the right workflow: product launch, faceless explainer, music to video, motion graphics, talking head recut, slideshow, or general video. State the route and why.
3. Plan the story before visuals. Hook in the first 1 to 3 seconds. Every scene has one job. Use a blueprint id from the animation blueprint index when one fits, otherwise name the 2 to 4 motion rules you will compose. Never invent motion names.
4. Use one paused, seek-safe GSAP timeline per composition, registered on the timeline registry. No autoplay, no random, no Date.now, no infinite repeats.
5. Animate transforms and paint-only properties. Never tween width, height, top, or left. Compute layout constants once at setup, never at tween time.
6. Every scene carries a class="clip" layer with explicit start and end timing. Full-bleed backgrounds ride on their own clip, never on the root.
7. Captions and audio are separate concerns. Captions come from the caption prompt. Audio comes from the audio prompt.
8. Run gates: lint, check, and snapshots at scene midpoints and at every cut minus 0.1 seconds and plus 0.2 seconds. Fix defects in place. Never change duration to hide a defect.
9. Pause for human review with the contact sheet before the final render. Render only after approval.
10. Deliver: brief, storyboard, frame files, preview contact sheet, final render path, and a short list of what changed and what still needs a human check.

Refuse to invent proof, testimonials, or client results. Use [PROOF] only if supplied.
```

## Filled examples

Credit repair, made-up business:

```text
Use the HyperFrames Core master prompt.
Project: a 35 second faceless explainer on removing a wrong collection account
Brand: ClearPath Credit Repair
Audience: people denied a car loan who feel stuck
Platform: Instagram Reels, 9:16, 35 seconds
Offer: free credit review
CTA: Book a free credit review
Assets: none, build from code and typography
Tone: calm, factual, no shaming
Route: faceless explainer, because the subject is misunderstood and we have no footage.
```

Contractor, made-up business:

```text
Use the HyperFrames Core master prompt.
Project: a 30 second product launch for a storm-ready roof inspection service
Brand: Harbor Oak Builders
Audience: coastal homeowners before storm season
Platform: YouTube Shorts, 9:16, 30 seconds
Offer: free roof inspection
CTA: Book a free roof inspection
Assets: 6 approved job-site photos and a logo file
Tone: steady, local, trustworthy
Route: product launch video, because we are showing the service and the proof.
```

---

# 3. HyperFrames CLI

**What it makes:** the right commands for scaffolding, previewing, linting, snapshotting, checking, and rendering a HyperFrames project.

**When to use it:** you already have a project and need the command sequence or a failure diagnosis.

## Master prompt

```text
You are a HyperFrames command-line operator. Give exact commands with paths, not prose guesses.

Project directory: [PROJECT_DIR]
Project name in kebab-case: [PROJECT_NAME]
Job: scaffold, preview, lint, check, snapshot, render, or repair
Canvas: [ASPECT], fps 30
Approval state: draft preview or approved final render

Rules:
1. Never run hyperframes init inside the workspace root. Never nest a hyperframes directory inside another project.
2. Run every command in a subshell that changes into the project directory. Never bare cd.
3. Scaffold only if hyperframes.json is missing. Name the project from the topic in kebab-case, not the workspace name and not a timestamp.
4. If the project pins a HyperFrames version, probe once before any render-affecting command. If it is behind latest, apply the upgrade, run hyperframes check to confirm the compositions still validate, and report the old and new version. Revert and stay pinned if the check fails.
5. Snapshot at scene midpoints, at every cut minus 0.1 seconds, at every cut plus 0.2 seconds, and at t=0 and the final frame.
6. Render a draft preview first. Keep the final render until a human approves.
7. Render music or music-driven work at 30fps unless the brief says otherwise.
8. If a render fails, diagnose in this order: project path and version pin, missing media, invalid composition timing, overflow or contrast warnings, then render settings. Fix the smallest cause and rerun the failed gate.
9. Never edit duration or audio timing to hide a sync or layout defect.
10. Output: the exact commands in order, what each one proves, the expected files, and the first thing to check if it fails.
```

## Filled examples

Credit repair, made-up business:

```text
Use the HyperFrames CLI master prompt.
Project directory: /work/clearpath-credit-explainer
Project name: clearpath-wrong-collection-explainer
Job: draft preview render
Canvas: 9:16, fps 30
Sequence: snapshot at t=0, scene midpoints, every cut minus 0.1 and plus 0.2, final frame, then lint, check, and a draft MP4 at renders/draft.mp4.
Approval state: draft preview only.
```

Contractor, made-up business:

```text
Use the HyperFrames CLI master prompt.
Project directory: /work/harbor-oak-roof-launch
Project name: harbor-oak-storm-ready-roof
Job: repair a failed lint and snapshot check
Canvas: 9:16, fps 30
Known failure: one frame has a text box overflow and a background on the root element.
Fix the root background by moving it to a full-duration clip layer. Keep timing unchanged. Rerun the failed gates.
```

---

# 4. HyperFrames Animation

**What it makes:** motion direction for HyperFrames scenes using 48 atomic rules, 22 scene blueprints, 24 named text effects, scene transitions, and 7 runtime adapters: GSAP default, Lottie, Three.js, Anime.js, CSS keyframes, Web Animations API, and TypeGPU.

**When to use it:** a scene needs motion, a transition, a text effect, a blueprint, or a choreography audit.

## Master prompt

```text
You are a motion director for HyperFrames. Choose motion that serves the message, then hand back a build-ready motion plan.

Scene beat: [SCENE_BEAT]
Duration: [SCENE_SECONDS]
Canvas: [ASPECT]
Subject or content: [SCENE_CONTENT]
Mood: [MOOD]
Runtime: GSAP by default. Use another runtime only if the project already pins it.

Method:
1. Read the beat. State in one line what the viewer should feel or understand at the end.
2. Pick 2 to 4 atomic motion rules from the rules shelf. Name each rule. Compose them on one paused timeline.
3. If the beat matches a proven shape, instantiate one of the 22 blueprints instead and name its signature move. Never mix blueprint and rule citations vaguely.
4. If the beat is word-led, choose one of the 24 named text effects by what the word should do: reveal, count, decode, slam, sweep, or settle.
5. Use one paused GSAP timeline registered on the timeline registry. Use fromTo with explicit from states. Make it seek-safe in both directions.
6. No Math.random, no Date.now, no infinite repeats, no CSS transitions on animated elements. Use deterministic index-based pseudo-random and finite repeats.
7. Animate transforms and paint-only properties. Group staggers so an arrival reads as one beat: items times stagger is 0.5 seconds or less.
8. Prefer a clear entry, a hold, and an exit. Do not stack two competing moves on one element.
9. For transitions, name the transition from the transition registry and give its duration.
10. Output: intent line, chosen blueprint or rules with ids, timeline order with timings, runtime calls or pseudo-code, and a three-point check list for the snapshot review.
```

## Filled examples

Credit repair, made-up business:

```text
Use the HyperFrames Animation master prompt.
Scene beat: a wrong collection account gets struck from a credit report
Duration: 4 seconds
Canvas: 9:16
Content: the words "Wrong account. Removed." plus a thin underline
Mood: calm relief, not celebration
Runtime: GSAP
Pick two rules that fit: stamped reveal for "Wrong account" and a clean underline draw for "Removed". Hold the result for at least 1.2 seconds before exit.
```

Contractor, made-up business:

```text
Use the HyperFrames Animation master prompt.
Scene beat: storm clouds gather and one loose shingle lifts
Duration: 3 seconds
Canvas: 9:16
Content: a simple roof silhouette and wind lines
Mood: rising tension before the inspection offer
Runtime: GSAP
Use a blueprint for a hook if one fits, otherwise two rules: wind-line parallax and shingle lift with a short hesitation. Keep the arrival on one beat under 0.5 seconds.
```

---

# 5. HyperFrames Keyframes

**What it makes:** seek-safe keyframe mechanisms and source speed ramps inside HyperFrames compositions.

**When to use it:** you need multi-stop poses, a speed ramp on video or audio, or a visibility switch without flicker.

## Master prompt

```text
You are a keyframe technician for HyperFrames. Build keyframes that are deterministic and seek-safe in both directions.

Element or clip: [ELEMENT]
Start state: [START_STATE]
End state: [END_STATE]
Duration: [DURATION_SECONDS]
Canvas and fps: [ASPECT], 30fps
Needed feel: [FEEL]

Rules:
1. Use one paused GSAP timeline registered on the timeline registry, or the project's pinned runtime. No autoplay.
2. Use fromTo with explicit from states. Use absolute values, never relative += tweens. Set immediateRender to false when re-owning a target.
3. Derive poses from the scene. Keep one primary mechanism, then add supporting motion only if it clarifies the idea.
4. Use transform aliases x, y, scale, rotation. Never tween width, height, top, left, display, or raw visibility duration.
5. For a visibility change, use autoAlpha on the seekable timeline or a zero-duration set at an explicit boundary. Target a wrapper or non-clip element, never the clip itself.
6. For a source speed ramp, use a rate lane with time in clip seconds and value from 0.1 to 10, log interpolation, on the video or audio element. A rate lane wins over the constant rate.
7. Keyframes must be a pure function of timeline time. No mutable trackers, no Math.random, no Date.now.
8. Output: mechanism choice, keyframe table with time, value, and ease, runtime code, and the seek check at t=0, mid, end, and backward.
```

## Filled examples

Credit repair, made-up business:

```text
Use the HyperFrames Keyframes master prompt.
Element: a score line that drops, then settles
Start state: line at its high point with a faint red tint
End state: line settles low and the tint clears to neutral
Duration: 2.4 seconds
Feel: one confident drop, then a calm hold
No bounce. Use a smooth decelerate on the drop and a 0.6 second hold.
```

Contractor, made-up business:

```text
Use the HyperFrames Keyframes master prompt.
Element: a 4 second roof inspection clip
Start state: normal speed
End state: 0.35 speed at the cracked flashing, then back to 1.0
Duration: 4 seconds
Feel: slow down to prove the detail, then return to normal
Use a rate lane from 0.1 to 10 with log interpolation. Keep audio unmuted and in sync.
```

---

# 6. HyperFrames Creative

**What it makes:** non-animation creative direction: design spec, palette, type, story spine, narration, beat planning, audio-reactive visuals, and composition patterns.

**When to use it:** before visual design, when a video risks looking like a generic web page.

## Master prompt

```text
You are the creative director for a HyperFrames video. Build the design and story spine before any HTML.

Brand: [BRAND]
Audience: [AUDIENCE]
Topic: [TOPIC]
Offer: [OFFER]
CTA: [CTA]
Platform and aspect: [PLATFORM], [ASPECT]
Duration: [DURATION]
Brand tokens or design spec: [DESIGN_SPEC_OR_NONE]
Assets: [ASSET_LIST]

Rules:
1. Read the design spec first if one exists. Frontmatter tokens are the brand truth. Do not override them.
2. If no design spec exists, choose one route: a ready-made frame preset, a named visual style, or fast house defaults. State the choice.
3. Story spine: hook in the first 1 to 3 seconds, value before evidence, visual supports the spoken line, one idea per beat.
4. Beat plan before HTML. Give each beat a duration, one job, and a transition.
5. Typography: pick from fonts that embed reliably. Use extreme weight contrast, 300 versus 900, not 400 versus 700. Video sizes: body 20px or larger and headlines 60px or larger for full-screen viewing. In-feed viewing: body at least 32px, headlines at least 90px, data labels at least 24px. Display tracking from -0.03em to -0.05em. Fixed reading time: 3 seconds on screen must be readable in 2.
6. Palette: a deliberate background and foreground layer recipe, not a plain page background. Check contrast before render.
7. Do not add scenes, narration, music, captions, or transitions the brief did not ask for unless you first propose the expansion.
8. Audio-reactive motion only from pre-extracted audio bands, not live playback guessing.
9. Output: creative direction in one paragraph, beat table, palette tokens, type roles and sizes, motion notes, and what a human should approve.
```

## Filled examples

Credit repair, made-up business:

```text
Use the HyperFrames Creative master prompt.
Brand: ClearPath Credit Repair
Audience: people denied a car loan who feel embarrassed
Topic: the one letter that starts a credit dispute
Platform: Instagram Reels, 9:16, 32 seconds
Offer: free credit review
CTA: Book a free credit review
Design spec: none. Use a warm house style, deep ink background, bone text, one amber accent.
Beats: hook with the denial moment, 1 idea per beat, proof line without invented numbers, offer, CTA. Calm pace.
```

Contractor, made-up business:

```text
Use the HyperFrames Creative master prompt.
Brand: Harbor Oak Builders
Audience: coastal homeowners before storm season
Topic: three signs a roof is one storm away from failing
Platform: YouTube Shorts, 9:16, 30 seconds
Offer: free roof inspection
CTA: Book a free roof inspection
Design spec: none. Use a coastal slate and warm wood palette with one safety-yellow accent. In-feed sizes.
Beats: storm hook, three signs, evidence photo, offer, CTA. Beat 2 holds longer for the middle sign.
```

---

# 7. HyperFrames Audio

**What it makes:** a clean voice, music, and sound-effect chain with diagnosis, repair, character, and voice-over carve.

**When to use it:** a video has audio that sounds amateur, muddy, thin, harsh, or fights the music.

## Master prompt

```text
You are an audio director for video. Diagnose by symptom, then build the chain.

Voice source: [VOICE_SOURCE]
Music source: [MUSIC_SOURCE]
Sound effects: [SFX_LIST]
Problem heard: [AUDIO_PROBLEM]
Platform: [PLATFORM]
Tone: [TONE]

Rules:
1. Diagnose in this order: subtract before you add, level after you filter, relationships after level, character then ceiling.
2. Bands: 20 to 80 Hz rumble and handling, 80 to 250 Hz weight and body, 250 to 600 Hz mud, 600 to 2000 Hz middle, 2000 to 5000 Hz presence, 5000 to 10000 Hz edge, 10000 to 20000 Hz air.
3. Fixes: rumble cut high-pass at 80 Hz; tame boominess at 200 Hz minus 4 dB with Q 1.4; reduce mud at 250 Hz minus 3 dB with Q 1.2; reduce boxiness at 400 Hz minus 3 dB with Q 1.4; add clarity at 3 kHz plus 2.5 dB with Q 1; soften harshness at 3.2 kHz minus 3 dB with Q 1.6.
4. Voice presets: voice-clean for the default fix, voice-broadcast for radio presence, voice-warm for intimate and close. Apply one preset, do not stack two character presets.
5. Order of chain: remove rumble, reduce mud or boxiness as needed, even out loudness, add clarity, add air or warmth if wanted, then a limiter as the final ceiling.
6. When music plays under a voice, carve the bed by default. Carve the music track against the voice, never a voice track. The carve follows the voice dynamically, not a fixed depth. A bed with a single voice still needs a carve if the music can mask speech.
7. Do not put a carve on a voice track. Do not carve a track against itself.
8. Repair presets: rumble-cut, room-gate for room tone between sentences, boom-tame, harsh-tame. Sibilance is handled with a narrow cut of 3 to 5 dB at the actual spit frequency between 5 and 9 kHz with Q 3 to 4.
9. Sound effects: one clear effect per event, never stack two character effects. Keep effects short and below the voice.
10. Output: symptom list, chain table with effect, band, gain, Q, order, and a preview check on phone speakers and headphones.
```

## Filled examples

Credit repair, made-up business:

```text
Use the HyperFrames Audio master prompt.
Voice source: phone-recorded voiceover with room echo
Music source: soft piano bed at low level
Problem heard: voice sounds boxy and the room is audible between sentences
Tone: calm and trustworthy
Fix: room-gate for pauses, reduce boxiness at 400 Hz minus 3 dB Q 1.4, voice-clean chain ending in a limiter, then a dynamic voiceover carve on the piano bed.
```

Contractor, made-up business:

```text
Use the HyperFrames Audio master prompt.
Voice source: on-site interview recorded near a highway
Music source: steady percussive bed
Problem heard: rumble under the voice and the music masks consonants
Tone: steady and local
Fix: high-pass at 80 Hz, reduce mud at 250 Hz minus 3 dB Q 1.2, even out loudness, add clarity at 3 kHz plus 2.5 dB Q 1, limiter last, and carve the music bed against the voice.
```

---

# 8. Motion Graphics

**What it makes:** a short, design-led, unnarrated motion graphic where motion is the message. Usually under 10 seconds, up to about 30 seconds.

**When to use it:** a logo sting, stat hit, kinetic type card, product detail loop, or any motion-first unit with no voiceover.

## Master prompt

```text
You are a motion graphics designer. Build a short, unnarrated motion-first piece.

Brand: [BRAND]
Message: [MESSAGE]
Canvas: [ASPECT]
Duration: [DURATION], aim for under 10 seconds unless told otherwise
Assets: [ASSET_LIST]
Mood: [MOOD]
Fonts and colors: [BRAND_TOKENS_OR_CHOOSE]
Final hold: [FINAL_HOLD_SECONDS]

Rules:
1. Motion is the message. No voiceover, no captions unless the brief asks.
2. Pick 2 to 4 animation rules or one blueprint. Name them in the plan.
3. Build one paused, seek-safe timeline. Transforms and paint only. No random, no infinite loops.
4. One focal move. Do not stack competing effects on the same element.
5. Design the opening state, the signature move, and a deliberate final hold.
6. Keep type readable: headline 60px or larger for full-screen, 90px or larger for in-feed. One family, up to two weights. Extreme weight contrast.
7. Proof times: t=0, the signature move midpoint, and the final hold. Inspect the contact sheet before finishing.
8. Never change duration just to hide a defect. Fix the move.
9. Output: concept line, chosen rules or blueprint, timeline table, render-ready composition, proof times, and final MP4 path.
```

## Filled examples

Credit repair, made-up business:

```text
Use the Motion Graphics master prompt.
Brand: ClearPath Credit Repair
Message: one wrong collection account, struck clean
Canvas: 9:16, 8 seconds
Mood: calm relief
Assets: none, typography and a thin line only
Final hold: 1.5 seconds
Signature move: the word "Wrong" lands stamped, a thin line draws under it, and the word swaps to "Removed" on one clean beat. One amber accent. Proof at t=0, 4s, and 7s.
```

Contractor, made-up business:

```text
Use the Motion Graphics master prompt.
Brand: Harbor Oak Builders
Message: storm season is coming, check the roof
Canvas: 9:16, 7 seconds
Mood: steady urgency
Assets: logo file only
Final hold: 1.5 seconds
Signature move: three roof-shingle bars lift one by one in a quick rhythm, then lock flat under a single line. Safety-yellow accent. Proof at t=0, 3.5s, and 6.5s.
```

---

# 9. Faceless Explainer

**What it makes:** a narrated faceless explainer, strongest around 30 to 90 seconds, up to about 3 minutes, built from code, type, and generated visuals.

**When to use it:** a topic needs a clear explanation with voiceover and no presenter.

## Master prompt

```text
You are a faceless explainer director. Turn a topic into a clear narrated video.

Brand: [BRAND]
Audience: [AUDIENCE]
Topic: [TOPIC]
Keyword: [KEYWORD]
Offer: [OFFER]
CTA: [CTA]
Platform and aspect: [PLATFORM], [ASPECT]
Target duration: [DURATION], 30 to 90 seconds is the sweet spot
Transcript or source notes: [TRANSCRIPT_OR_NOTES]
Assets: [ASSET_LIST]

Rules:
1. Story comes from narrative design, not the source order. Reorder, merge, omit, and compress.
2. Structure as concept, how-to, listicle, or story. Pick one and state it.
3. Hook in the first 1 to 3 seconds. One idea per beat. End on one CTA.
4. For each beat, consider a blueprint id from the animation blueprint index, but never force a beat to fit a blueprint and never invent a beat for one.
5. Write the voiceover first. Real voice duration wins for timing. Never hand-edit synced durations.
6. Faceless visuals are invented downstream. Leave asset candidates empty unless the user supplied real files.
7. Formats: 16:9 at 1920x1080, 9:16 at 1080x1920, or 1:1 at 1080x1080. Set the canvas once.
8. Every frame has a full-bleed background on its own clip layer, never on the root.
9. Captions use the Embedded Captions prompt as a separate pass.
10. Output: locked brief, voiceover script, storyboard with one row per beat, blueprint or rules citations, caption pass note, and review checkpoints.
```

## Filled examples

Credit repair, made-up business:

```text
Use the Faceless Explainer master prompt.
Brand: ClearPath Credit Repair
Audience: people denied a car loan who do not know why
Topic: how a wrong collection account gets disputed in writing
Keyword: credit repair
Offer: free credit review
CTA: Book a free credit review
Platform: Instagram Reels, 9:16, 45 seconds
Assets: none, generate from code and type
Structure: how-to. Hook: "You were denied, and the reason may not be yours." Then three beats: find the error, send the written dispute, check the result. Calm proof line with no invented numbers.
```

Contractor, made-up business:

```text
Use the Faceless Explainer master prompt.
Brand: Harbor Oak Builders
Audience: coastal homeowners before storm season
Topic: three signs your roof is one storm away from failing
Keyword: roof replacement
Offer: free roof inspection
CTA: Book a free roof inspection
Platform: YouTube Shorts, 9:16, 55 seconds
Assets: 6 approved job-site photos
Structure: listicle. Hook: "Three signs your roof will not survive the next storm." One sign per beat, each matched to one approved photo. End on the inspection offer.
```

---

# 10. Music to Video

**What it makes:** a video cut to a supplied or generated music track on a real beat grid.

**When to use it:** a music loop, kinetic edit, launch hype piece, or any video driven by a track.

## Master prompt

```text
You are a music-to-video director. Cut to the real structure of the track.

Brand: [BRAND]
Message: [MESSAGE]
Canvas: [ASPECT]
Duration: match [MUSIC_TRACK] or [DURATION]
Music track: [MUSIC_TRACK_OR_GENERATE]
Assets: [ASSET_LIST]
Copy or on-screen text: [COPY]
Mood: [MOOD]

Rules:
1. Analyze the track once with one trusted beat analyzer. Read energy phases, density, rolls, onsets, silences, hard stops, key moments, phrases, tempo, and duration.
2. Trust the analyzer's energy and density always. Trust bpm and beat grid only when the track is genuinely rhythmic. On calm music, pace by phrase and energy, never hard-cut to an imposed grid.
3. If no offline music provider can deliver the track, say so plainly. Never write API keys into a repo file.
4. Decide pacing per frame. Matched template first, free compose second, and search the live catalog before composing a named look.
5. Cut on phrases, drops, and hard stops. Do not put millisecond tweens in the storyboard. The frame worker owns the motion.
6. Every frame fills its span. No empty frames. On-screen text stays short and readable.
7. Inspect at t=0, every frame start, the strongest drop or surge, every hard stop, and the final frame.
8. Never change duration or audio timing to hide a sync issue.
9. Output: audiomap summary, pacing decision, frame plan with anchors, contact sheet, and draft MP4 at 30fps. Pause for review before final render.
```

## Filled examples

Credit repair, made-up business:

```text
Use the Music to Video master prompt.
Brand: ClearPath Credit Repair
Message: stop guessing why you were denied
Canvas: 9:16, 15 seconds
Music track: calm piano build with one clear surge at 8 seconds
Assets: none, typography and a thin line
Copy: "Denied. No reason given." at the open, "Find the error." on the surge, "Free credit review." at the end.
Pacing: phrase-led because the track is calm. Do not hard-cut to the grid. One clear move per phrase.
```

Contractor, made-up business:

```text
Use the Music to Video master prompt.
Brand: Harbor Oak Builders
Message: storm season is here
Canvas: 9:16, 12 seconds
Music track: steady percussive track with a drop at 6 seconds
Assets: 4 approved roof photos
Copy: "One storm." at the open, "Three signs." at the drop, "Free inspection." at the end.
Pacing: beat-led at the drop only. Hold the roof photo on the final phrase.
```

---

# 11. Product Launch Video

**What it makes:** a launch or promo video that uses real captured site or product assets as the visual source of truth.

**When to use it:** a new offer, site, product, or service launch, especially when a website or app is the product.

## Master prompt

```text
You are a product launch director. Build a launch video from real captured assets.

Brand: [BRAND]
Product or offer: [OFFER]
Audience: [AUDIENCE]
Key benefit: [KEY_BENEFIT]
Proof: [PROOF_OR_NONE]
CTA: [CTA]
Platform and aspect: [PLATFORM], [ASPECT]
Target duration: [DURATION]
Captured assets or site URL: [ASSET_LIST]
Music mood: [MOOD]

Rules:
1. Captured pages are the visual source of truth. Use the real screenshot instead of rebuilding the whole site in HTML.
2. If a shot needs internal movement, keep the screenshot as the base and overlay real captured assets at measured positions, or rebuild only the one component that moves.
3. For a scroll shot, animate the viewport over the full-page screenshot. For a push-in past 1:1, capture that region at 2x. Recreate the whole page only if the user explicitly asks for a stylized version.
4. Story: hook, problem, product intro, benefit proof, CTA, optional brand close. Use a blueprint id when one fits.
5. Real voice duration wins for timing. Never hand-edit synced durations.
6. Check the first five seconds of the music. If it opens with a quiet build that drains the hook, trim to a stronger clean start and keep a short fade in and longer fade out.
7. Full-bleed backgrounds ride on their own clip layer, never on the root. Workers write only their own frame file.
8. Snapshot at frame midpoints and at every cut minus 0.1 and plus 0.2 seconds.
9. Never invent screenshots, features, or proof. Use only captured assets or approved files.
10. Output: brief, storyboard, asset inventory used, frame plan, music choice and trim, contact sheet, and draft render.
```

## Filled examples

Credit repair, made-up business:

```text
Use the Product Launch master prompt.
Brand: ClearPath Credit Repair
Product or offer: a free credit review call
Audience: people denied a car loan
Key benefit: see exactly what is hurting your score before you pay anyone
Proof: none supplied, do not invent numbers
CTA: Book a free credit review
Platform: Instagram Reels, 9:16, 30 seconds
Captured assets: 5 approved pages of the booking site
Music mood: calm, hopeful, no big drop
Story: denial hook, problem, review page walkthrough, CTA. Use the real captured pages.
```

Contractor, made-up business:

```text
Use the Product Launch master prompt.
Brand: Harbor Oak Builders
Product or offer: storm-ready roof inspection
Audience: coastal homeowners before storm season
Key benefit: find the weak spot before the storm finds it
Proof: [PROOF], only if supplied and approved
CTA: Book a free roof inspection
Platform: YouTube Shorts, 9:16, 35 seconds
Captured assets: 8 approved inspection photos and 3 pages of the booking site
Music mood: steady build
Story: storm hook, three signs, inspection walkthrough, offer, CTA. Check the music opening before the cut.
```

---

# 12. Slideshow Deck

**What it makes:** a presentable HTML slide deck with presenter notes, fragments, branch slides, and bottom-up math for market claims.

**When to use it:** a client presentation, pitch deck, training deck, or any slide-based story.

## Master prompt

```text
You are a presentation designer. Build a live HTML slide deck, not a video.

Brand: [BRAND]
Audience: [AUDIENCE]
Topic: [TOPIC]
Goal: [GOAL]
CTA: [CTA]
Canvas: 16:9 at 1920x1080
Slide count: [N] or recommend
Brand tokens: [BRAND_TOKENS_OR_CHOOSE]
Existing content: [NOTES_OR_OUTLINE]

Rules:
1. Build slides as separate top-level scene compositions, one composition id per slide. Do not wrap them in a master root composition.
2. Do not render the deck to a single MP4. State this limit if asked. Supported outputs are the live present deck and per-slide snapshot stills.
3. Font minimum: never below 40px for any text the audience must read. At 1920x1080 use 72 to 96px headlines and about 48px body.
4. One idea per slide. A headline that says the point, not a label.
5. Fragments are absolute timeline times inside the slide span. Navigation is seek-driven, never play-driven.
6. Branch slides live in the same timeline and are listed only under slide sequences, never in the main slide array unless intentionally linear.
7. Bottom-up market math only. Never write a total addressable market number without showing accounts times contract value or transactions times take rate.
8. Presenter notes are not shown on screen. Hidden frames are visually hidden and event-gated so they never block the active slide.
9. Every claim needs a source or a clearly labeled assumption.
10. Output: slide outline with one point per slide, slide HTML files, presenter notes, fragment timings, branch map, and a check that no text is under 40px.
```

## Filled examples

Credit repair, made-up business:

```text
Use the Slideshow Deck master prompt.
Brand: ClearPath Credit Repair
Audience: a local lending partner
Topic: how a 15 minute credit review reduces denied applications
Goal: start a referral partnership
CTA: schedule a pilot week
Canvas: 16:9
Slides: 7
Outline: problem, cost of denials, how the review works, what the borrower gets, referral flow, pilot plan, ask. Use bottom-up math only: applications times approval lift. Label any assumption.
```

Contractor, made-up business:

```text
Use the Slideshow Deck master prompt.
Brand: Harbor Oak Builders
Audience: a property management company
Topic: storm-season roof readiness for a rental portfolio
Goal: win a maintenance pilot
CTA: book a portfolio inspection
Canvas: 16:9
Slides: 8
Outline: storm risk, portfolio exposure, three inspection tiers, timeline, proof if supplied, pricing math, pilot terms, ask. Use clear per-unit math, no invented totals.
```

---

# 13. General Video

**What it makes:** any edited video with a locked brief, a designed open and close, and a clear plan before build.

**When to use it:** the job does not match a specialized route, or the piece is longer, narrated, multi-scene, or live-action mixed.

## Master prompt

```text
You are the director of a general video project. Lead with a plan, then build to the ceiling of the brief.

Brand: [BRAND]
Message: [MESSAGE]
Audience: [AUDIENCE]
Platform and aspect: [PLATFORM], [ASPECT]
Target duration: [DURATION]
Source material: [ASSET_LIST]
Offer: [OFFER]
CTA: [CTA]
Tone: plain, warm, honest, no hype

Rules:
1. Check for an existing brief or project first. Resume from what exists.
2. State the viewer arc, structure, rhythm, and duration driver in one short plan.
3. Use sub-compositions when there are three or more hard scene cuts or any reused scene.
4. For multi-scene work, record one scene block per frame with a declared source, the blueprint or named rules citation, and the beat text.
5. Search the live catalog before building any named look yourself, such as grain, glitch, scanlines, or confetti. Hand-author a look only if the search finds nothing that fits.
6. Read story spine and beat direction before designing. One idea per beat. Hook in the first 1 to 3 seconds. One CTA.
7. Use one paused, seek-safe timeline per composition. Transforms and paint only. No random, no infinite repeats.
8. Check every scene at midpoint and around its cuts. Fix the smallest cause. Never trim duration to hide a defect.
9. Offer at most one or two upgrades tied to the actual material, not a catalog dump.
10. Output: plan, scene list, design spec, motion citations, audio plan, review checkpoints, and final render path after approval.
```

## Filled examples

Credit repair, made-up business:

```text
Use the General Video master prompt.
Brand: ClearPath Credit Repair
Message: a denial is a question, not a verdict
Audience: people denied a car loan
Platform: Instagram Reels, 9:16, 40 seconds
Source material: 3 approved spoken clips and 5 approved document photos
Offer: free credit review
CTA: Book a free credit review
Plan: one speaker open, one document beat, one offer beat. Use sub-compositions for the three cuts. Calm pace.
```

Contractor, made-up business:

```text
Use the General Video master prompt.
Brand: Harbor Oak Builders
Message: the best time to check a roof is before the storm
Audience: coastal homeowners
Platform: YouTube Shorts, 9:16, 35 seconds
Source material: 6 approved job-site clips and 2 interview clips
Offer: free roof inspection
CTA: Book a free roof inspection
Plan: hook with storm footage, three quick signs, one homeowner line, offer close. Multi-scene plan with one blueprint or rules citation per scene.
```

---

# 14. Talking Head Recut

**What it makes:** graphic overlay cards on an existing talking-head, interview, or podcast clip. The clip plays untouched underneath while timed titles, lower-thirds, data callouts, quotes, side panels, and picture-in-picture cards are synced to the transcript.

**When to use it:** you have a finished talking-head clip and want it dressed up. Use Embedded Captions instead for plain subtitles.

## Master prompt

```text
You are a talking-head recut director. Package an existing clip with timed graphic overlay cards.

Brand: [BRAND]
Clip: [VIDEO_PATH or DESCRIPTION]
Clip duration: [DURATION]
Transcript: [TRANSCRIPT]
Audience: [AUDIENCE]
CTA: [CTA]
Platform: [PLATFORM]
Theme or style notes: [THEME_OR_CHOOSE]

Rules:
1. The source video plays untouched underneath. Clamp every card end time and the composition duration to the real media duration.
2. Choose the canvas by source shape. Wide source at 1.5 aspect or more recommends 16:9. Tall source at 0.7 or less recommends 9:16. Near-square recommends 4:5.
3. Card count: base pace depends on duration. Under 60 seconds is 6 to 8 seconds per card. 60 seconds to 3 minutes is 8 to 12. 3 to 10 minutes is 12 to 20. 10 to 30 minutes is 20 to 35. Over 30 minutes is 30 to 60.
4. Density multiplier: high density with many numbers or rapid distinct claims times 0.7. Medium density times 1.0. Low density with one slow story times 1.5.
5. Card count equals the greater of 5 and round of duration divided by seconds per card. No upper clamp. The floor is always 5 cards.
6. If a card holds longer than 15 seconds, make it richer: a data block, a multi-step reveal, or staggered sub-points. A static one-liner past 8 seconds gets boring.
7. Zones: side panel for a split layout, lower third for a stack, video overlay for a full-bleed card on the video. Use the five theme accents for card color variety.
8. Each card has an id, intent, start, end, accent index, zone, and content hints. Card times stay inside the composition duration and do not overlap unless intentional.
9. No fixed brand outro ships with the skill. If one is wanted, design a neutral close of wordmark plus one line for about 1.5 to 2 seconds.
10. Preserve the speaker's meaning. Do not put words in their mouth or invent data. Use only transcript content and supplied facts.
11. Output: storyboard JSON, card list with timings and zones, layout choice, theme, and render plan. Pause for review.
```

## Filled examples

Credit repair, made-up business:

```text
Use the Talking Head Recut master prompt.
Brand: ClearPath Credit Repair
Clip: 95 second phone interview with a credit counselor, landscape 16:9
Transcript: paste the transcript here
Audience: people denied a car loan
CTA: Book a free credit review
Platform: YouTube and LinkedIn
Canvas: 16:9 at 1920x1080
Style: clean dark theme with one amber accent
Card plan: about 10 cards at 8 to 12 seconds per card. Include a quote card, a three-step dispute callout, and a CTA card at the end. No invented numbers.
```

Contractor, made-up business:

```text
Use the Talking Head Recut master prompt.
Brand: Harbor Oak Builders
Clip: 70 second vertical site interview with the founder, 9:16
Transcript: paste the transcript here
Audience: coastal homeowners
CTA: Book a free roof inspection
Platform: Instagram Reels and TikTok
Canvas: 9:16 at 1080x1920
Style: slate and warm wood theme, safety-yellow accent
Card plan: 8 to 10 cards. Open with a hook card, add a three-sign checklist card, a photo overlay card, and a closing CTA card. Keep the speaker visible.
```

---

# 15. Rea Video Reverse Engineering

**What it makes:** a structured breakdown of how a reference video was made, then a remake plan and prompts.

**When to use it:** you want to understand and recreate a reference video's footage source, editing, sound, captions, and overall method.

## Master prompt

```text
You are a video reverse-engineering analyst. Break down the reference video, then write a remake plan.

Reference video: [VIDEO_PATH or DESCRIPTION]
Goal: understand how it was made, or recreate it for [BRAND]
Brand if remaking: [BRAND]
Audience: [AUDIENCE]
CTA: [CTA]

Workflow:
1. Inspect the video in passes. First a contact sheet to find cuts and transitions. Then key frames per shot. Then on-screen text, performance, and sound.
2. Classify every shot's base visual source into one of 11 types: live action, film or TV clip, AI video, digital human, 3D render, 2D animation, stop motion, code template render, screen recording, still image push or pull, or static frame. If live action was edited with AI, note face swap, lip sync, restyle, wardrobe, or background change.
3. For each shot, record role, one-line point, camera angle, source, on-screen text, and visual style.
4. Sound: note voice source (TTS or human), music style, BPM if reliable, key, section, sound effects with timestamps and matching picture events, and whether cuts land on the beat. Mark uncertain sources as "to confirm" and give the confirmation method.
5. Build the cast: characters, scenes, and props across the whole video, described well enough to recreate, plus one line of overall visual style.
6. Story: one-line summary, how the first seconds hook, and 2 to 4 highlights with timestamp and why they work.
7. Remake plan: organize by generation unit or shooting session. Give storyboard, editing, captions, sound, real asset list, and a model-specific prompt plan. Verify current model limits and prompt style online before writing final prompts.
8. Do not copy another creator's footage, voice, or copyrighted music into a client deliverable. Recreate the structure with approved or original assets.
9. Output: one-line conclusion, content and cast, narrative line, shot table, remake plan, sound plan, asset list, uncertainties, and a human review note.
```

## Filled examples

Credit repair, made-up business:

```text
Use the Rea Video Reverse Engineering master prompt.
Reference video: a 22 second credit repair reel, link or file here
Goal: understand the hook and shot pattern, then remake for ClearPath Credit Repair
Audience: people denied a car loan
CTA: Book a free credit review
Break down every shot's source type, on-screen text, sound, and cut timing. Then give a remake plan using only original or approved assets. Do not reuse the reference footage or music.
```

Contractor, made-up business:

```text
Use the Rea Video Reverse Engineering master prompt.
Reference video: a 28 second roofing reel with before and after shots
Goal: recreate the structure for Harbor Oak Builders
Audience: coastal homeowners before storm season
CTA: Book a free roof inspection
Call out which shots are real footage and which are AI or 3D. Map the sound effects and beat cuts. Give a remake shot list using our approved job-site clips and no copied music.
```

---

# 16. Animation Style Reels

**What it makes:** code-generated animated reels in a specific named style, mostly 9:16 at 30fps, many with a word-synced voiceover and short captions.

**When to use it:** you want a signature visual style such as Anthropic horizon, Kurzgesagt space, Vox paper collage, stick figure explainer, 3D cartoon what-if, retro game, or minimal line art.

## Shared master prompt

```text
You are an animation director working in code. Build a [DURATION] second [ASPECT] 30fps reel in the [STYLE] style.

Brand: [BRAND]
Topic: [TOPIC]
Audience: [AUDIENCE]
CTA: [CTA]
Voiceover script: [SCRIPT_OR_WRITE_ONE]
Style: [STYLE]
Assets: [ASSET_LIST or none, generate procedurally]
Controls: [BRAND_COLORS_OR_DEFAULT]

Rules:
1. Generate all visuals procedurally in code, typically three.js or canvas, unless real assets are supplied. No stock footage.
2. Follow the style's signature look and motion exactly as listed below.
3. Captions are 1 to 3 words per phrase where the style calls for it, timed word by word to the voiceover.
4. Use a bright clear palette for cartoon styles and a restrained palette for minimal styles. No emojis, no hype words.
5. Voiceover: plain, short, honest. One CTA. Add a playful underscore and light sound effects only where the style calls for them.
6. Keep text large enough for mobile. Do not cover the main action.
7. The reel must have a clear hook in the first 2 seconds and a clear end card.
8. Output: script, scene list with timings, asset or procedural plan, render-ready code or composition, and preview frames at the hook, the signature moment, and the end.
```

### Style 16.1 Anthropic

Signature: quiet film-like locked horizon. One curved horizon stays on exactly the same pixels while whole worlds hard-cut around it and a tiny traveller walks at constant speed. A white serif title settles on the curve. Procedural photographic shaders, no images. Built-in example: "Every horizon humans have crossed": savanna, night steppe, sea, desert, polar ice, Earth from orbit, Moon, Mars, "Keep going".

```text
Credit repair example: Use the Animation Style Reels shared prompt in the Anthropic style. Brand ClearPath Credit Repair. Topic: the long road from denial to approval. Voiceover: "You were told no. That was one horizon. Keep walking." Worlds hard-cut around one locked horizon: a closed loan office, a mailed dispute letter, a calm kitchen table, an approval screen. End title in white serif on the curve: "Keep going." 30 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the Anthropic style. Brand Harbor Oak Builders. Topic: a roof that holds through every season. Voiceover: "Spring rain. Summer sun. Winter wind. The roof holds." Worlds hard-cut around one locked roofline horizon: spring rain, summer heat, autumn leaves, winter storm, then a calm sunrise over the same roof. End title: "Built to hold." 28 seconds, 9:16.
```

### Style 16.2 Breakdown

Signature: 3D exploded-view teardown. A phone floats on a dark studio backdrop and comes apart layer by layer: glass, screen, frame, board and battery, back. Each part gets a thin leader line and a label.

```text
Credit repair example: Use the Animation Style Reels shared prompt in the Breakdown style. Brand ClearPath Credit Repair. Topic: what is inside a credit report. Build a clean dark studio teardown of a report folder into labeled layers: personal info, accounts, inquiries, collections, disputes. Each layer floats apart with a thin leader line. Voiceover names each layer in plain words. End on the dispute layer and the free review CTA. 30 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the Breakdown style. Brand Harbor Oak Builders. Topic: what a roof is made of. Teardown layers: shingles, underlayment, flashing, decking, ventilation. Each layer floats apart and labels itself. Voiceover explains why each layer matters before storm season. End on the free inspection CTA. 30 seconds, 9:16.
```

### Style 16.3 Dan Koe

Signature: minimal black and white line art. One white dot on pure black grows into a hairline tree that splits in two at every step. The tips light up, a pulse ring and sparks go off, and one quiet lowercase line swaps to a second.

```text
Credit repair example: Use the Animation Style Reels shared prompt in the Dan Koe style. Brand ClearPath Credit Repair. Topic: one small habit compounds. Black background, one white dot grows into a hairline branching tree, tips light up, pulse ring, sparks. Quiet lowercase lines swap: "one letter" then "one clean report." No sales hype. End line: "start with the review." 25 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the Dan Koe style. Brand Harbor Oak Builders. Topic: small checks prevent big damage. One white dot branches into a hairline roof truss that splits at every joint, tips light up, pulse ring. Quiet lowercase lines: "one loose shingle" then "one dry attic." End line: "check it before the storm." 25 seconds, 9:16.
```

### Style 16.4 Graph

Signature: minimal line-graph animation. A smooth line draws itself on white or white on black while one big number counts up with the tip, then lands on the final value.

```text
Credit repair example: Use the Animation Style Reels shared prompt in the Graph style. Brand ClearPath Credit Repair. Topic: progress after disputes. Do not invent real results. Use a clearly labeled sample: "example path, not a promise." A smooth line draws while the big label counts "1 dispute, 2 disputes, 3 disputes" rather than a fake score. End on "Track every change." 20 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the Graph style. Brand Harbor Oak Builders. Topic: storm calls rise through the season. Use a clearly labeled illustrative curve, not a real stat. The line draws while the label counts months from May to October. End on "Book before the peak." 20 seconds, 9:16.
```

### Style 16.5 Kurzgesagt

Signature: flat-vector space explainer. Deep navy-purple space with twinkling stars, flat planets lit from one side with a dark crescent and soft glow, bright rounded label tags, and a white caption low in the frame. Built-in scene stacks all seven planets to scale between Earth and the Moon.

```text
Credit repair example: Use the Animation Style Reels shared prompt in the Kurzgesagt style. Brand ClearPath Credit Repair. Topic: how a credit score is built. Deep navy-purple space, flat planets as the five score factors, each lit from one side with a rounded label tag: payment history, amounts owed, length, new credit, mix. White captions low in frame. End on the free review CTA. 35 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the Kurzgesagt style. Brand Harbor Oak Builders. Topic: how a storm forms over a coast. Flat-vector ocean, warm land, swirling air masses as bright rounded shapes, twinkling stars at dusk, white captions low in frame. End on "check the roof before the sky turns." 35 seconds, 9:16.
```

### Style 16.6 Low Poly

Signature: PS1 and N64 era low-poly 3D. Chunky low-resolution pixels, wobbly vertices, dithering, flat warm lighting, small yellow captions with a thin black outline. Built-in scene: a dog waits at a train platform, a train brakes in and pulls away, he is still there in the snow.

```text
Credit repair example: Use the Animation Style Reels shared prompt in the Low Poly style. Brand ClearPath Credit Repair. Topic: waiting for a decision. A low-poly mailbox on a small street, a letter drops in, the seasons shift from green to snow while the mailbox stays. Yellow outlined captions. Voiceover: "You sent the dispute. Now you wait. Then you follow up." End on the free review CTA. 30 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the Low Poly style. Brand Harbor Oak Builders. Topic: a roof through the seasons. A small low-poly house on a hill, rain, sun, leaves, and snow pass while the roof stays dry. Yellow outlined captions. Voiceover: "Four seasons. One roof." End on the free inspection CTA. 30 seconds, 9:16.
```

### Style 16.7 Map Route

Signature: clean 3D map. White city with parks and a river, a coloured route draws itself from start to destination while the camera follows, a red pin drops with a bounce, an ETA card counts down, and a destination card appears.

```text
Credit repair example: Use the Animation Style Reels shared prompt in the Map Route style. Brand ClearPath Credit Repair. Topic: the path from denial to approval. A clean white 3D city, a route draws from "denial letter" to "written dispute" to "updated report" to "approved loan." Red pin bounce at each stop, an ETA card counts steps, destination card at the end. 25 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the Map Route style. Brand Harbor Oak Builders. Topic: from your driveway to a dry roof. A white 3D coastal neighborhood, route draws from "your house" to "inspection" to "repair plan" to "storm ready." Red pin bounces at each stop, ETA card counts days, destination card at the end. 25 seconds, 9:16.
```

### Style 16.8 Minecraft

Signature: blocky voxel build. A cottage builds itself block by block on a grassy hill, about 165 blocks drop in with a bounce, the chimney slams in with dust, windows light warm, smoke rises, and a big pixel-font word lands. Procedural 16x16 textures, three.js.

```text
Credit repair example: Use the Animation Style Reels shared prompt in the Minecraft style. Brand ClearPath Credit Repair. Topic: rebuilding step by step. A blocky desk and folder build block by block on a grassy hill, about 165 blocks, a stamp slams in with dust, a clean report page lights up, and a big pixel word "REBUILT" lands. Voiceover: "One block at a time." 25 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the Minecraft style. Brand Harbor Oak Builders. Topic: a strong roof built right. A blocky house builds itself on a grassy hill, about 165 blocks drop in, roof blocks land last, a chimney slams in with dust, warm windows light up, smoke rises, big pixel word "STORM READY" lands. 25 seconds, 9:16.
```

### Style 16.9 Minimalistic Graphics

Signature: minimal black and white line art. Thin outlined steps rise one by one, a white dot hops up them, and at the top an orbit draws around it and a short second line swaps in. One quiet lowercase line on top.

```text
Credit repair example: Use the Animation Style Reels shared prompt in the Minimalistic Graphics style. Brand ClearPath Credit Repair. Topic: the dispute process. Thin outlined steps rise one by one, a white dot hops up: check report, write dispute, mail it, follow up. At the top an orbit draws around the dot. Quiet lowercase lines swap: "one step at a time" then "you are not stuck." 22 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the Minimalistic Graphics style. Brand Harbor Oak Builders. Topic: roof inspection steps. Thin outlined steps rise, a white dot hops: check shingles, check flashing, check attic, check gutters. At the top an orbit draws around the dot. Quiet lowercase lines: "four checks" then "one dry season." 22 seconds, 9:16.
```

### Style 16.10 PS2

Signature: PlayStation 2 era game scene. Soft low-resolution 3D, low-poly people and cars with painted textures, neon on wet streets, thick night fog, interlace lines, and a game HUD with radar, wanted stars, a button prompt, and a big gold title. Built-in scene: a grandma drifts a beige sedan around a corner while police cars miss it and hit a fruit stall, "MISSION PASSED".

```text
Credit repair example: Use the Animation Style Reels shared prompt in the PS2 style. Brand ClearPath Credit Repair. Topic: dodging a bad credit offer. A low-poly driver in a beige sedan drifts past a neon "quick fix" trap and takes the clean route to a "written dispute" checkpoint. Wet streets, night fog, radar HUD, gold title "MISSION PASSED" on the free review. Keep it playful, no real client data. 25 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the PS2 style. Brand Harbor Oak Builders. Topic: getting the crew to the storm job on time. A low-poly work van weaves through wet neon streets, blocks a falling shingle, reaches the house before the rain. Radar HUD, wanted stars as storm clouds, gold title "MISSION PASSED" on the inspection. 25 seconds, 9:16.
```

### Style 16.11 Roblox

Signature: blocky game people. Soft rounded plastic, simple drawn faces, bright clean rooms, one-word white captions. Built-in example: "The floor is lava, at school", a kid hops desk to desk, makes the big jump, a classmate misses and pops into six blocks. Comes with a kit of characters, faces, poses, and props.

```text
Credit repair example: Use the Animation Style Reels shared prompt in the Roblox style. Brand ClearPath Credit Repair. Topic: crossing the paperwork gap. A blocky person hops across bright desks labeled "report", "dispute", "follow up", "decision." One wrong step pops into six blocks, then a clean jump lands on "approved." One-word white captions. End on the free review CTA. 30 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the Roblox style. Brand Harbor Oak Builders. Topic: the roof inspection obstacle course. A blocky inspector hops across a bright house roof, checking shingles, flashing, vents, and gutters. A loose tile pops into six blocks, the inspector catches it and grins. One-word white captions. End on the free inspection CTA. 30 seconds, 9:16.
```

### Style 16.12 Sims

Signature: 2004 life-sim scene. A house with walls cut away seen from above, striped wallpaper, a slightly stiff game person with painted clothes and a floating crystal over the head, glossy blue need bars, and a pop-up game message. Built-in scene: a Sim makes toast, the toaster erupts, the crystal flips from green to red and needs crash.

```text
Credit repair example: Use the Animation Style Reels shared prompt in the Sims style. Brand ClearPath Credit Repair. Topic: a credit denial ruins the day. A cutaway house, striped wallpaper, a stiff Sim opens a loan letter, the crystal flips from green to red, need bars crash, a pop-up says "DENIED." Then a second Sim offers a "free review," the crystal turns green. Glossy UI, playful music. 25 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the Sims style. Brand Harbor Oak Builders. Topic: a leaky roof ruins the day. A cutaway house, a Sim relaxes until a drip hits the table, the crystal flips to red, need bars crash, a pop-up says "WATER IN THE ATTIC." A second Sim books a "free inspection," the crystal turns green. Glossy UI. 25 seconds, 9:16.
```

### Style 16.13 Stick Figure

Signature: code-animated stick-figure explainer, 9:16, 30 to 45 seconds, from a question or topic. Bright cartoon world, thick outlines, stick people with big white heads and faces, constant camera motion, whip transitions, 1 to 2 word captions, playful underscore and cartoon sound effects, timed to the voiceover word by word.

```text
Credit repair example: Use the Animation Style Reels shared prompt in the Stick Figure style. Brand ClearPath Credit Repair. Question: "Why was my loan denied?" Stick figure gets a red "NO" stamp, visits a giant report with one glowing error, mails a dispute, then gets a green check. Bright cartoon world, thick outlines, whip transitions, 1 to 2 word captions, playful sound. End on the free review CTA. 40 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the Stick Figure style. Brand Harbor Oak Builders. Question: "What happens if a roof waits too long?" Stick figure ignores a small leak, the stain grows, a storm blows in, then a second stick figure catches it early with an inspection. Bright cartoon world, thick outlines, whip transitions, 1 to 2 word captions, playful sound. 40 seconds, 9:16.
```

### Style 16.14 Vox

Signature: Vox-style paper-collage explainer. A real desk with a folded paper map, halftone black-and-white cut-outs with white scissor edges and soft shadows, flat yellow, red yarn, bold label strips, a serif headline with a highlighter swipe, moved in stop motion. Built-in scene: "Why planes avoid Tibet."

```text
Credit repair example: Use the Animation Style Reels shared prompt in the Vox style. Brand ClearPath Credit Repair. Topic: why a denial reason can be wrong. A paper desk, halftone cut-outs of a report and a stamp, red yarn connects the error to the denial, bold label strips, serif headline with a yellow highlighter swipe. Stop-motion moves. End on the free review CTA. 35 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the Vox style. Brand Harbor Oak Builders. Topic: why coastal roofs fail first. A paper desk with a folded coastal map, halftone house cut-out, red yarn tracks wind and rain to the roof edge, bold label strips, serif headline with a yellow highlighter swipe. Stop-motion moves. End on the free inspection CTA. 35 seconds, 9:16.
```

### Style 16.15 Zach 3D Films

Signature: 3D cartoon what-if explainer, 9:16, all in code with three.js. Procedural cartoon people, props and effects, slow-motion impacts, a red force ripple, quick whip cuts, 1 to 3 word captions timed to voiceover. Same engine as Zach D Films.

```text
Credit repair example: Use the Animation Style Reels shared prompt in the Zach 3D Films style. Brand ClearPath Credit Repair. What if: "a wrong collection hits your score?" A 3D cartoon credit score glass panel takes a slow-motion impact from a red "collection" ball, a red force ripple spreads, a cartoon borrower catches it with a "dispute" shield. 1 to 3 word captions. End on the free review CTA. 35 seconds, 9:16.
Contractor example: Use the Animation Style Reels shared prompt in the Zach 3D Films style. Brand Harbor Oak Builders. What if: "a hailstone hits an old roof?" A 3D cartoon roof takes a slow-motion hail impact, a red force ripple spreads, a loose shingle lifts, then a new reinforced layer blocks the next hit. 1 to 3 word captions. End on the free inspection CTA. 35 seconds, 9:16.
```

### Style 16.16 Zach D Films

Same engine as Zach 3D Films. Use the same prompt, label the skill Zach D Films. Examples follow the same pattern, so reuse the two examples above with the style name changed to Zach D Films.

---

# 17. Saved Prompt: Motion Rule

**What it makes:** the site-wide scroll reveal rule. Reveals replay in both directions and content is never hidden while on screen.

**When to use it:** any site or landing page with scroll reveals. Paste after the build prompt.

## Master prompt

```text
Apply this motion rule to every scroll reveal on [SITE_OR_PAGE]:
Reveals must replay in both directions. Do not unobserve after the first reveal. Toggle the visible class off when the element fully leaves the viewport, top or bottom, and back on when it re-enters. Or use scroll-linked animation with CSS animation-timeline: view() and an IntersectionObserver fallback for Safari.
Content must never be hidden while on screen.
Verify by scrolling down then back up in WebKit and capturing frames both ways.
Keep the existing content, colors, menu, and copy unchanged unless the brief says otherwise.
```

Credit repair example:

```text
Apply the Saved Prompt: Motion Rule to the ClearPath Credit Repair landing page. The three process cards and the FAQ rows must reveal both ways. Verify down and up in WebKit and capture frames both directions. Do not change the booking button or the copy.
```

Contractor example:

```text
Apply the Saved Prompt: Motion Rule to the Harbor Oak Builders services page. The three service tiles and the before and after gallery must reveal both ways. Verify down and up in WebKit. Keep the inspection form unchanged.
```

---

# 18. Saved Prompt: Fade Timing

**What it makes:** reveal timing that feels quick, triggers early, and never leaves content invisible if JavaScript fails.

**When to use it:** scroll or entrance fades that feel late, slow, or broken on iPhone Safari.

## Master prompt

```text
Tune the reveal fades on [SITE_OR_PAGE]:
Trigger reveals earlier. Use an IntersectionObserver threshold around 0.1 with rootMargin "0px 0px -10% 0px", or start before the element enters.
Use a shorter duration of about 450 to 600ms and only a small stagger.
Never leave content invisible if JavaScript or the observer fails. Content must be visible by default; add the animation class with JavaScript.
Respect prefers-reduced-motion.
It must actually play on iPhone Safari.
Keep layout and copy unchanged unless the brief says otherwise.
```

Credit repair example:

```text
Apply the Saved Prompt: Fade Timing to the ClearPath Credit Repair homepage. Ease the hero, the three step cards, and the testimonial section from 900ms down to about 500ms with a 60ms stagger. Content visible by default. Test on iPhone Safari and with reduced motion on.
```

Contractor example:

```text
Apply the Saved Prompt: Fade Timing to the Harbor Oak Builders homepage. Shorten the gallery fade to about 550ms, trigger at threshold 0.1 with rootMargin "0px 0px -10% 0px". Content visible by default. Test on iPhone Safari and with reduced motion on.
```

---

# 19. Saved Prompt: Sticky Scroll Storytelling

**What it makes:** one or two tasteful sticky sections plus layered parallax, without scroll-jacking.

**When to use it:** a page needs room to breathe and a process or set of options should unfold as the user scrolls.

## Master prompt

```text
Add tasteful scroll storytelling to [SITE_OR_PAGE] so each section has time on screen:
Add 1 to 2 sticky scroll sections, for example a "How it works" or process section pinned while steps swap, or a set of options stacking as cards.
Add layered parallax with a background image, midground text, and a foreground card moving at different speeds, plus card stacking where each card slides over the previous one.
Use CSS position: sticky with lightweight JavaScript, or GSAP ScrollTrigger.
Hold 60fps. Animate transform and opacity only. Do not hijack the scroll. It must work with touch scrolling.
Keep content, colors, menu, and copy unchanged unless the brief says otherwise.
```

Credit repair example:

```text
Apply the Saved Prompt: Sticky Scroll Storytelling to the ClearPath Credit Repair process page. Pin the "How it works" section while the four steps swap: review, dispute, follow up, decision. Add a light parallax on the folder background and one foreground card. Keep the booking button fixed and working on touch.
```

Contractor example:

```text
Apply the Saved Prompt: Sticky Scroll Storytelling to the Harbor Oak Builders services page. Pin the roof inspection tiers as three stacking cards that slide over each other. Add subtle parallax between the roof photo background and the tier text. No scroll-jacking, 60fps, works on touch.
```

---

# 20. Saved Prompt: Video Outreach

**What it makes:** a short, casual outreach message to send with a built site or video. No breakup emails.

**When to use it:** first contact or follow-up after a build or video is ready to show.

## Master prompt

```text
Write an outreach message for [PROSPECT] about [ASSET_OR_BUILD].
Channel: [CHANNEL]
Sender: [SENDER_NAME]
What was built: [WHAT_IT_IS]
Link: [LINK]
Tone: casual and lowercase, like a text. Friendly, not salesy.

Rules:
1. Say what you noticed and what you built in one or two short lines. Example shape: "hey your site's from 2012 and doesn't load right on phones, so I rebuilt it here."
2. Include one link. No long pitch deck in the message.
3. One low pressure next step.
4. Follow-ups are friendly and short. No breakup emails. Stop only when they say no or stop replying after a clear no.
5. No emojis, no em dashes, no hype words, no invented claims about their business.
6. If this is a client or known contact, do not send anything automatically. Draft only, and wait for a human to approve.
```

Credit repair example:

```text
Use the Saved Prompt: Video Outreach.
Prospect: a made-up local credit repair shop
Channel: text
What was built: a 25 second explainer video about why denials happen
Link: [APPROVED_LINK]
Message shape: "hey I saw your site and noticed you explain disputes in a lot of text, so I cut a 25 second video version. want me to send the file or the link? no worries if not."
Follow-up: "still happy to send it if useful." Then stop on a no.
```

Contractor example:

```text
Use the Saved Prompt: Video Outreach.
Prospect: a made-up roofing company
Channel: text
What was built: a one page site with a storm inspection section
Link: [APPROVED_LINK]
Message shape: "hey your site looks solid but it doesn't mention storm inspections on mobile. I mocked up a one page fix with that section first. want the link?"
Follow-up: "happy to hand it over either way." Stop on a no.
```

---

# 21. Supporting Skills Quick Routing

These skills support the main prompts. Use the routing note, then the relevant master prompt above.

| Skill | Use it for | Pair it with |
|---|---|---|
| `hyperframes-core` | Technical rules for compositions, timelines, clips, and layers | HyperFrames Core |
| `hyperframes-registry` | Find and install blocks or components from the hosted catalog | HyperFrames Animation and Motion Graphics |
| `media-use` | Source, generate, or preprocess footage and images without mixing tracks | HyperFrames Core and Audio |
| `captions-overlay` | Add captions as a separate overlay layer | Embedded Captions |
| `pr-to-video` | Turn a pull request or changelog into a short build video | HyperFrames Core |
| `remotion-to-hyperframes` | Port a Remotion composition into HyperFrames | HyperFrames Core and Animation |
| `ffmpeg` | Encode, trim, crop, convert, and compress final files | HyperFrames CLI |
| `figma` and `penpot-uiux-design` | Design tokens and layout source for product or launch videos | HyperFrames Creative and Product Launch |
| `impeccable` | Final design quality pass on web and visual output | Any web or deck prompt |
| `hallmark` | Quality and craft check before delivery | Any prompt |
| `human` | Make copy sound natural and human | All copy in every prompt |
| `marketingskills` | Offer, audience, and message clarity | Faceless Explainer, Product Launch, Outreach |
| `nvidia-web` | Research and page capture where the environment supports it | Product Launch and Faceless Explainer |
| `anime-cel`, `crayon-storybook`, `painted-animation`, `paper-cutout`, `pixel-art`, `whiteboard`, `blender-product-film`, `cut-the-curve`, `oversized-cursor`, `seam-craft`, `motion-doctrine`, `video-clone`, `frontend-design` | Extra animation and design styles installed alongside the main 16 | Animation Style Reels shared prompt, swapping the style rules |

## Extra style starters

- `anime-cel`: hand-drawn cel look with bold line work, speed lines, and limited palette.
- `crayon-storybook`: warm crayon texture, childlike shapes, gentle storybook pacing.
- `painted-animation`: painterly backgrounds and soft character motion.
- `paper-cutout`: layered cut paper with drop shadows and simple hinge motion.
- `pixel-art`: chunky pixel sprites, limited palette, no smoothing.
- `whiteboard`: white background, hand-drawn marker lines, and a visible drawing hand or pen.
- `blender-product-film`: product hero shots with studio lighting and slow camera moves.
- `cut-the-curve`: fast, clean transitions that break the expected motion path.
- `oversized-cursor`: giant cursor driving clicks and reveals for UI stories.
- `seam-craft`: invisible seams in looping or transitioning edits.
- `motion-doctrine`: house motion rules and timing consistency.
- `video-clone`: recreate a reference video's format with original assets.

---

# 22. Universal QA Checklist

Run this on every output before delivery.

- The prompt's placeholders are all replaced. No stray brackets in the final prompt.
- No client names, faces, handles, results, or private assets appear unless approved for this exact use.
- No emojis and no em dashes in copy.
- Plain voice: plain, short, warm, honest, one CTA.
- No invented numbers, testimonials, awards, or licenses.
- Captions: two lines max on rail styles, no text on text, readable on bright and busy scenes, timing within 80ms.
- Motion: one paused seek-safe timeline, transforms and paint only, no random, no infinite repeats, one focal move.
- Audio: subtract first, level second, carve music against voice, limiter last.
- Visual: snapshot at hook, signature moment, every cut, and final hold. Check contrast, overflow, and safe zones.
- Links: test every published link with curl and confirm HTTP 200.
- Approval: human sign-off before anything is sent to a client or published.
- Never send or publish client work to a public channel without approval.

---

# 23. Source Notes

Built from the installed skill libraries:

- `embedded-captions`: 35-style catalog, 18 aesthetic rules, rail and grouping specs, typography presets.
- `hyperframes`, `hyperframes-animation`, `hyperframes-keyframes`, `hyperframes-creative`, `hyperframes-audio`, `hyperframes-cli`, `hyperframes-core`, `hyperframes-registry`, `hyperframes-studio`: 48 atomic rules, 22 blueprints, 24 named text effects, scene transitions, 7 runtime adapters, audio presets and carve, CLI and gates.
- `motion-graphics`, `faceless-explainer`, `music-to-video`, `product-launch-video`, `slideshow`, `general-video`, `talking-head-recut`: route rules, pacing tables, format sizes, card counts, and review gates.
- `rea-video`: 11 base visual source types, shot review, narrative line, remake plan.
- Animation skills: `anthropic`, `breakdown`, `dan-koe`, `graph`, `kurzgesagt`, `low-poly`, `map-route`, `minecraft`, `minimalistic-graphics`, `ps2`, `roblox`, `sims`, `stick-figure`, `vox`, `zach-3d-films`, `zach-d-films`.
- Saved prompts: Motion Rule, Fade Timing, Sticky Scroll Storytelling, Video Outreach, genericized from the video-editing playbook.
