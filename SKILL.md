---
name: boring-slide-skill
description: Guides the user end to end through building a concept-driven presentation that lives on one infinite spatial canvas, inspired by "The Last Boring Slide". There are no page-flip slides: every scene is a region of a single world, a cinematic camera travels between regions along one continuous timeline that autoplays, and viewers can pause, scrub the progress bar, and jump to chapters. It opens with a deliberately dull template, breaks it, then proves one idea per scene with one physical metaphor, writes beat-by-beat speaker notes with stage directions, and publishes a single-file HTML talk site. Use this skill whenever the user wants a product, company, or idea introduction that is unconventional, cinematic, canvas-based, an "infinite canvas", "camera movement instead of slides", "one metaphor per scene", "not like PowerPoint", a timeline/autoplay talk site, or a 3D/scene-style presentation, or mentions "boring slide", or asks to imitate a viral artifact-style presentation, even if they never say "skill" or "3D". Do NOT use for ordinary bullet-point decks (use the pptx/slides tooling) or plain documents.
---

# Boring Slide Skill

Turn a product, company, or idea into a talk that plays on **one infinite canvas**, where each scene makes one abstract claim physically felt. There are no slides to flip. All content is laid out in a single spatial world; a camera moves through it along **one continuous timeline** — panning, zooming, and settling into each region — and the talk **autoplays** like a film that the viewer can pause, scrub, and chapter-jump.

## The model: World, Camera, Timeline

Everything in this skill follows from three objects. If a design decision conflicts with this model, the model wins.

1. **World — one spatial canvas, no pages.** Every scene occupies a region of a single world coordinate space (design unit: one scene frame = 1920×1080 world units). Scenes are placed deliberately — along a journey path, a spiral, a grid of districts — with negative space between them. Layout is meaning: things that belong together sit near each other; the ending sits near the beginning so the camera can come home. Nothing is ever "the next slide"; it is "the next place".

2. **Camera — the narrator.** The camera has a position (x, y), a zoom, and optionally a slight rotation. It never cuts if a move can do the job. Two kinds of moves:
   - **Travel moves** carry the camera between regions. Distance implies time: a short hop is a quick pan; a big conceptual leap earns a pull-back (zoom out toward the map, travel, dive in). Travel time is part of the talk's rhythm, typically 1.2–3.5 s.
   - **Dwell moves** happen inside a region while its beats play: a slow push-in, a pan across a wide tableau, a settle onto a detail. Each beat may carry its own camera offset, so the framing tightens as the argument lands.
   Comfort rules: zoom ratio per move ≤ 4×, rotation ≤ 8° and never a full spin, ease in and out (no linear, no sudden stops). Respect `prefers-reduced-motion` by shortening travels and replacing long flights with quick fades.

3. **Timeline — one clock, autoplay, full viewer control.** All scenes and travels are segments of a single timeline with a total runtime. Playback starts automatically. The viewer can **pause/play** (Space or the on-screen button), **scrub** by dragging the progress bar, and **jump to any chapter** (chapter ticks and titles on the bar, a chapter menu, ←/→ keys, or a `#scene-id` deep link). Speaker notes are keyed to timeline segments and advance on their own during playback. Because playback is time-driven, every `draw` must be a **pure function of global time** — scrubbing backwards must render exactly the frame that was there before.

What to borrow from the original (the method, not its content):

1. **Open with the dullest possible slide** (title plus agenda bullets), then break it. The dull template is simply the first region of the world, drawn small and flat. Close by flying the camera home to the same region, with one small change.
2. **One full-window canvas, no visible interface** except a minimal player bar that hides itself.
3. **One claim per scene**, shown as a metaphor the audience can see or touch (scale, motion, contrast).
4. **Scenes are made of beats.** Each beat is a segment of the scene's dwell time, has its own camera framing, and its own line of script.
5. **Speaker notes carry stage directions**: when to pause, when to say nothing.
6. **Every number is labeled honestly**: measured, estimated, illustration, or speculation.
7. **A complete arc**: contrast opener, old intuition, evidence, mechanism, scale, cost, choice, return to reality — now also a literal camera journey that returns home.

---

## How to run this skill

Six phases. **Stop and wait for the user's approval at the end of Phase 1 and Phase 3**, because those are the most expensive places to be wrong.

| Phase | Output | User gate |
|---|---|---|
| 0 Brief | Product brief | Ask only if information is missing |
| 1 Narrative + canvas plan | Scene table + canvas map | **Required** |
| 2 Script | Beat-by-beat notes with stage directions and timings | Review together with Phase 1 or skim quickly |
| 3 Engine and first scenes | Playable talk: opener, break, one metaphor, callback | **Required** (feel, pacing, camera comfort) |
| 4 Remaining scenes | Full talk, delivered in batches | Light check per batch |
| 5 Audit and handoff | Honesty table, link, operating notes | None |

Ground rules:

- Ask at most 3 questions at a time. If a tappable-choice tool is available, offer 2 to 4 options. Infer from the conversation and any materials first; never ask for what you can already read.
- **Never invent numbers, customers, quotes, or case studies.** If evidence is missing, mark it "TBD" in the plan or convert that scene into a clearly labeled illustration.
- Write in the user's language. On-screen text stays minimal. Use typographic apostrophes and quotation marks in on-screen English text.
- If the user supplies a link or file (a reference artifact, a product page, a pitch doc), read it before planning.
- Pick a depth with the user, or default to Standard:

| Mode | Scenes | Talk length | When |
|---|---|---|---|
| Quick | 5 to 6 | 3 to 5 min | Demo day, lightning talk, first prototype |
| Standard | 8 to 10 | 8 to 12 min | Product launch, investor talk |
| Deep | 11 to 13 | 15 to 20 min | Keynote, long-form explainer |

