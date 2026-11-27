---
name: boring-slide-skill
description: Guides the user end to end through building a concept-driven, full-screen "scene" presentation, inspired by "The Last Boring Slide". It opens with a deliberately dull template, breaks it, then proves one idea per slide with one physical metaphor, writes beat-by-beat speaker notes with stage directions, and publishes a single-file HTML talk site. Use this skill whenever the user wants a product, company, or idea introduction that is unconventional, cinematic, canvas-based, "one metaphor per slide", "not like PowerPoint", a "keyboard-driven talk site", or a 3D/scene-style slide experience, or mentions "boring slide", or asks to imitate a viral artifact-style presentation, even if they never say "skill" or "3D". Do NOT use for ordinary bullet-point decks (use the pptx/slides tooling) or plain documents.
---

# Boring Slide Skill

Turn a product, company, or idea into a talk that plays on one full-screen canvas, where each scene makes one abstract claim physically felt. The result should feel like a single continuous camera move, not a stack of slides.

What to borrow from the original (the method, not its content):

1. **Open with the dullest possible slide** (title plus agenda bullets), then break it. Close by returning to the same dull template with one small change.
2. **One full-window canvas, no visible interface.** The presenter drives it from the keyboard.
3. **One claim per scene**, shown as a metaphor the audience can see or touch (scale, motion, contrast).
4. **Scenes are made of beats.** Each key press advances one beat, and each beat has its own line of script.
5. **Speaker notes carry stage directions**: when to pause, when to say nothing.
6. **Every number is labeled honestly**: measured, estimated, illustration, or speculation.
7. **A complete arc**: contrast opener, old intuition, evidence, mechanism, scale, cost, choice, return to reality.

---

## How to run this skill

Six phases. **Stop and wait for the user's approval at the end of Phase 1 and Phase 3**, because those are the most expensive places to be wrong.

| Phase | Output | User gate |
|---|---|---|
| 0 Brief | Product brief | Ask only if information is missing |
| 1 Narrative plan | Scene table | **Required** |
| 2 Script | Beat-by-beat notes with stage directions | Review together with Phase 1 or skim quickly |
| 3 Engine and first scenes | Playable talk: opener, break, one metaphor, callback | **Required** (feel and pacing) |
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

Rule of thumb: one scene per 60 to 90 seconds of speaking, and the dull opener should take under 20 seconds.

---

## Phase 0: Brief

Collect these 7 items. Fill in what you can from context, then restate them in 5 lines or fewer for the user to confirm. If the user only gives a product name and a one-liner, propose a draft brief and let them edit it rather than interrogating them.

1. **One-line definition**: what it is, for whom, what problem it solves.
2. **Audience and setting**: investors, customers, internal, public stage? How long? Presented live with a keyboard, or shared as a link for self-guided viewing?
3. **The old intuition**: what does the audience currently believe or do? Which belief must the product overturn?
4. **Three core claims**: each must be provable, not an adjective. "Fast" is not a claim; "from 3 days to 10 minutes" is.
5. **Evidence**: for each claim, what real data, case, or demo exists? Tag each as measured, estimated, or illustration.
6. **The one action** the audience should take afterward.
7. **Tone**: three keywords, and one style to avoid (for example "no blue-gradient tech look").

---

## Phase 1: Narrative and metaphor plan (no code yet)

### 1.1 Design rules

- Total scenes per the chosen mode, including opener and ending.
- Always start with **two dull slides** (title, agenda), then the **break**.
- One scene proves **one** claim. Scene titles are **1 to 3 words**.
- Every claim gets a physical metaphor that can be seen (scale, stacking, growth, motion) or operated (drag, click, select). **Never** "icon plus three bullets".
- Arc: contrast opener, the audience's old intuition, evidence, mechanism, scale or consequence, risk or cost, choice, return to reality plus callback.
- Each scene has 2 to 4 beats. Put the strongest change in the last beat.
- Every metaphor must pass the **10-second test**: someone who has not heard the script should understand what it is about within 10 seconds of the final beat. If it needs a paragraph to explain, discard it.

### 1.2 Output format

Present a table:

| # | Scene title | The one claim | Visual metaphor | Beat 1 / 2 / 3: what the audience sees | Interactive? | Data used (type) | Transition |
|---|---|---|---|---|---|---|---|

Then add two short sections:

- **Rejected metaphors (3)**: why each lost (too abstract, too decorative, does not match the claim).
- **Riskiest scene**: and the fallback if it fails (for example, a static before/after).

### 1.3 Metaphor library

Match by the type of claim, then rewrite for the specific product. Do not copy verbatim.

| Make the audience feel | Metaphor directions |
|---|---|
| Compounding or exponential growth | Dominoes where each is N times the last; camera keeps pulling back to follow the biggest one |
| The old way left behind | A linear-scale chart where all old data is flattened on the floor |
| A small edge amplified by scale | "One degree off": centimeters up close, whole moons far away |
| How time feels when things accelerate | A year of 365 days, each day sized by how much happens in it; dull months shrink to lint |
| Capability or reach | One lantern in the dark, then a brighter lantern, then everyone's lanterns, and it is still night |
| Automation | One person turning one screw, then thirty thousand at once on the same screen |
| Complexity collapsing | A tangle of wires that a "select all" snaps into alignment (reuse the selection-box animation) |
| A flywheel or loop | A big gear drives a small one that spins faster and pushes back on the big one |
| Two possible worlds | A draggable divider; the same scene on both sides with two different outcomes |
| Where we are now | The camera descends from a height to the ground and drops a "you are here" marker |
| Cost or burden | The same object at two scales, compared by weight or volume |

### 1.4 Sample plan (fictional product, for calibration)

A fictional invoicing tool, "LedgerLeaf", Standard mode:

| # | Title | Claim | Metaphor |
|---|---|---|---|
| 1 | Opener | (setup) | Dull title slide |
| 2 | Agenda | (setup) | Dull agenda bullets |
| 3 | Break | The deck is not what it seems | Selection box grabs the bullets, they fall away |
| 4 | Thirty days | Invoices sit unpaid far longer than anyone feels | A calendar where each day is sized by cash waiting |
| 5 | The pile | Manual follow-up does not scale | One person chasing one invoice, then 3,000 simultaneously |
| 6 | Ten minutes | Setup takes minutes | A progress bar that finishes before the sentence does |
| 7 | One degree | Small reconciliation errors compound | A ruler that is off by one degree, extended across a year of books |
| 8 | Two ledgers | Same business, with and without it | Draggable divider between two cash curves |
| 9 | You are here | Start with one invoice today | Camera lowers to a single invoice on a desk |
| 10 | Questions? | (callback) | The dull template returns, tilted one degree |

### 1.5 Gate

After presenting the plan, ask: **"Which scene feels weakest?"** and cut or replace it. Do not start Phase 3 without approval.

---

## Phase 2: Beat-by-beat script

For each beat of each scene, write the spoken line.

- Spoken sentences, 1 to 3 per beat, as if talking to one person.
- Stage directions in parentheses: (pause 3 seconds) (say nothing, let it run) (look at the screen, not the room).
- **Say each number's type out loud**: "this is measured", "this is an illustration", "this is my speculation".
- End each scene with the hardest likely question and a prepared answer: "If someone asks…".
- Make the first and last lines rhyme: if the opener says "This will be a very boring introduction", the closer returns to it with a twist.

The script structure must match the code: `notes[i]` belongs to beat `i`.

---

## Phase 3: Engine and first scenes

### 3.1 Build these five first, to test the feel

1. `opener`: dull title slide (white, system sans-serif, black title, gray subtitle).
2. `agenda`: dull agenda with bullets.
3. `break`: a selection box grabs the content, the content falls away, the real world appears.
4. The most confident metaphor scene from the plan.
5. `callback`: the dull template returns with a small change (for example, tilted by one degree).

Publish, ask the user to press through it, and ask: **Is the pacing too fast or slow? Did the break land? Was the metaphor clear without explanation?**

### 3.2 Technology choices

- **Default: Canvas 2D.** Stable, small, enough for most metaphors (scale, translation, zoom, masks, selection boxes, particles).
- **Real 3D only when the metaphor needs it** (rotation, lighting, depth of field). Load a pinned UMD build such as `https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`. Do not use `CapsuleGeometry` or `OrbitControls`. Use two stacked canvases: WebGL below, 2D above for text and interface (`pointer-events:none` on the top one). Dispose of geometries, materials, and textures when leaving a 3D scene.
- Use a system font stack, not embedded font files: `system-ui,-apple-system,"Segoe UI","PingFang SC","Microsoft YaHei",sans-serif`.
- Keep the file under 2 MB. No external images, fonts, or network requests.
- Published-page limits: scripts may only come from cdnjs, jsDelivr (`/npm/`), the Tailwind CDN, or the jQuery CDN, and must be pinned to exact versions. Requests to any other host are silently blocked.