Rule of thumb: one scene per 60 to 90 seconds of speaking (its dwell time), plus travel time between scenes. The dull opener should take under 20 seconds including the break.

---

## Phase 0: Brief

Collect these 7 items. Fill in what you can from context, then restate them in 5 lines or fewer for the user to confirm. If the user only gives a product name and a one-liner, propose a draft brief and let them edit it rather than interrogating them.

1. **One-line definition**: what it is, for whom, what problem it solves.
2. **Audience and setting**: investors, customers, internal, public stage? How long? Presented live, or shared as a link that must autoplay and make sense untouched? (Default assumption: it must work both ways — autoplay for the link, chapter keys for the stage.)
3. **The old intuition**: what does the audience currently believe or do? Which belief must the product overturn?
4. **Three core claims**: each must be provable, not an adjective. "Fast" is not a claim; "from 3 days to 10 minutes" is.
5. **Evidence**: for each claim, what real data, case, or demo exists? Tag each as measured, estimated, or illustration.
6. **The one action** the audience should take afterward.
7. **Tone**: three keywords, and one style to avoid (for example "no blue-gradient tech look").

---

## Phase 1: Narrative, metaphor, and canvas plan (no code yet)

### 1.1 Design rules

- Total scenes per the chosen mode, including opener and ending.
- Always start with **two dull regions** (title, agenda) placed side by side at the world's origin, then the **break** — after which the camera leaves the dull district and never returns until the callback.
- One scene proves **one** claim. Scene titles are **1 to 3 words**.
- Every claim gets a physical metaphor that can be seen (scale, stacking, growth, motion) or operated (drag, click, select). **Never** "icon plus three bullets".
- Arc: contrast opener, the audience's old intuition, evidence, mechanism, scale or consequence, risk or cost, choice, return to reality plus callback.
- Each scene has 2 to 4 beats. Put the strongest change in the last beat — and give the last beat the tightest camera framing.
- Every metaphor must pass the **10-second test**: someone who has not heard the script should understand what it is about within 10 seconds of the final beat. If it needs a paragraph to explain, discard it.

Canvas layout rules:

- **Draw the map before the scenes.** Sketch where every region sits (a simple ASCII map or coordinate list is fine). The camera path through the map is the talk's outline; if the path zigzags without reason, re-layout, don't re-script.
- **Group by meaning.** Related scenes form a district (cluster); a new chapter of the argument starts in a new district, and the camera marks it with a pull-back travel move.
- **Distance is time.** Adjacent-in-argument scenes sit one hop apart (about 1–1.5 frame widths). Save long flights for real conceptual leaps, and never fly *over* an unrelated region at a zoom where its content is readable — either route around it, fly high (zoom out until regions are shapes, not text), or embrace it as a deliberate callback.
- **Home is a place.** The callback region is the opener's own coordinates (or immediately beside them), so the ending is a literal return. Plan the world's bounding box so the map view can fit it on one screen.
- Keep the whole world within roughly 12,000 × 8,000 world units; bigger worlds make map view useless and travel times balloon.

### 1.2 Output format

Present a table:

| # | Scene title | The one claim | Visual metaphor | Beats: what the audience sees | Canvas position (x, y) + district | Camera move in | Dwell (s) | Interactive? | Data used (type) |
|---|---|---|---|---|---|---|---|---|---|

Then add three short sections:

- **Canvas map**: an ASCII sketch or coordinate diagram of all regions, the camera path in order, and where "home" is.
- **Rejected metaphors (3)**: why each lost (too abstract, too decorative, does not match the claim).
- **Riskiest scene**: and the fallback if it fails (for example, a static before/after). Also name the riskiest camera move (longest flight, biggest zoom) and its fallback (a fade).

### 1.3 Metaphor library

Match by the type of claim, then rewrite for the specific product. Do not copy verbatim. Several of these are now camera moves as much as drawings — the zoom *is* the argument.

| Make the audience feel | Metaphor directions |
|---|---|
| Compounding or exponential growth | Dominoes where each is N times the last; camera keeps pulling back to follow the biggest one |
| The old way left behind | A linear-scale chart where all old data is flattened on the floor; camera leaves it behind and it shrinks to a lint strip at the edge of the world |
| A small edge amplified by scale | "One degree off": centimeters up close, whole moons far away — one continuous zoom-out |
| How time feels when things accelerate | A year of 365 days, each day sized by how much happens in it; dull months shrink to lint as the camera pans across |
| Capability or reach | One lantern in the dark, then a brighter lantern, then everyone's lanterns, and it is still night |
| Automation | One person turning one screw, then thirty thousand at once on the same screen |
| Complexity collapsing | A tangle of wires that a "select all" snaps into alignment (reuse the selection-box animation) |
| A flywheel or loop | A big gear drives a small one that spins faster and pushes back on the big one |
| Two possible worlds | A draggable divider; the same scene on both sides with two different outcomes |
| Where we are now | The camera descends from map height to the ground and drops a "you are here" marker |
| Cost or burden | The same object at two scales, compared by weight or volume |

### 1.4 Sample plan (fictional product, for calibration)

A fictional invoicing tool, "LedgerLeaf", Standard mode. World layout: the dull district at the origin; the argument travels east through the "evidence" district, south into "mechanism", and the callback flies home.