### 3.3 Experience spec

- Full-screen canvas: `html,body{margin:0;height:100%;overflow:hidden}`, with `viewport-fit=cover`.
- Keys: `→` `Space` `PageDown` next beat; `←` `PageUp` previous; `N` notes bar; `O` all scenes; `.` black screen; `F` fullscreen; `?` help.
- Touch: swipe left or right; tap the right two thirds for next and the left third for previous.
- Hide the cursor after 3 seconds of stillness.
- A faint "press → to begin" hint appears if nothing is touched for 5 seconds (useful when the link is shared for self-guided viewing).
- Scene `id`s use ASCII letters, digits, and hyphens, mirrored to `location.hash` as plain `#scene-id` for deep links. Avoid `settings`, `sidebar`, `customize`, `upgrade`, and `downloads`.
- Respect `prefers-reduced-motion`: shorten animations rather than removing them.
- Every `draw(g, p)` is a **pure function of beat progress `p`**: no accumulated internal state, so going backward renders correctly. Use a seeded random generator when randomness is needed.
- Size text with `g.U = canvasHeight / 1080` so it stays legible at any aspect ratio.
- **At most 12 words of text per scene.**
- Show data honesty on screen: call `g.tag('Illustration')` (or `Measured`, `Estimate`, `Speculation`) so the label is visible, not just spoken.

### 3.4 Reference engine (Canvas 2D skeleton)

Start from this, replacing `SCENES` with the approved plan. It includes a dull opener, the signature "break", one metaphor scene, three transitions (`fade`, `wipe`, `cut`), a data-type tag, reduced-motion handling, deep links, and touch support.

```html
<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Talk title</title>
<style>
html,body{margin:0;height:100%;overflow:hidden;background:#fff;font:15px/1.5 system-ui,-apple-system,"Segoe UI","PingFang SC","Microsoft YaHei",sans-serif}
#stage{position:fixed;inset:0;width:100%;height:100%;display:block;touch-action:none;outline:none}
body.idle{cursor:none}
#notes{position:fixed;left:0;right:0;bottom:0;padding:16px 24px calc(16px + env(safe-area-inset-bottom,0px));background:rgba(16,18,24,.92);color:#f2f4f8;font-size:18px;white-space:pre-line}
#over{position:fixed;inset:0;background:rgba(12,13,17,.96);color:#f2f4f8;overflow:auto;padding:40px;display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:14px;align-content:start}
#over button{all:unset;cursor:pointer;padding:16px;border:1px solid #3a4150;border-radius:6px}
#over button[aria-current=true]{border-color:#2b5cff}
#help{position:fixed;right:24px;bottom:24px;background:rgba(16,18,24,.92);color:#f2f4f8;padding:16px 20px;white-space:pre-line}
[hidden]{display:none!important}
</style></head><body>
<canvas id="stage" tabindex="0" aria-label="Presentation"></canvas>
<div id="notes" hidden></div><div id="over" hidden></div>
<div id="help" hidden>→ Space   next beat
←   previous
N   speaker notes
O   all scenes
.   black screen
F   fullscreen</div>
<script>
const cv=document.getElementById('stage'),ctx=cv.getContext('2d');
let W=0,H=0,U=1;
function fit(){const d=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;U=H/1080;cv.width=W*d;cv.height=H*d;ctx.setTransform(d,0,0,d,0,0)}
addEventListener('resize',fit);fit();
const RM=!!(window.matchMedia&&matchMedia('(prefers-reduced-motion: reduce)').matches);
const clamp=(x,a=0,b=1)=>Math.min(b,Math.max(a,x));
const ease=t=>t<.5?2*t*t:1-Math.pow(-2*t+2,2)/2;
const lerp=(a,b,t)=>a+(b-a)*t;
const seg=(p,k)=>ease(clamp(p-k));   // eased progress 0..1 between beat k and beat k+1
function rng(s){return()=>{s|=0;s=s+0x6D2B79F5|0;let t=Math.imul(s^s>>>15,1|s);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}}
function tag(text,color='#8a8f98'){ctx.save();ctx.font=`${22*U}px ui-monospace,Menlo,Consolas,monospace`;ctx.textAlign='left';ctx.textBaseline='alphabetic';ctx.fillStyle=color;ctx.fillText(text.toUpperCase(),48*U,H-40*U);ctx.restore()}
const ptr={x:0,y:0,down:false};

/* Scene registry. beats[i].dur = seconds to animate INTO beat i. notes[i] belongs to beat i.
   enter: 'fade' (default) | 'wipe' | 'cut' */
const SCENES=[
 {id:'opener',title:'Opener',enter:'cut',beats:[{dur:.01}],
  notes:['This is an introduction to [Product].\n(Say it flatly. Let the slide be boring. Wait.)'],
  draw(g,p){const{ctx,W,H,U}=g;ctx.fillStyle='#fff';ctx.fillRect(0,0,W,H);ctx.textAlign='center';ctx.textBaseline='middle';
   ctx.fillStyle='#000';ctx.font=`${96*U}px Arial,sans-serif`;ctx.fillText('[Product name]',W/2,H*.42);
   ctx.fillStyle='#7f7f7f';ctx.font=`${44*U}px Arial,sans-serif`;ctx.fillText('An Overview',W/2,H*.55)}},

 {id:'break',title:'Break',enter:'cut',beats:[{dur:.01},{dur:1.4},{dur:2.2}],
  notes:['Here is the agenda: introduction, benefits and challenges, next steps.\n(Read the bullets slowly. Then press next and stop talking.)','(Say nothing. A selection box appears.)','(Say nothing. Let it fall. Pick up when the real scene appears.)'],
  draw(g,p){const{ctx,W,H,U,seg,lerp,rng}=g;const a=seg(p,0),b=seg(p,1);
   const bg=Math.round(lerp(255,12,b));ctx.fillStyle=`rgb(${bg},${bg},${bg+2})`;ctx.fillRect(0,0,W,H);
   ctx.textAlign='left';ctx.textBaseline='middle';
   if(b<1){ctx.fillStyle='#000';ctx.font=`${80*U}px Arial,sans-serif`;ctx.globalAlpha=1-b;ctx.fillText('Agenda',W*.12,H*.2);ctx.globalAlpha=1}
   const R=rng(7);
   ['Introduction','Benefits and challenges','Next steps'].forEach((t,i)=>{
     const fall=b*b*H*.9*(.6+R()),rot=(R()-.5)*b*1.4;
     ctx.save();ctx.translate(W*.15,H*.4+i*90*U+fall);ctx.rotate(rot);ctx.globalAlpha=1-b;
     ctx.fillStyle='#262626';ctx.font=`${46*U}px Arial,sans-serif`;ctx.fillText('•   '+t,0,0);ctx.restore()});
   ctx.globalAlpha=1;
   if(b<1&&a>0){const x0=W*.12,y0=H*.3,x1=lerp(x0,W*.7,a),y1=lerp(y0,H*.66,a);
     ctx.globalAlpha=1-b;ctx.strokeStyle='#2b5cff';ctx.lineWidth=2*U;ctx.strokeRect(x0,y0,x1-x0,y1-y0);ctx.fillStyle='#fff';
     for(const[x,y]of[[x0,y0],[x1,y0],[x0,y1],[x1,y1],[(x0+x1)/2,y0],[(x0+x1)/2,y1],[x0,(y0+y1)/2],[x1,(y0+y1)/2]]){ctx.fillRect(x-5*U,y-5*U,10*U,10*U);ctx.strokeRect(x-5*U,y-5*U,10*U,10*U)}
     ctx.globalAlpha=1}
   if(b>0){ctx.fillStyle='#f2f4f8';ctx.textAlign='center';ctx.font=`${64*U}px system-ui,sans-serif`;ctx.globalAlpha=b;ctx.fillText('Now the real talk.',W/2,H*.5);ctx.globalAlpha=1}}},

 {id:'compounding',title:'Thirty steps',enter:'fade',beats:[{dur:.01},{dur:4},{dur:6}],
  notes:['Say each step is only 1.5 times better than the last.','Ten steps in…','Thirty steps. Same ratio, same push.\n(Pause.)'],
  draw(g,p){const{ctx,W,H,U,seg,clamp}=g;ctx.fillStyle='#faf6ef';ctx.fillRect(0,0,W,H);
   const shown=1+9*seg(p,0)+20*seg(p,1);                     // visible bars (continuous)
   const top=Math.pow(1.5,shown-1),k=(H*.62)/top;             // camera zoom keeps the tallest bar at 62% height
   const bw=Math.max(2,W/36);ctx.fillStyle='#2a221a';
   for(let i=0;i<Math.ceil(shown);i++){const h=Math.pow(1.5,i)*k*clamp(shown-i);ctx.fillRect(W*.08+i*bw*1.15,H*.85-h,bw,h)}
   ctx.font=`${72*U}px system-ui,sans-serif`;ctx.textAlign='left';ctx.textBaseline='alphabetic';ctx.fillText(`Step ${Math.ceil(shown)}`,W*.08,H*.16);
   g.tag('Illustration')}}
];

/* ——— Engine (usually no changes needed) ——— */
const S={s:0,tb:0,cur:0,fade:0,black:false,started:false};
const $=id=>document.getElementById(id);
function renderNotes(){const sc=SCENES[S.s];$('notes').textContent=(sc.notes&&sc.notes[S.tb])||''}
function enter(s,b){S.s=s;S.tb=b;S.cur=b;S.fade=(SCENES[s].enter==='cut')?0:1;const id=SCENES[s].id;if(location.hash.slice(1)!==id)location.hash=id;renderNotes();buildOver()}
function next(){S.started=true;const sc=SCENES[S.s];if(S.tb<sc.beats.length-1){S.tb++;renderNotes()}else if(S.s<SCENES.length-1)enter(S.s+1,0)}
function prev(){if(S.tb>0){S.tb--;renderNotes()}else if(S.s>0)enter(S.s-1,SCENES[S.s-1].beats.length-1)}
function buildOver(){const o=$('over');o.innerHTML='';SCENES.forEach((sc,i)=>{const b=document.createElement('button');b.textContent=(i+1)+'. '+sc.title;
 if(i===S.s)b.setAttribute('aria-current','true');b.onclick=()=>{o.hidden=true;enter(i,0)};o.appendChild(b)})}
function toggle(id){const e=$(id);e.hidden=!e.hidden}

let last=performance.now(),idleT=0;
function frame(now){
 const dt=Math.min(.05,(now-last)/1000);last=now;const sc=SCENES[S.s];
 const dir=Math.sign(S.tb-S.cur);
 if(dir){const d=((sc.beats[dir>0?S.tb:Math.ceil(S.cur)].dur)||1)*(RM?.3:1),step=dt/d;S.cur=dir>0?Math.min(S.tb,S.cur+step):Math.max(S.tb,S.cur-step)}
 ctx.clearRect(0,0,W,H);
 try{sc.draw({ctx,W,H,U,t:now/1000,ease,clamp,lerp,seg,rng,tag,ptr},S.cur)}catch(e){console.error(e)}
 if(S.fade>0){ctx.fillStyle='#000';
  if(sc.enter==='wipe')ctx.fillRect(W*(1-S.fade),0,W*S.fade,H);
  else{ctx.globalAlpha=S.fade;ctx.fillRect(0,0,W,H);ctx.globalAlpha=1}
  S.fade=Math.max(0,S.fade-dt*(RM?6:3))}
 if(!S.started&&S.s===0&&now>5000){ctx.fillStyle='#9a9a9a';ctx.font=`${24*U}px Arial,sans-serif`;ctx.textAlign='center';ctx.textBaseline='alphabetic';ctx.fillText('Press → to begin',W/2,H-48*U)}
 if(S.black){ctx.fillStyle='#000';ctx.fillRect(0,0,W,H)}
 idleT+=dt;document.body.classList.toggle('idle',idleT>3);
 requestAnimationFrame(frame)}

addEventListener('keydown',e=>{const k=e.key;idleT=0;
 if(k==='ArrowRight'||k===' '||k==='PageDown'){e.preventDefault();next()}
 else if(k==='ArrowLeft'||k==='PageUp'){e.preventDefault();prev()}
 else if(k==='n'||k==='N')toggle('notes');
 else if(k==='o'||k==='O')toggle('over');
 else if(k==='?')toggle('help');
 else if(k==='.')S.black=!S.black;
 else if(k==='f'||k==='F'){document.fullscreenElement?document.exitFullscreen():document.documentElement.requestFullscreen&&document.documentElement.requestFullscreen()}
 else if(k==='Escape'){$('over').hidden=true;$('help').hidden=true}});
let sx=0;
cv.addEventListener('pointerdown',e=>{ptr.down=true;sx=e.clientX});
addEventListener('pointermove',e=>{ptr.x=e.clientX;ptr.y=e.clientY;idleT=0});
addEventListener('pointerup',e=>{ptr.down=false;const dx=e.clientX-sx;
 if(Math.abs(dx)>60){dx<0?next():prev()}
 else if(Math.abs(dx)<8&&e.target===cv){e.clientX<W/3?prev():next()}});
addEventListener('hashchange',()=>{const i=SCENES.findIndex(x=>x.id===location.hash.slice(1));if(i>=0&&i!==S.s)enter(i,0)});

const i0=SCENES.findIndex(x=>x.id===location.hash.slice(1));enter(Math.max(0,i0),0);S.fade=0;
requestAnimationFrame(frame);
</script></body></html>
```