| # | Title | Claim | Metaphor | Position | Camera move in |
|---|---|---|---|---|---|
| 1 | Opener | (setup) | Dull title slide | (0, 0) home | — (start here) |
| 2 | Agenda | (setup) | Dull agenda bullets | (2100, 0) home | Short pan right |
| 3 | Break | The deck is not what it seems | Selection box grabs the bullets, they fall away | (2100, 0) | Push-in, then pull back to reveal the world |
| 4 | Thirty days | Invoices sit unpaid far longer than anyone feels | A calendar where each day is sized by cash waiting | (4600, 0) evidence | Pan east |
| 5 | The pile | Manual follow-up does not scale | One person chasing one invoice, then 3,000 simultaneously | (7100, 0) evidence | Pan east |
| 6 | Ten minutes | Setup takes minutes | A progress bar that finishes before the sentence does | (7100, 2400) mechanism | Pan south |
| 7 | One degree | Small reconciliation errors compound | A ruler that is off by one degree, extended across a year of books | (4600, 2400) mechanism | Pan west, slow zoom-out |
| 8 | Two ledgers | Same business, with and without it | Draggable divider between two cash curves | (2100, 2400) mechanism | Pan west |
| 9 | You are here | Start with one invoice today | Camera lowers to a single invoice on a desk | (2100, 4600) | Descend (zoom in from high) |
| 10 | Questions? | (callback) | The dull template returns, tilted one degree | (0, 0) home | Long pull-back flight home |

### 1.5 Gate

After presenting the plan, ask: **"Which scene feels weakest?"** and **"Does the camera path make sense on the map?"** Cut or replace the weak scene; re-layout rather than re-script if the path feels wrong. Do not start Phase 3 without approval.

---

## Phase 2: Beat-by-beat script

For each beat of each scene, write the spoken line and its timing.

- Spoken sentences, 1 to 3 per beat, as if talking to one person. A beat's dwell seconds should roughly match its lines at natural speaking pace — the timeline is the rehearsal clock.
- Stage directions in parentheses: (pause 3 seconds) (say nothing, let the camera travel) (look at the screen, not the room). **Travel moves get stage directions too** — either a bridging line or an explicit "(say nothing during the flight)".
- **Say each number's type out loud**: "this is measured", "this is an illustration", "this is my speculation".
- End each scene with the hardest likely question and a prepared answer: "If someone asks…".
- Make the first and last lines rhyme: if the opener says "This will be a very boring introduction", the closer returns to it with a twist.

The script structure must match the code: `notes[i]` belongs to beat `i` of its scene, and the player shows it automatically while that beat is on the timeline. Add a total-runtime check: sum of dwells + travels should land inside the mode's talk length.

---

## Phase 3: Engine and first scenes

### 3.1 Build these five first, to test the feel

1. `opener`: dull title region (white, system sans-serif, black title, gray subtitle) at the world origin.
2. `agenda`: dull agenda with bullets, one hop east.
3. `break`: a selection box grabs the content, the content falls away — and the camera pulls back to reveal that the dull district is one small corner of a much larger world.
4. The most confident metaphor scene from the plan, placed at its planned coordinates.
5. `callback`: the dull template at the opener's coordinates with a small change (for example, tilted by one degree), reached by a flight home.

Publish, ask the user to let it autoplay once without touching anything, and ask: **Does it play like a film? Is any camera move uncomfortable or confusing? Did the break land? Was the metaphor clear without explanation?**

### 3.2 Technology choices

- **Default: Canvas 2D.** Stable, small, enough for most metaphors (scale, translation, zoom, masks, selection boxes, particles). The camera is just a transform applied before drawing the world.
- **Real 3D only when the metaphor needs it** (rotation, lighting, depth of field). Load a pinned UMD build such as `https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`. Do not use `CapsuleGeometry` or `OrbitControls`. Use two stacked canvases: WebGL below, 2D above for text and interface (`pointer-events:none` on the top one). Dispose of geometries, materials, and textures when leaving a 3D scene. In a 3D world the same model applies: regions have positions, the camera flies between them, the timeline drives everything.
- Use a system font stack, not embedded font files: `system-ui,-apple-system,"Segoe UI","PingFang SC","Microsoft YaHei",sans-serif`.
- Keep the file under 2 MB. No external images, fonts, or network requests.
- Published-page limits: scripts may only come from cdnjs, jsDelivr (`/npm/`), the Tailwind CDN, or the jQuery CDN, and must be pinned to exact versions. Requests to any other host are silently blocked.

### 3.3 Experience spec

**The world and the camera**

- World coordinates: one scene frame = 1920×1080 world units, centered on the scene's `(x, y)`. Scenes draw in local coordinates (0..1920, 0..1080); the engine applies camera + placement transforms. Scenes not near the viewport are culled, not drawn.
- Camera state is `{x, y, zoom, rot}`. `zoom` multiplies the fit-to-height scale. Every scene defines its resting camera (its center, a zoom, usually 1) and each beat may add an offset `{dx, dy, zoom, rot}`; the engine interpolates offsets between beats across the dwell.
- Travel duration comes from the plan (default: clamp(1.2 s … 3.5 s) by distance). During travel the arriving scene is drawn at beat 0 and the departing scene at its final beat — because everything is pure functions of time, the world simply slides by.
- Ease every move (easeInOut). No linear pans, no hard stops. A cut is allowed only as a deliberate device (the break may use one), never as a default.

**The timeline and the player**

- The timeline is the sum of all travels + dwells. Playback **autoplays on load** and loops only if the plan says so; otherwise it stops on the final frame and the play button becomes "replay".
- Player bar (bottom, auto-hides after 3 s idle, reappears on pointer move or touch):
  - Play/pause button.
  - Progress track with **chapter ticks** at each scene's start; hovering or long-pressing a tick shows the scene title; **dragging scrubs** (pointer capture, updates on the move, notes and hash follow).
  - Time readout `m:ss / m:ss`.
  - Chapter button opening the chapter list; fullscreen button.