Conventions when adding scenes:

- Append objects to `SCENES`. Use `seg(p,k)` for the progress of each beat.
- Draw the scene's background yourself every frame; never rely on the previous frame.
- For interactive scenes, read `g.ptr` (mouse and touch), and still make the final beat look complete without interaction.
- Add new transitions by extending the `S.fade` block (iris, blinds, and so on).
- Keep one palette per deck: one ink, one paper, one accent. The dull template stays pure white, black, and gray so the break has real contrast.

### 3.5 Verify and publish

- With bash available, save the `<script>` body to a temp `.js` file and run `node --check` on it.
- With an Artifact tool, write the HTML to the outputs folder and publish it. Update the same link for later iterations; use the edit action for small changes.
- Without one, save an `.html` file and present it for download.
- Remove any code that calls external APIs, `window.storage`, or `api.anthropic.com` before publishing; none of these work in a published page.

After publishing, tell the user in one line how to run it (press `→` to start, `N` for notes), then stop and wait for feedback.

---

## Phase 4: Remaining scenes

- Build 2 to 3 scenes per batch, publish after each batch, and let the user look before continuing.
- Self-check every scene as you write it:
  - Step back, then forward again: is the picture identical? (`draw` must be pure.)
  - Is the last beat the strongest frame of the scene?
  - Is on-screen text 12 words or fewer?
  - Is it readable in 16:9 landscape and 9:16 portrait?
  - Does the 10-second test still pass?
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
2. Controls: `→` advance, `N` notes, `O` all scenes, `.` black screen, `F` fullscreen; `#scene-id` jumps straight to a scene.
3. Assumptions and TBDs: what you assumed, which numbers are illustrations, and what evidence the user still needs to supply.
4. One rehearsal tip: run it once with the notes bar on (`N`), then once with it off. Deliver the dull opener truly flat; the break only works if the audience believed it.
5. One follow-up option, such as upgrading a specific scene to real 3D.

---

## Anti-patterns (fix on sight)

- Slides that are "title, three bullets, icon".
- Two claims in one scene.
- A metaphor that needs a paragraph to explain.
- Decorative particles or glow unrelated to the claim.
- Numbers without sources, or projections presented as facts.
- An opener that is not dull enough, so the break has no contrast.
- No callback at the end; the talk just stops at the last claim.
- Generating every scene before the user has seen the first one.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Going back shows the wrong picture | `draw` keeps state between frames | Derive everything from `p`; use seeded `rng` |
| Text too small on phones | Hard-coded pixel sizes | Multiply by `g.U` |
| Blank screen after publish | Script from a blocked host, or unpinned version | Use cdnjs with an exact version, or drop the library |
| Animation feels rushed | `dur` too short for the key beat | Lengthen only the last beat, not all of them |
| Break does not land | Opener is not dull or long enough | Strip all color and decoration; hold it for a few seconds |
| Slow on mobile | Heavy per-frame work | Cap DPR at 2 (already done), reduce particle count, cache static layers |

## Final checklist

- [ ] Opening two slides are genuinely dull; the break is a clear visual event
- [ ] Each scene has one claim and a title of 3 words or fewer
- [ ] Each scene has at least 2 beats, with the strongest change last
- [ ] Every beat has a script line and stage directions
- [ ] Every number has a type and a source or an "illustration" label, visible on screen
- [ ] Forward, backward, and direct jumps all render correctly
- [ ] Works with keyboard and touch; readable in landscape and portrait
- [ ] The ending returns to the dull template with one small change
- [ ] Self-contained file, no external requests, within the size budget