- Keys: `Space` play/pause; `→` / `←` next / previous **chapter**; `Shift+→` / `Shift+←` seek ±10 s; `Home` restart; `N` notes bar; `O` **map view**; `.` black screen; `F` fullscreen; `?` help.
- Map view (`O`): the camera animates out until the whole world fits; each region is labeled with its title; clicking a region flies there and resumes play at that chapter. `Esc` or `O` again exits back to the current chapter's framing.
- Touch: tap the canvas to toggle play/pause (except on interactive scenes, where the tap belongs to the scene — there, use the player bar's button); drag the progress track to scrub; swipe left/right on the canvas for chapter prev/next.
- Speaker notes (`N`): a bottom bar showing the current segment's note, advancing automatically with playback and scrubbing. In live presenting, pausing keeps the current note on screen.
- Hide the cursor after 3 seconds of stillness (except over the player bar).
- Deep links: scene `id`s use ASCII letters, digits, and hyphens, mirrored to `location.hash` as `#scene-id` (updated with `history.replaceState` as chapters change, so scrubbing doesn't spam history); loading with a hash seeks to that chapter paused or playing per the plan's default. Avoid `settings`, `sidebar`, `customize`, `upgrade`, and `downloads` as ids.
- Respect `prefers-reduced-motion`: shorten travels (×0.4), cap zoom ratios, and swap long flights for quick fades.
- Every scene's `draw(g, p)` is a **pure function of its beat progress `p`**, and `p` is a pure function of global time `T`: no accumulated internal state, so scrubbing backward renders correctly. Use a seeded random generator when randomness is needed.
- Scenes design at 1920×1080 local units, so text sizes are literal pixels at that scale; legibility at other aspect ratios follows from the camera transform.
- **At most 12 words of text per scene.**
- Show data honesty on screen: call `g.tag('Illustration')` (or `Measured`, `Estimate`, `Speculation`) so the label is visible, not just spoken.

### 3.4 Reference engine (Canvas 2D, world + camera + timeline)

Start from this, replacing `SCENES` with the approved plan. It includes the world/camera/timeline engine, a dull opener at the origin, the signature "break" with a pull-back reveal, one metaphor scene, a player bar with chapter ticks and scrubbing, map view, speaker notes that follow the timeline, deep links, touch support, and reduced-motion handling.

```html
<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Talk title</title>
<style>
html,body{margin:0;height:100%;overflow:hidden;background:#0c0d11;font:15px/1.5 system-ui,-apple-system,"Segoe UI","PingFang SC","Microsoft YaHei",sans-serif}
#stage{position:fixed;inset:0;width:100%;height:100%;display:block;touch-action:none;outline:none}
body.idle{cursor:none}
#notes{position:fixed;left:0;right:0;bottom:64px;padding:16px 24px;background:rgba(16,18,24,.92);color:#f2f4f8;font-size:18px;white-space:pre-line;z-index:5}
#bar{position:fixed;left:0;right:0;bottom:0;padding:10px 16px calc(10px + env(safe-area-inset-bottom,0px));display:flex;align-items:center;gap:14px;background:linear-gradient(transparent,rgba(10,11,14,.85) 40%);color:#f2f4f8;z-index:6;transition:opacity .3s}
body.idle #bar{opacity:0;pointer-events:none}
#bar button{all:unset;cursor:pointer;font-size:18px;padding:6px 10px;border-radius:6px;background:rgba(255,255,255,.08)}
#track{position:relative;flex:1;height:22px;display:flex;align-items:center;cursor:pointer;touch-action:none}
#track::before{content:'';position:absolute;left:0;right:0;height:4px;border-radius:2px;background:rgba(255,255,255,.25)}
#fill{position:absolute;left:0;height:4px;border-radius:2px;background:#2b5cff;pointer-events:none}
.tick{position:absolute;top:50%;width:8px;height:8px;border-radius:50%;background:#f2f4f8;transform:translate(-50%,-50%);pointer-events:none}
#time{font:13px ui-monospace,Menlo,Consolas,monospace;min-width:92px;text-align:right}
#chaps{position:fixed;right:16px;bottom:64px;background:rgba(16,18,24,.95);color:#f2f4f8;border-radius:8px;padding:8px;z-index:7;min-width:220px}
#chaps button{all:unset;display:block;width:100%;cursor:pointer;padding:8px 12px;border-radius:6px}
#chaps button[aria-current=true]{background:rgba(43,92,255,.35)}
#help{position:fixed;right:24px;bottom:64px;background:rgba(16,18,24,.92);color:#f2f4f8;padding:16px 20px;white-space:pre-line;z-index:7}
[hidden]{display:none!important}
</style></head><body>
<canvas id="stage" tabindex="0" aria-label="Presentation"></canvas>
<div id="notes" hidden></div>
<div id="bar">
  <button id="play" aria-label="Play or pause">⏸</button>
  <div id="track" role="slider" aria-label="Timeline"></div>
  <div id="time">0:00 / 0:00</div>
  <button id="chapbtn" aria-label="Chapters">☰</button>
  <button id="fsbtn" aria-label="Fullscreen">⛶</button>
</div>
<div id="chaps" hidden></div>
<div id="help" hidden>Space   play / pause
→ ←     next / previous chapter
Shift+→ seek +10s
N       speaker notes
O       map view (click a region to fly there)
.       black screen
F       fullscreen</div>
<script>
const cv=document.getElementById('stage'),ctx=cv.getContext('2d');
let W=0,H=0;
function fit(){const d=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;cv.width=W*d;cv.height=H*d;ctx.setTransform(d,0,0,d,0,0)}
addEventListener('resize',fit);fit();
const RM=!!(window.matchMedia&&matchMedia('(prefers-reduced-motion: reduce)').matches);
const clamp=(x,a=0,b=1)=>Math.min(b,Math.max(a,x));
const easeIO=t=>t<.5?4*t*t*t:1-Math.pow(-2*t+2,3)/2;
const ease=t=>t<.5?2*t*t:1-Math.pow(-2*t+2,2)/2;
const lerp=(a,b,t)=>a+(b-a)*t;
const seg=(p,k)=>ease(clamp(p-k));   // eased progress 0..1 between beat k and beat k+1
function rng(s){return()=>{s|=0;s=s+0x6D2B79F5|0;let t=Math.imul(s^s>>>15,1|s);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}}
function tag(text,color='#8a8f98'){ctx.save();ctx.font=`22px ui-monospace,Menlo,Consolas,monospace`;ctx.textAlign='left';ctx.textBaseline='alphabetic';ctx.fillStyle=color;ctx.fillText(text.toUpperCase(),48,1040);ctx.restore()}

/* Scene registry — the plan, as data.
   x,y: center of the scene's 1920×1080 frame in world units. zoom: resting camera zoom.
   travel: seconds of camera flight INTO this scene (ignored for scene 0).
   dwell: seconds inside the scene. beats[i].dur = seconds to animate INTO beat i (sum should ≈ dwell).
   beats[i].cam (optional): camera offset {dx,dy,zoom,rot} reached at beat i.
   notes[i] belongs to beat i. draw(g,p): pure function of beat progress p (0..beats-1, continuous). */
const SCENES=[
 {id:'opener',title:'Opener',x:0,y:0,zoom:1,dwell:6,beats:[{dur:.01}],
  notes:['This is an introduction to [Product].\n(Say it flatly. Let the slide be boring. Wait.)'],
  draw(g,p){const{ctx}=g;ctx.fillStyle='#fff';ctx.fillRect(0,0,1920,1080);ctx.textAlign='center';ctx.textBaseline='middle';
   ctx.fillStyle='#000';ctx.font='96px Arial,sans-serif';ctx.fillText('[Product name]',960,454);
   ctx.fillStyle='#7f7f7f';ctx.font='44px Arial,sans-serif';ctx.fillText('An Overview',960,594)}},

 {id:'break',title:'Break',x:2100,y:0,zoom:1,travel:1.6,dwell:12,
  beats:[{dur:.01},{dur:2.5},{dur:3.5,cam:{zoom:.55}}],
  notes:['Here is the agenda: introduction, benefits and challenges, next steps.\n(Read the bullets slowly. Then stop talking.)','(Say nothing. A selection box appears.)','(Say nothing. Let it fall — and notice: this dull corner is one small district of a much bigger world.)'],
  draw(g,p){const{ctx,seg,lerp,rng}=g;const a=seg(p,0),b=seg(p,1);
   ctx.fillStyle='#fff';ctx.fillRect(0,0,1920,1080);
   ctx.textAlign='left';ctx.textBaseline='middle';
   if(b<1){ctx.fillStyle='#000';ctx.font='80px Arial,sans-serif';ctx.globalAlpha=1-b;ctx.fillText('Agenda',230,216);ctx.globalAlpha=1}
   const R=rng(7);
   ['Introduction','Benefits and challenges','Next steps'].forEach((t,i)=>{
     const fall=b*b*972*(.6+R()),rot=(R()-.5)*b*1.4;
     ctx.save();ctx.translate(288,432+i*90+fall);ctx.rotate(rot);ctx.globalAlpha=1-b;
     ctx.fillStyle='#262626';ctx.font='46px Arial,sans-serif';ctx.fillText('•   '+t,0,0);ctx.restore()});
   ctx.globalAlpha=1;
   if(b<1&&a>0){const x0=230,y0=324,x1=lerp(x0,1344,a),y1=lerp(y0,713,a);
     ctx.globalAlpha=1-b;ctx.strokeStyle='#2b5cff';ctx.lineWidth=2;ctx.strokeRect(x0,y0,x1-x0,y1-y0);ctx.fillStyle='#fff';
     for(const[x,y]of[[x0,y0],[x1,y0],[x0,y1],[x1,y1],[(x0+x1)/2,y0],[(x0+x1)/2,y1],[x0,(y0+y1)/2],[x1,(y0+y1)/2]]){ctx.fillRect(x-5,y-5,10,10);ctx.strokeRect(x-5,y-5,10,10)}
     ctx.globalAlpha=1}}},

 {id:'compounding',title:'Thirty steps',x:4600,y:0,zoom:1,travel:2.2,dwell:16,
  beats:[{dur:.01},{dur:6},{dur:8}],
  notes:['Say each step is only 1.5 times better than the last.','Ten steps in…','Thirty steps. Same ratio, same push.\n(Pause.)'],
  draw(g,p){const{ctx,seg,clamp}=g;ctx.fillStyle='#faf6ef';ctx.fillRect(0,0,1920,1080);
   const shown=1+9*seg(p,0)+20*seg(p,1);
   const top=Math.pow(1.5,shown-1),k=(1080*.62)/top;
   const bw=Math.max(2,1920/36);ctx.fillStyle='#2a221a';
   for(let i=0;i<Math.ceil(shown);i++){const h=Math.pow(1.5,i)*k*clamp(shown-i);ctx.fillRect(1920*.08+i*bw*1.15,1080*.85-h,bw,h)}
   ctx.font='72px system-ui,sans-serif';ctx.textAlign='left';ctx.textBaseline='alphabetic';ctx.fillText(`Step ${Math.ceil(shown)}`,1920*.08,1080*.16);
   g.tag('Illustration')}}
];

/* ——— Timeline construction ——— */
const TL=[];{let t=0;SCENES.forEach((sc,i)=>{const travel=i===0?0:(sc.travel||2)*(RM?.4:1);const start=t+travel;TL.push({start,dwellStart:start,end:start+sc.dwell,travel});t=start+sc.dwell})}
const TOTAL=TL.length?TL[TL.length-1].end:0;
const sceneAt=T=>{for(let i=TL.length-1;i>=0;i--)if(T>=TL[i].start-(TL[i].travel||0))return i;return 0};
function beatP(sc,T,segT){ // continuous beat progress: interval into beat i lasts beats[i].dur seconds
  const lt=T-segT.dwellStart;if(lt<=0)return 0;let acc=0;
  for(let i=1;i<sc.beats.length;i++){const d=sc.beats[i].dur||1;if(lt<acc+d)return (i-1)+(lt-acc)/d;acc+=d}
  return sc.beats.length-1}
function camOf(sc,bp){ // camera state for scene sc at beat progress bp (interpolates beat i → beat i+1)
  const B=sc.beats,base={dx:0,dy:0,zoom:1,rot:0};
  const get=k=>({...base,...(B[Math.max(0,Math.min(B.length-1,k))].cam||{})});
  const i=Math.floor(bp);
  if(i>=B.length-1){const c=get(B.length-1);return{x:sc.x+c.dx,y:sc.y+c.dy,zoom:(sc.zoom||1)*c.zoom,rot:c.rot}}
  const a=get(i),b=get(i+1),e=easeIO(clamp(bp-i));
  return{x:sc.x+lerp(a.dx,b.dx,e),y:sc.y+lerp(a.dy,b.dy,e),zoom:(sc.zoom||1)*lerp(a.zoom,b.zoom,e),rot:lerp(a.rot,b.rot,e)}}
function camAt(T){
  const i=sceneAt(T),sc=SCENES[i],sg=TL[i];
  if(T<sg.dwellStart&&i>0){const prev=SCENES[i-1],pp=prev.beats.length-1;
    const a=camOf(prev,pp),b=camOf(sc,0),f=easeIO(clamp((T-(sg.dwellStart-sg.travel))/sg.travel));
    return{x:lerp(a.x,b.x,f),y:lerp(a.y,b.y,f),zoom:Math.exp(lerp(Math.log(a.zoom),Math.log(b.zoom),f)),rot:lerp(a.rot,b.rot,f)}}
  return camOf(sc,beatP(sc,T,sg))}
function worldBBox(){let x0=1/0,y0=1/0,x1=-1/0,y1=-1/0;SCENES.forEach(sc=>{x0=Math.min(x0,sc.x-960);y0=Math.min(y0,sc.y-540);x1=Math.max(x1,sc.x+960);y1=Math.max(y1,sc.y+540)});return{x0,y0,x1,y1}}

/* ——— Player state ——— */
const $=id=>document.getElementById(id);
const S={T:0,playing:true,black:false,map:false,scrub:false,curScene:-1,curNote:''};
const ptr={x:0,y:0,down:false};
function fmt(s){s=Math.max(0,Math.round(s));return Math.floor(s/60)+':'+String(s%60).padStart(2,'0')}
function seek(t,play){S.T=clamp(t,0,TOTAL);if(play!==undefined)S.playing=play;syncUI(true)}
function chapterStart(i){return TL[i].dwellStart}
function gotoChapter(i){seek(chapterStart(i),true)}
function curBeatIdx(){const i=sceneAt(S.T);return Math.floor(beatP(SCENES[i],S.T,TL[i]))}
function renderNotes(){const i=sceneAt(S.T),sc=SCENES[i];const txt=(sc.notes&&sc.notes[curBeatIdx()])||'';
  if(txt!==S.curNote){S.curNote=txt;$('notes').textContent=txt}
  if(i!==S.curScene){S.curScene=i;const id=sc.id;if(location.hash.slice(1)!==id)history.replaceState(null,'','#'+id);buildChaps()}}
function buildChaps(){const c=$('chaps');c.innerHTML='';SCENES.forEach((sc,i)=>{const b=document.createElement('button');b.textContent=(i+1)+'. '+sc.title+'  ·  '+fmt(chapterStart(i));
  if(i===S.curScene)b.setAttribute('aria-current','true');b.onclick=()=>{c.hidden=true;gotoChapter(i)};c.appendChild(b)})}
function buildTicks(){const tr=$('track');tr.querySelectorAll('.tick').forEach(e=>e.remove());
  SCENES.forEach((sc,i)=>{const d=document.createElement('div');d.className='tick';d.style.left=(chapterStart(i)/TOTAL*100)+'%';d.title=sc.title;tr.appendChild(d)});
  const f=document.createElement('div');f.id='fill';tr.appendChild(f)}
function syncUI(force){$('play').textContent=S.playing?'⏸':'▶';
  const f=$('fill');if(f)f.style.width=(S.T/TOTAL*100)+'%';
  $('time').textContent=fmt(S.T)+' / '+fmt(TOTAL);renderNotes()}
function fitCam(){const bb=worldBBox(),zw=(bb.x1-bb.x0),zh=(bb.y1-bb.y0);
  return{x:(bb.x0+bb.x1)/2,y:(bb.y0+bb.y1)/2,zoom:Math.min(W/zw,H/zh)*(1080/H),rot:0}}

let last=performance.now(),idleT=0;
function frame(now){
  const dt=Math.min(.05,(now-last)/1000);last=now;
  if(S.playing&&!S.scrub){S.T=Math.min(TOTAL,S.T+dt);if(S.T>=TOTAL)S.playing=false}
  const cam=S.map?fitCam():camAt(S.T);
  const s=(H/1080)*cam.zoom;
  ctx.fillStyle='#0c0d11';ctx.fillRect(0,0,W,H);
  ctx.save();ctx.translate(W/2,H/2);ctx.scale(s,s);ctx.rotate((cam.rot||0)*Math.PI/180);ctx.translate(-cam.x,-cam.y);
  const vw=W/s/2+80,vh=H/s/2+80;
  SCENES.forEach((sc,i)=>{
    if(Math.abs(sc.x-cam.x)>vw+960||Math.abs(sc.y-cam.y)>vh+540)return;   // cull off-screen regions
    const p=S.map?sc.beats.length-1:beatP(sc,S.T,TL[i]);
    ctx.save();ctx.translate(sc.x-960,sc.y-540);
    try{sc.draw({ctx,W:1920,H:1080,U:1,t:now/1000,ease,clamp,lerp,seg,rng,tag,ptr},p)}catch(e){console.error(e)}
    ctx.restore();
    if(S.map){ctx.save();ctx.fillStyle='#f2f4f8';ctx.font='44px system-ui,sans-serif';ctx.textAlign='center';ctx.fillText(sc.title,sc.x,sc.y-580);ctx.restore()}});
  ctx.restore();
  if(S.map){ctx.fillStyle='#f2f4f8';ctx.font='20px system-ui,sans-serif';ctx.textAlign='center';ctx.fillText('Map view — click a region to fly there. Esc to exit.',W/2,36)}
  if(S.black){ctx.fillStyle='#000';ctx.fillRect(0,0,W,H)}
  syncUI();
  idleT+=dt;document.body.classList.toggle('idle',idleT>3&&!S.scrub);
  requestAnimationFrame(frame)}

/* ——— Controls ——— */
$('play').onclick=()=>{if(S.T>=TOTAL)S.T=0;S.playing=!S.playing;syncUI(true)};
$('fsbtn').onclick=()=>{document.fullscreenElement?document.exitFullscreen():document.documentElement.requestFullscreen&&document.documentElement.requestFullscreen()};
$('chapbtn').onclick=()=>{buildChaps();$('chaps').hidden=!$('chaps').hidden};
const track=$('track');
function scrubTo(e){const r=track.getBoundingClientRect();seek(clamp((e.clientX-r.left)/r.width)*TOTAL)}
track.addEventListener('pointerdown',e=>{S.scrub=true;track.setPointerCapture(e.pointerId);scrubTo(e)});
track.addEventListener('pointermove',e=>{if(S.scrub)scrubTo(e)});
track.addEventListener('pointerup',()=>{S.scrub=false});
addEventListener('keydown',e=>{const k=e.key;idleT=0;
  if(k===' '){e.preventDefault();$('play').click()}
  else if(k==='ArrowRight'&&e.shiftKey)seek(S.T+10,true);
  else if(k==='ArrowLeft'&&e.shiftKey)seek(S.T-10,true);
  else if(k==='ArrowRight')gotoChapter(Math.min(SCENES.length-1,sceneAt(S.T)+1));
  else if(k==='ArrowLeft')gotoChapter(Math.max(0,sceneAt(S.T)- (S.T-chapterStart(sceneAt(S.T))<2?1:0)));
  else if(k==='Home')seek(0,true);
  else if(k==='n'||k==='N')$('notes').hidden=!$('notes').hidden;
  else if(k==='o'||k==='O')S.map=!S.map;
  else if(k==='?')$('help').hidden=!$('help').hidden;
  else if(k==='.')S.black=!S.black;
  else if(k==='f'||k==='F')$('fsbtn').click();
  else if(k==='Escape'){S.map=false;$('chaps').hidden=true;$('help').hidden=true}});
let sx=0,sy=0;
cv.addEventListener('pointerdown',e=>{ptr.down=true;sx=e.clientX;sy=e.clientY});
addEventListener('pointermove',e=>{ptr.x=e.clientX;ptr.y=e.clientY;idleT=0});
addEventListener('pointerup',e=>{ptr.down=false;const dx=e.clientX-sx,dy=e.clientY-sy;
  if(e.target!==cv)return;
  if(S.map&&Math.abs(dx)<8&&Math.abs(dy)<8){const cam=fitCam(),s=(H/1080)*cam.zoom;
    const wx=cam.x+(e.clientX-W/2)/s,wy=cam.y+(e.clientY-H/2)/s;
    const i=SCENES.findIndex(sc=>Math.abs(wx-sc.x)<960&&Math.abs(wy-sc.y)<540);
    if(i>=0){S.map=false;gotoChapter(i)}return}
  if(Math.abs(dx)>60&&Math.abs(dy)<40){dx<0?gotoChapter(Math.min(SCENES.length-1,sceneAt(S.T)+1)):gotoChapter(Math.max(0,sceneAt(S.T)-1))}
  else if(Math.abs(dx)<8&&Math.abs(dy)<8){const sc=SCENES[sceneAt(S.T)];if(!sc.interactive)$('play').click()}});
addEventListener('hashchange',()=>{const i=SCENES.findIndex(x=>x.id===location.hash.slice(1));if(i>=0)gotoChapter(i)});

buildTicks();
const i0=SCENES.findIndex(x=>x.id===location.hash.slice(1));
if(i0>0)seek(chapterStart(i0),true);
syncUI(true);
requestAnimationFrame(frame);
</script></body></html>
```

Conventions when adding scenes:

- Append objects to `SCENES` with their planned `x, y` coordinates. Keep districts clustered and the path walkable; if a new scene forces a long flight, reconsider its position before accepting the flight.
- Use `seg(p,k)` for the progress of each beat. Set each beat's `cam` offset when the framing should tighten or drift during the dwell; the resting framing is `{dx:0, dy:0, zoom:1, rot:0}` relative to the scene's own `zoom`.
- Draw the scene's background yourself every frame, in local 0..1920 × 0..1080 coordinates; never rely on the previous frame or on anything outside your region.
- For interactive scenes, set `interactive:true`, read `g.ptr` (mouse and touch), and still make the final beat look complete without interaction. Note: on interactive scenes the canvas tap belongs to the scene, so play/pause lives on the player bar.
- Add new travel styles by changing how `camAt` interpolates (for example, arc the path via a midpoint zoom-out for district changes: zoom dips toward map height mid-flight). Keep it a pure function of `T`.
- Keep one palette per deck: one ink, one paper, one accent. The dull template stays pure white, black, and gray so the break has real contrast.

### 3.5 Verify and publish

- With bash available, save the `<script>` body to a temp `.js` file and run `node --check` on it.
- Scrub test before publishing: drag the progress bar to 25%, 50%, 75%, and back to 0 — every frame must look intentional, and the first frame must be pixel-identical to a fresh load.
- With an Artifact tool, write the HTML to the outputs folder and publish it. Update the same link for later iterations; use the edit action for small changes.
- Without one, save an `.html` file and present it for download.
- Remove any code that calls external APIs, `window.storage`, or `api.anthropic.com` before publishing; none of these work in a published page.

After publishing, tell the user in one line how to watch it (it autoplays; `Space` pauses, drag the bar to scrub, `O` opens the map), then stop and wait for feedback.

---

## Phase 4: Remaining scenes

- Build 2 to 3 scenes per batch, publish after each batch, and let the user look before continuing.
- Self-check every scene as you write it:
  - Scrub back, then forward again: is the picture identical at the same timecode? (`draw` and the camera must be pure functions of `T`.)
  - Is the last beat the strongest frame of the scene, and is the camera closest there?
  - Is on-screen text 12 words or fewer?
  - Is it readable in 16:9 landscape and 9:16 portrait?
  - Does the 10-second test still pass?
  - Watch the travel move into the scene at full speed: does the flight pass over anything readable that isn't meant to be seen yet? Route around, fly higher, or embrace it.
  - Chapter-jump test: land on this scene from the chapter menu, the progress tick, and a `#scene-id` link — all three must land on the same framing.
- Keep one visual system across the deck (see conventions above).
- Interactive scenes must support both mouse and touch, and the script must say "you can drag this".

---

## Phase 5: Honesty audit and handoff

### 5.1 Audit table

Review every scene and output:

| Scene | Number or claim on screen | Type (measured / estimated / illustration / speculation) | Source | Labeled on screen or in script? | Risk |
|---|---|---|---|---|---|

Rules:

- A number without a source is deleted or relabeled "illustration".
- Anything that looks like fact but is a projection must be labeled explicitly.
- No real brand logos, no invented customer names or quotes.
- Find the frame most likely to be quoted out of context and add a small caption to defuse it.

### 5.2 Final reply to the user

Keep it short. Include:

1. The link (or file).
2. Controls: it autoplays; `Space` play/pause, drag the progress bar to scrub, `→`/`←` chapters, `O` map view, `N` notes, `F` fullscreen; `#scene-id` jumps straight to a scene.
3. Assumptions and TBDs: what you assumed, which numbers are illustrations, and what evidence the user still needs to supply.
4. One rehearsal tip: watch it once untouched, the way a link recipient will; then run it once with the notes bar on (`N`). Deliver the dull opener truly flat; the break only works if the audience believed it — and let the camera finish its flight home before the last line.
5. One follow-up option, such as upgrading a specific scene to real 3D, or recording the autoplay timeline as a video export.

---

## Anti-patterns (fix on sight)

- Thinking in pages: a scene list with no map, or scenes placed in a straight line by default because "that's the order".
- Cuts everywhere: teleporting between scenes instead of flying, so the world never feels like one place.
- A camera flight that crosses readable content from a later scene (spoils it) or an earlier one (confuses).
- Zoom extremes and fast long flights that make viewers queasy; rotation used as decoration.
- Slides that are "title, three bullets, icon" — now with a pan between them. The metaphor rule did not change.
- Two claims in one scene.
- A metaphor that needs a paragraph to explain.
- Decorative particles or glow unrelated to the claim.
- Numbers without sources, or projections presented as facts.
- An opener that is not dull enough, so the break has no contrast.
- No callback at the end; the camera just stops at the last claim instead of coming home.
- A progress bar with no chapter ticks, or notes that only advance by hand in an autoplay talk.
- Generating every scene before the user has seen the first one.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Scrubbing back shows the wrong picture | `draw` or camera keeps state between frames | Derive everything from `T`; use seeded `rng` |
| Text too small on phones | Text sized for screen pixels instead of world units | Design scenes at 1920×1080 local units; check the resting zoom |
| Blank screen after publish | Script from a blocked host, or unpinned version | Use cdnjs with an exact version, or drop the library |
| Camera move feels rushed or seasick | Travel too short for the distance, zoom ratio too big, linear easing | Lengthen the travel, cap zoom at 4× per move, keep easeInOut; for district changes dip the zoom out mid-flight instead of one straight fast pan |
| Animation within a scene feels rushed | `dur` too short for the key beat | Lengthen only the last beat, not all of them |
| Break does not land | Opener is not dull or long enough | Strip all color and decoration; hold it for a few seconds |
| A later scene is readable during a flight | Camera path crosses it at low zoom | Raise the flight (zoom out until regions are shapes), route around, or move the scene |
| Progress bar chapters don't match the script | Dwell/travel changed after notes were timed | Rebuild the timeline from the scene data (it is derived, never hand-maintained) and re-check the total runtime |
| Slow on mobile | Heavy per-frame work, too many regions drawn | Cap DPR at 2 (already done), reduce particle count, keep viewport culling on |

## Final checklist

- [ ] The world has a map: every scene has planned coordinates, districts make sense, home is a place
- [ ] Opening two regions are genuinely dull; the break is a clear visual event and the pull-back reveals the world
- [ ] Each scene has one claim and a title of 3 words or fewer
- [ ] Each scene has at least 2 beats (except the opener), with the strongest change last and the tightest framing last
- [ ] Every beat has a script line, stage directions, and a dwell that fits its lines
- [ ] Every number has a type and a source or an "illustration" label, visible on screen
- [ ] It autoplays cleanly from load; pause, scrub (both directions), and chapter jumps (menu, ticks, keys, hash) all land correctly
- [ ] Camera moves are eased, within zoom/rotation comfort limits, and never cross readable unrevealed content
- [ ] Works with keyboard and touch; readable in landscape and portrait; map view fits the whole world
- [ ] The ending flies home to the dull template with one small change
- [ ] Self-contained file, no external requests, within the size budget
