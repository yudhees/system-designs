<!-- sdl:title: Pull CDN vs Push CDN -->
<!-- sdl:topic: CDN & Edge Caching -->
<template>
  <div class="labdoc">
    <header class="hero">
      <div class="eyebrow">System Design Lab · 2026-12-01 · CDN &amp; Edge Caching</div>
      <h1>Pull CDN vs push CDN: who decides what waits at the edge?</h1>
      <p class="hook">A new season goes live in 190 countries at the same moment. Should millions of first clicks go to your origin server, or should the files already be next to the viewers?</p>
      <div class="tldr">
        <b class="tag">TL;DR</b>
        <p>A <b>CDN</b> (content delivery network) keeps copies of your files on servers close to users. A <b>pull CDN</b> fetches a file from your origin the first time someone asks for it, then keeps it. A <b>push CDN</b> copies files out <b>before</b> anyone asks.</p>
        <p>Pull adapts to anything but pays on the first request, often at the worst moment. Push makes launches calm and moves data at quiet hours, but only works if you <b>predict demand well</b>. Most large systems mix both.</p>
      </div>
    </header>

    <section>
      <div class="eyebrow">The real-world problem</div>
      <h2>Netflix: copy it once, at night, before anyone presses play</h2>
      <p>In 2016-03, Netflix explained how its own CDN, Open Connect, delivers video. Open Connect places Netflix servers, called Open Connect Appliances (OCAs), inside or next to internet service providers (ISPs) worldwide.</p>
      <div class="story">
        <div class="beat"><span class="lbl">The challenge</span><p>Open Connect delivered <b>100% of Netflix video traffic</b>, at the time <b>over 125 million hours of viewing per day</b>. The next day, a new season would go out to <b>190 countries simultaneously</b>.</p></div>
        <div class="beat"><span class="lbl">What would break</span><p>If every server waited for the first viewer and then fetched the file, the first click in each place would cross oceans to the origin. Thousands of servers would do it at once, at the launch hour, while the network is busiest.</p></div>
        <div class="beat"><span class="lbl">What they did</span><p>Popularity models decide which file goes to which server. Netflix copies each file <b>once</b> per continent (their example is Australia), <b>during off-peak hours</b>, "when we're not competing with other internet traffic." Then it is replicated to <b>dozens of servers inside each ISP network</b>.</p></div>
        <div class="beat"><span class="lbl">What improved</span><p>"Almost all Netflix content is served from the local OCAs rather than 'upstream' from the internet." Close to <b>90%</b> of traffic went over direct connections to residential ISPs, from close to <b>1,000 locations</b>. Netflix says this proactive approach cuts demand on upstream capacity by <b>several orders of magnitude</b>.</p></div>
      </div>
      <div class="callout c-num"><span class="tag">Real numbers · the pull side</span>
        <p>Most website CDNs are pull CDNs, so they attack the "first request" cost differently. Cloudflare's tiered cache splits its data centers into lower tiers and upper tiers: "only the upper-tier can ask the origin for content." Cloudflare reported in 2021-09 that customers who enable it can see <b>a 60% or greater reduction in their cache miss rate</b>.</p></div>
    </section>

    <section>
      <div class="eyebrow">The concept</div>
      <h2>A newspaper kiosk and a library</h2>
      <div class="analogy">
        <div class="tile"><span class="t">Push: the kiosk</span><p>Before dawn, the publisher drops today's newspaper at every kiosk. The first reader gets it instantly. If the publisher guesses wrong, unsold papers waste the shelf, and a surprise story is not there.</p></div>
        <div class="tile"><span class="t">Pull: the library</span><p>The library orders a book from the central warehouse the first time a reader asks. That reader waits. Everyone after them finds it on the shelf. Old books leave when the shelf is full.</p></div>
        <div class="tile"><span class="t">Shield: the regional depot</span><p>Libraries order from a regional depot, not the warehouse. Ten libraries asking for the same new book cause one warehouse order, not ten.</p></div>
      </div>
      <ul>
        <li><b>Origin</b>: your own server or storage, where the original files live.</li>
        <li><b>Edge</b> (or PoP, point of presence): a CDN server near users that keeps copies.</li>
        <li><b>Hit / miss</b>: the edge has the file (hit) or must get it from somewhere else (miss).</li>
        <li><b>Fill</b>: copying files into an edge. Push fills on a schedule; pull fills on a miss.</li>
        <li><b>Origin shield</b> (or tiered cache): a middle layer of cache. Edges ask it, and only it asks the origin.</li>
        <li><b>TTL</b> (time to live): how long a pull edge may keep a copy before it checks the origin again.</li>
      </ul>

      <div class="callout c-key"><span class="tag">Key idea</span>
        <p>The difference is <b>who decides what sits at the edge</b>. In pull, the users decide, one request at a time. In push, you decide in advance. Push is a bet on your forecast. Pull is a bet that the first request is cheap enough.</p></div>

      <div class="tbl"><table>
        <thead><tr><th>Question</th><th>Pull CDN</th><th>Push CDN</th><th>Hybrid</th></tr></thead>
        <tbody>
          <tr><td><b>Who places the file?</b></td><td>The first request</td><td>You, ahead of time</td><td>Push the predictable part, pull the rest</td></tr>
          <tr><td><b>First request</b></td><td class="t-bad">Slow: goes to origin</td><td class="t-good">Fast: already there</td><td>Fast for pushed files</td></tr>
          <tr><td><b>Origin load shape</b></td><td class="t-meh">Spikes at launches and after purges</td><td class="t-good">Flat; fills at quiet hours</td><td>Flat for pushed files</td></tr>
          <tr><td><b>Surprise demand</b></td><td class="t-good">Adapts on the next request</td><td class="t-bad">Misses until the next fill</td><td>Pull covers the surprise</td></tr>
          <tr><td><b>Storage</b></td><td class="t-good">Holds what is used</td><td class="t-meh">Holds what you predicted</td><td>Reserve part for pushes</td></tr>
          <tr><td><b>Updating a file</b></td><td class="t-meh">Wait for TTL, or purge</td><td>Push a new version</td><td>Use versioned file names</td></tr>
          <tr><td><b>Effort</b></td><td class="t-good">Set cache headers</td><td class="t-meh">Upload pipeline, forecasts</td><td class="t-meh">Both</td></tr>
          <tr><td><b>Good for</b></td><td>Websites, images, APIs, long tail</td><td>Video catalogs, game patches, app updates</td><td>Large media platforms</td></tr>
        </tbody>
      </table></div>

      <div class="callout c-gotcha"><span class="tag">Gotchas</span>
        <ul>
          <li><b>The cold-start crush.</b> In pull, a launch, a purge or a new edge starts empty. Every edge misses the same new files at the same minute and they all call the origin together.</li>
          <li><b>Forecasts miss surprises.</b> In push, a file that suddenly goes viral is not at the edge. Every request for it goes to the origin until the next fill.</li>
          <li><b>Wrong forecasts waste space.</b> Each pushed file that nobody watches takes a slot that a popular file could use.</li>
          <li><b>Stale copies.</b> In pull, an edge serves the old file until its TTL ends. Give changed files new names (for example <code>app.3f9c.js</code>) instead of overwriting them.</li>
        </ul></div>
    </section>

    <section id="lab">
      <div class="intro">
        <div class="eyebrow">Interactive lab</div>
        <h2>Run one day of a video platform</h2>
        <p><b>Try this:</b> get through a big premiere and a surprise viral hit without overloading the origin.</p>
        <p class="hint">A streaming app serves 5,000 video files from one origin to edges in 4 regions. Demand in each region peaks around 21:00 local time. Both lanes get exactly the same requests. The pull lane fetches on a miss and drops the least recently used file when full. The push lane fills each edge at 04:00 local time with the files its forecast ranks highest; a miss is served from the origin. The origin can serve {{ CAP }} files per minute before it slows down. One day runs in about 72 seconds.</p>
      </div>
      <div class="bench">
        <div class="controls">
          <div class="ctl"><span class="lbl">Today's events</span>
            <div class="seg" role="group" aria-label="Scenario">
              <button type="button" :aria-pressed="cfg.scn === 'normal'" @click="cfg.scn = 'normal'">Normal</button>
              <button type="button" :aria-pressed="cfg.scn === 'premiere'" @click="cfg.scn = 'premiere'">Premiere</button>
              <button type="button" :aria-pressed="cfg.scn === 'viral'" @click="cfg.scn = 'viral'">Surprise hit</button>
            </div><small>{{ SCN_NOTE[cfg.scn] }}</small></div>
          <div class="ctl"><label for="cdn-store">Edge storage <output>{{ cfg.store }}% of files</output></label><input id="cdn-store" v-model.number="cfg.store" type="range" min="5" max="40" step="1"><small>How many files each edge can hold.</small></div>
          <div class="ctl"><label for="cdn-acc">Push forecast accuracy <output>{{ cfg.acc }}%</output></label><input id="cdn-acc" v-model.number="cfg.acc" type="range" min="30" max="100" step="5"><small>How well the push lane ranks tomorrow's popular files. The premiere date is always known.</small></div>
          <div class="ctl"><span class="lbl">Origin shield (pull lane)</span>
            <div class="seg" role="group" aria-label="Origin shield">
              <button type="button" :aria-pressed="!cfg.shield" @click="cfg.shield = false">Off</button>
              <button type="button" :aria-pressed="cfg.shield" @click="cfg.shield = true">On</button>
            </div><small>A shared middle cache. Only it asks the origin.</small></div>
          <div class="ctl"><span class="lbl">Speed</span>
            <div class="seg" role="group" aria-label="Speed">
              <button type="button" :aria-pressed="speed === 1" @click="speed = 1">1×</button>
              <button type="button" :aria-pressed="speed === 4" @click="speed = 4">4×</button>
            </div><small>Changing a setting above restarts the day.</small></div>
          <div class="btns">
            <button type="button" class="lbtn primary" @click="togglePlay">{{ dayDone ? 'Replay day' : running ? 'Pause' : 'Play' }}</button>
            <button v-if="cfg.scn !== 'normal'" type="button" class="lbtn" @click="jumpToEvent">Jump to {{ cfg.scn === 'premiere' ? '19:45' : '13:45' }}</button>
            <button type="button" class="lbtn" @click="resetAll">Reset</button>
          </div>
        </div>
        <div class="scope">
          <div class="scope-head">
            <div class="legend">
              <span><i class="dot" style="background:var(--bad)"></i>edge miss, fetched from origin</span>
              <span><i class="dot" style="background:var(--spark)"></i>served by shield</span>
              <span><i class="dot" style="background:var(--c-5)"></i>push fill (quiet hours)</span>
            </div>
            <span class="clock">{{ clockText }} UTC · <b :class="dayDone ? 't-good' : ''">{{ dayDone ? 'day complete' : eventText }}</b></span>
          </div>

          <div class="cdn-regions" role="list" aria-label="Regions, local time and demand">
            <div v-for="(r, i) in REGIONS" :key="r.name" class="cdn-reg" role="listitem">
              <span class="nm">{{ r.name }}</span>
              <span class="tz">UTC{{ r.label }} · {{ regionView[i]!.local }}</span>
              <span class="bar" :aria-label="'Demand ' + regionView[i]!.demand + '%'"><i :style="{ width: regionView[i]!.demand + '%' }"></i></span>
              <span class="tags"><em v-if="regionView[i]!.peak" class="tg pk">peak</em><em v-if="regionView[i]!.fill" class="tg fl">push fill</em></span>
            </div>
          </div>

          <div class="cdn-lanes">
            <div v-for="(l, i) in LANES" :key="l.id" class="cdn-lane">
              <div class="cdn-lane-head"><h3><i class="sq" :style="{ background: 'var(' + l.color + ')' }"></i>{{ l.name }}{{ i === 0 && cfg.shield ? ' + shield' : '' }}</h3><span :class="['pill', views[i]!.pill.cls]">{{ views[i]!.pill.text }}</span></div>
              <canvas :ref="el => setCv(el, i)" role="img" :aria-label="'Origin, edges and file transfers for ' + l.name"></canvas>
              <div class="cdn-edges" aria-label="Edge hit ratio per region, last 10 minutes">
                <span v-for="(r, k) in REGIONS" :key="k"><small>{{ r.short }}</small><b>{{ views[i]!.edge[k] }}</b></span>
              </div>
              <div class="stats">
                <div class="stat"><span class="v">{{ views[i]!.hit }}</span><span class="k">Edge hit ratio (last hour)</span></div>
                <div :class="['stat', { alert: views[i]!.loadBad }]"><span class="v">{{ views[i]!.load }}</span><span class="k">Origin load now</span></div>
                <div :class="['stat', { alert: views[i]!.p95Bad }]"><span class="v">{{ views[i]!.p95 }}</span><span class="k">P95 start time (last hour)</span></div>
                <div :class="['stat', { alert: views[i]!.overBad }]"><span class="v">{{ views[i]!.over }}</span><span class="k">Minutes origin overloaded</span></div>
              </div>
              <p class="cdn-line">Busiest minute today: <b>{{ views[i]!.peakLoad }}</b> of origin capacity{{ i === 1 ? ' · Files copied in quiet-hour fills (since last night): ' : '' }}<b v-if="i === 1">{{ views[i]!.fills }}</b></p>
            </div>
          </div>

          <div class="chart">
            <h3>Origin load: files fetched per minute, 00:00 to 24:00 UTC</h3>
            <div class="legend">
              <span v-for="(l, i) in LANES" :key="l.id"><svg width="26" height="8" aria-hidden="true"><line x1="0" y1="4" x2="26" y2="4" :stroke="'var(' + l.color + ')'" stroke-width="3" :stroke-dasharray="DASH[i]" /></svg>{{ l.name }}</span>
              <span><svg width="26" height="8" aria-hidden="true"><line x1="0" y1="4" x2="26" y2="4" stroke="var(--bad)" stroke-width="2" stroke-dasharray="2 3" /></svg>origin capacity ({{ CAP }}/min)</span>
              <span><i class="tri"></i>push fill</span>
            </div>
            <canvas ref="cvChart" role="img" aria-label="Line chart of origin fetches per minute for both lanes over one day, with the origin capacity line"></canvas>
          </div>

          <div class="try">
            <h3>Try this</h3>
            <ol>
              <li>Pick <b>Premiere</b> (400 new files go live everywhere at 20:00 UTC, Europe's evening peak) and press <b>Jump to 19:45</b>. At 20:00 the pull lane's origin line shoots past capacity: four edges that have never seen these files all fetch them from the origin in the same few minutes, and the first viewers of each file wait for that trip. The push lane's origin load <b>drops</b>, because those files were copied in at night.</li>
              <li>Now pick <b>Surprise hit</b>: an old series goes viral at 14:00 UTC. The pull lane has a short bump and adapts. The push lane's forecast did not see it coming, so every request for it goes to the origin, which stays overloaded until fills come round (East Asia at 20:00 UTC, South Asia at 22:30). Turn the <b>Origin shield</b> on and replay: the pull lane's origin load roughly halves.</li>
              <li>Back on <b>Normal</b>, drag <b>Push forecast accuracy</b> down to 40%. The push lane stores the wrong files, and its hit ratio falls well below the pull lane's. Then try <b>Edge storage</b> at 5%: both lanes miss more, and the origin overloads at Europe's evening peak.</li>
            </ol>
          </div>
        </div>
      </div>
    </section>

    <section id="solve">
      <div class="eyebrow">Solve it</div>
      <h2>Update day for a mobile game</h2>
      <div class="scenario">
        <p><b>Scenario.</b> A mobile game with players in East Asia, South Asia, Europe, Africa and the Americas ships a <b>1.5 GB update</b> at 2027-01-15 09:00 UTC. Players must update before they can play. Many are on slow or unreliable mobile networks.</p>
        <p>The game also serves millions of player profile pictures (mostly viewed rarely) and an in-game event banner that changes every hour. Last update day, the origin storage was overloaded for 40 minutes after release, and some regions saw download failures.</p>
        <p><b>Decide what to push, what to pull, and how to keep the origin calm on release day.</b></p>
      </div>
      <details><summary>Hint 1: sort the content by how predictable it is</summary><div class="dbody"><p>You know the exact update files and the exact release time weeks ahead. You do not know which profile pictures will be viewed tomorrow.</p></div></details>
      <details><summary>Hint 2: when can the copying happen?</summary><div class="dbody"><p>09:00 UTC is evening in East Asia and morning in Europe. Each region has its own quiet hours. Can the files be at the edges before the release, even if players cannot download them yet?</p></div></details>
      <details><summary>Hint 3: what does an update look like on a weak network?</summary><div class="dbody"><p>A 1.5 GB download that restarts from zero after each dropped connection is a retry storm against your edges, and, on a miss, against your origin.</p></div></details>
      <details class="answer"><summary>Reveal the model answer</summary><div class="dbody">
        <ul>
          <li><b>Push the update.</b> Upload the update files to every region's edges in each region's quiet hours during the days before release. Keep them hidden behind an access check until 09:00 UTC, then only flip the manifest (the small file listing what to download).</li>
          <li><b>Version every file.</b> Put a content hash in each file name. A new version is a new file, so no purge and no stale copies are needed. Keep the old version until most players have moved.</li>
          <li><b>Make downloads resumable.</b> Split the update into chunks of a few MB and support range requests, so a dropped connection resumes instead of restarting. Offer a delta (only changed bytes) to players on recent versions.</li>
          <li><b>Pull the long tail.</b> Profile pictures go through a pull CDN with long TTLs, versioned URLs and an origin shield, so one shield fetch serves many edges.</li>
          <li><b>Short TTL for the banner.</b> Pull it with a TTL of a few minutes, or push each new banner ahead of its hour. Either way, collapse many concurrent misses for the same file into one origin fetch.</li>
          <li><b>Stagger the release.</b> Let players start downloads over a window, add jitter to client retries, and cap origin fetch concurrency so a mistake hits the shield, not the origin.</li>
          <li><b>Proof.</b> Before release, check the edge fill status per region (for example "99.9% of chunks present"). During release, watch origin load, edge hit ratio per region and download failure rate per network type.</li>
        </ul></div></details>
    </section>

    <section>
      <div class="eyebrow">In practice</div>
      <h2>Where this lives in real systems</h2>
      <div class="prac">
        <div class="prow"><b>Pull CDN</b><p>The default for websites and APIs. You point it at your origin and control it with cache headers such as max-age (the TTL). Correct headers matter more than any setting in the CDN console.</p></div>
        <div class="prow"><b>Tiered cache / origin shield</b><p>A middle cache layer between edges and origin. It turns many edge misses into one origin fetch and is usually the cheapest fix for origin overload in a pull setup.</p></div>
        <div class="prow"><b>Push / storage zones</b><p>Some CDNs let you upload files into CDN storage that is replicated to edges. Large video and game platforms often run their own push systems with forecasts and nightly fills.</p></div>
        <div class="prow"><b>Prefetch and warming</b><p>A middle ground: keep a pull CDN, but request the launch files through each region's edges before the launch so they are cached in advance.</p></div>
        <div class="prow"><b>Purge and versioning</b><p>Purge APIs remove a file from all edges, but each purge creates a cold start. Versioned file names avoid purges for static files.</p></div>
        <div class="prow"><b>Request collapsing</b><p>When many users miss on the same file at once, the edge sends one fetch and makes the others wait for it. Check that your CDN or proxy does this, especially for large files.</p></div>
      </div>
    </section>

    <section>
      <div class="eyebrow">Recap</div>
      <div class="recap">
        <h2>Remember this</h2>
        <ul>
          <li><b>Pull lets users decide what is cached; push lets you decide in advance.</b></li>
          <li>Pull is cheap and adapts, but launches, purges and new edges cause cold-start spikes at the origin. An origin shield softens them.</li>
          <li>Push makes launches calm and moves data at quiet hours, but only as well as your forecast. Netflix copies each file once per continent, off-peak.</li>
          <li>Mix them: push the predictable big files, pull the long tail and the surprises, and version file names.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">Sources</div>
      <h2>Read the originals</h2>
      <ol class="sources">
        <li><a href="https://about.netflix.com/en/news/how-netflix-works-with-isps-around-the-globe-to-deliver-a-great-viewing-experience" target="_blank" rel="noopener">How Netflix works with ISPs around the globe to deliver a great viewing experience</a>: Netflix, Ken Florance, 2016-03-17 (100% of video traffic, 125 million hours per day, 190 countries, close to 1,000 locations, close to 90% direct, off-peak copying once per continent)</li>
        <li><a href="https://openconnect.netflix.com/Open-Connect-Overview.pdf" target="_blank" rel="noopener">Open Connect Overview</a>: Netflix (proactive, directed caching; fills in configurable non-peak time windows; nightly fill; "several orders of magnitude")</li>
        <li><a href="https://blog.cloudflare.com/orpheus/" target="_blank" rel="noopener">Improving Origin Performance for Everyone with Orpheus and Tiered Cache</a>: Cloudflare, 2021-09-14 (lower and upper tiers; only the upper tier asks the origin; 60% or greater reduction in cache miss rate)</li>
      </ol>
      <p class="hint">The simulator is a teaching model with made-up traffic, not a replay of any company's data.</p>
    </section>
  </div>
</template>

<script setup lang="ts">
// Pull vs push CDN lab. One shared stream of video-file requests from 4 regions hits two lanes.
// Pull lane: each edge is an LRU cache that fetches on a miss (optionally through a shared origin shield).
// Push lane: each edge holds exactly the files a noisy forecast ranks highest, refilled at 04:00 local time;
// a miss is served from the origin and not stored. Time runs in simulated minutes over one UTC day.
type Scn = 'normal' | 'premiere' | 'viral'
const N = 5000, NEW = 400, PREM0 = N, VIRAL0 = 2500, PREMIERE_AT = 1200, VIRAL_AT = 840, DAY = 1440
const PEAK_RPM = 220, CAP = 200, SAMP = 40, MIN_PER_SEC = 20, FLY = 900
const REGIONS = [
  { name: 'East Asia', short: 'E. Asia', off: 8, label: '+8', rtt: 190 },
  { name: 'South Asia', short: 'S. Asia', off: 5.5, label: '+5:30', rtt: 130 },
  { name: 'Europe & Africa', short: 'Eur./Afr.', off: 1, label: '+1', rtt: 30 },
  { name: 'Americas', short: 'Americas', off: -5, label: '−5', rtt: 110 },
]
const LANES = [
  { id: 'pull', name: 'Pull CDN', color: '--c-2' },
  { id: 'push', name: 'Push CDN', color: '--c-1' },
]
const DASH = ['6 3', '']
const SCN_NOTE: Record<Scn, string> = {
  normal: 'Ordinary demand from the catalog.',
  premiere: '400 new files go live everywhere at 20:00 UTC. Scheduled, so the push forecast knows.',
  viral: 'An old series suddenly takes 40% of views at 14:00 UTC. Nobody predicted it.',
}
const cfg = reactive({ scn: 'premiere' as Scn, store: 20, acc: 80, shield: false })
const speed = ref(1)
const running = ref(true)
const dayDone = ref(false)
const simMin = ref(0)

function mulberry(s: number) {
  return () => { s = (s + 0x6D2B79F5) | 0; let t = Math.imul(s ^ (s >>> 15), 1 | s); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296 }
}
// Zipf-like popularity over the catalog (rank 0 is the most popular file).
const W = new Float64Array(N), CDF = new Float64Array(N)
{ let s = 0; for (let i = 0; i < N; i++) { W[i] = 1 / (i + 1); s += W[i]! } let a = 0; for (let i = 0; i < N; i++) { W[i] = W[i]! / s; a += W[i]!; CDF[i] = a } }
function pickCatalog(r: number) { let lo = 0, hi = N - 1; while (lo < hi) { const m = (lo + hi) >> 1; if (CDF[m]! < r) lo = m + 1; else hi = m } return lo }
const localHour = (m: number, off: number) => (((m / 60 + off) % 24) + 24) % 24
function demand(h: number) { let d = Math.abs(h - 21); d = Math.min(d, 24 - d); return 0.15 + 0.85 * Math.exp(-d * d / 18) }
const isPeak = (h: number) => h >= 18
const premiereShare = (m: number) => 0.4 + 0.3 * Math.exp(-(m - PREMIERE_AT) / 90)
const fillMinute = (off: number) => Math.round(((4 - off + 24) % 24) * 60)
const FILL_AT = REGIONS.map(r => fillMinute(r.off))

class LRU {
  m = new Map<number, 1>()
  constructor(public cap: number) {}
  has(k: number) { if (!this.m.has(k)) return false; this.m.delete(k); this.m.set(k, 1); return true }
  add(k: number) { this.m.set(k, 1); if (this.m.size > this.cap) this.m.delete(this.m.keys().next().value!) }
}
interface Part { r: number, t0: number, kind: 0 | 1 | 2 } // 0 origin fetch, 1 shield hit, 2 push fill
class Lane {
  origin = new Int32Array(DAY); req = new Int32Array(DAY); hit = new Int32Array(DAY)
  rReq = new Int32Array(DAY * 4); rHit = new Int32Array(DAY * 4)
  lat = new Float32Array(DAY * SAMP); latN = new Uint8Array(DAY)
  peakMv = 0; fills = 0; over = 0
  parts: Part[] = []
  edges: LRU[] = []; shield: LRU | null = null; sets: Set<number>[] = []
  constructor(public kind: 'pull' | 'push') {}
}

let rnd = mulberry(11)
let noise = new Float64Array(0)
let lanes: Lane[] = []
let cap = 0, mDone = 0, nowMs = 0, live = true
function gauss() { const u = rnd() || 1e-9, v = rnd(); return Math.sqrt(-2 * Math.log(u)) * Math.cos(2 * Math.PI * v) }
function forecast(m: number) {
  const sigma = (1 - cfg.acc / 100) * 4, ids: number[] = [], sc: number[] = []
  const viralKnown = cfg.scn === 'viral' && m >= VIRAL_AT + 60
  for (let i = 0; i < N; i++) {
    const p = viralKnown && i >= VIRAL0 && i < VIRAL0 + NEW ? 0.4 / NEW : W[i]!
    ids.push(i); sc.push(Math.log(p) + noise[i]! * sigma)
  }
  if (cfg.scn === 'premiere') for (let k = 0; k < NEW; k++) { ids.push(PREM0 + k); sc.push(Math.log(0.5 / NEW)) }
  const order = ids.map((_, j) => j).sort((a, b) => sc[b]! - sc[a]!)
  return new Set(order.slice(0, cap).map(j => ids[j]!))
}
function setup() {
  rnd = mulberry(11)
  cap = Math.round(N * cfg.store / 100)
  noise = new Float64Array(N); for (let i = 0; i < N; i++) noise[i] = gauss()
  const pull = new Lane('pull'), push = new Lane('push')
  pull.edges = REGIONS.map(() => { const l = new LRU(cap); for (let i = cap - 1; i >= 0; i--) l.add(i); return l })
  if (cfg.shield) { const sc = Math.min(N, cap * 2); pull.shield = new LRU(sc); for (let i = sc - 1; i >= 0; i--) pull.shield.add(i) }
  const first = forecast(0)
  push.sets = REGIONS.map(() => new Set(first))
  if (cfg.scn === 'premiere') push.fills = NEW * REGIONS.length // last night's fill of the premiere files
  lanes = [pull, push]; mDone = 0; simMin.value = 0; dayDone.value = false
}

const reqR: number[] = [], reqI: number[] = []
function stepMinute(m: number) {
  // push fills at 04:00 local
  const push = lanes[1]!, pull = lanes[0]!
  REGIONS.forEach((_, ri) => {
    if (FILL_AT[ri] === m) {
      const nw = forecast(m); let c = 0
      for (const x of nw) if (!push.sets[ri]!.has(x)) c++
      push.sets[ri] = nw; push.fills += c
      if (live) for (let k = 0; k < Math.min(14, 2 + c / 10); k++) push.parts.push({ r: ri, t0: nowMs + k * 40, kind: 2 })
    }
  })
  reqR.length = 0; reqI.length = 0
  REGIONS.forEach((r, ri) => {
    const lam = PEAK_RPM * demand(localHour(m, r.off))
    const n = Math.max(0, Math.round(lam + Math.sqrt(lam) * gauss()))
    for (let q = 0; q < n; q++) {
      const r1 = rnd(); let it: number
      if (cfg.scn === 'premiere' && m >= PREMIERE_AT && r1 < premiereShare(m)) it = PREM0 + Math.floor(rnd() * NEW)
      else if (cfg.scn === 'viral' && m >= VIRAL_AT && r1 < 0.4) it = VIRAL0 + Math.floor(rnd() * NEW)
      else it = pickCatalog(rnd())
      reqR.push(ri); reqI.push(it)
    }
  })
  const n = reqR.length, every = Math.max(1, Math.ceil(n / SAMP))
  for (const l of lanes) {
    const out = new Uint8Array(n) // 0 hit, 1 shield, 2 origin
    let org = 0
    for (let q = 0; q < n; q++) {
      const ri = reqR[q]!, it = reqI[q]!
      let o = 0
      if (l.kind === 'pull') {
        if (!l.edges[ri]!.has(it)) {
          o = 2
          if (l.shield) { if (l.shield.has(it)) o = 1; else l.shield.add(it) }
          l.edges[ri]!.add(it)
        }
      } else if (!l.sets[ri]!.has(it)) o = 2
      out[q] = o
      l.rReq[m * 4 + ri]!++
      if (o === 0) l.rHit[m * 4 + ri]!++
      if (o === 2) { org++; if (isPeak(localHour(m, REGIONS[ri]!.off))) l.peakMv++ }
      if (live && o > 0 && rnd() < 0.05 && l.parts.length < 220) l.parts.push({ r: ri, t0: nowMs + rnd() * 50, kind: o === 2 ? 0 : 1 })
    }
    l.origin[m] = org; l.req[m] = n; l.hit[m] = n - out.reduce((a, b) => a + (b ? 1 : 0), 0)
    if (org > CAP) l.over++
    const ratio = org / CAP, pen = ratio > 1 ? Math.min(6000, (ratio - 1) * 3000) : ratio > 0.85 ? (ratio - 0.85) * 400 : 0
    let s = 0
    for (let q = 0; q < n && s < SAMP; q += every) {
      const o = out[q]!, rtt = REGIONS[reqR[q]!]!.rtt
      const base = 20 + rnd() * 15
      l.lat[m * SAMP + s++] = o === 0 ? base : o === 1 ? base + 2 * rtt + 60 : base + 2 * rtt + 80 + pen
    }
    l.latN[m] = s
  }
}

// ---- views
const fmt = (ms: number) => (ms < 1000 ? Math.round(ms) + ' ms' : (ms / 1000).toFixed(1) + ' s')
const pad = (x: number) => String(Math.floor(x)).padStart(2, '0')
const hhmm = (min: number) => pad((min / 60) % 24) + ':' + pad(min % 60)
interface View { hit: string, load: string, p95: string, over: string, peakLoad: string, peakMv: string, fills: string, edge: string[], loadBad: boolean, p95Bad: boolean, overBad: boolean, pill: { text: string, cls: string } }
const blank = (): View => ({ hit: '–', load: '–', p95: '–', over: '0', peakLoad: '–', peakMv: '0', fills: '0', edge: REGIONS.map(() => '–'), loadBad: false, p95Bad: false, overBad: false, pill: { text: 'healthy', cls: 'ok' } })
const views = reactive<View[]>(LANES.map(blank))
const regionView = reactive(REGIONS.map(() => ({ local: '00:00', demand: 0, peak: false, fill: false })))
const clockText = computed(() => hhmm(Math.min(DAY - 1, Math.floor(simMin.value))))
const eventText = computed(() => {
  const m = simMin.value
  if (cfg.scn === 'premiere') return m < PREMIERE_AT ? 'premiere at 20:00' : 'premiere live'
  if (cfg.scn === 'viral') return m < VIRAL_AT ? 'nothing unusual yet' : 'viral hit under way'
  return 'normal day'
})
function laneView(l: Lane, m: number): View {
  const lo = Math.max(0, m - 59)
  let req = 0, hit = 0; const lats: number[] = []
  for (let k = lo; k <= m; k++) { req += l.req[k]!; hit += l.hit[k]!; for (let s = 0; s < l.latN[k]!; s++) lats.push(l.lat[k * SAMP + s]!) }
  lats.sort((a, b) => a - b)
  const p95 = lats.length ? lats[Math.min(lats.length - 1, Math.floor(lats.length * 0.95))]! : 0
  let load = 0; const l3 = Math.max(0, m - 2); for (let k = l3; k <= m; k++) load += l.origin[k]!; load /= (m - l3 + 1)
  let mx = 0; for (let k = 0; k <= m; k++) mx = Math.max(mx, l.origin[k]!)
  const edge = REGIONS.map((_, ri) => { let a = 0, b = 0; for (let k = Math.max(0, m - 9); k <= m; k++) { a += l.rReq[k * 4 + ri]!; b += l.rHit[k * 4 + ri]! } return a ? Math.round(b / a * 100) + '%' : '–' })
  const lr = load / CAP
  return {
    hit: req ? (hit / req * 100).toFixed(0) + '%' : '–', load: Math.round(load) + '/min · ' + Math.round(lr * 100) + '%', p95: lats.length ? fmt(p95) : '–',
    over: String(l.over), peakLoad: Math.round(mx / CAP * 100) + '%', peakMv: l.peakMv.toLocaleString('en-US'), fills: l.fills.toLocaleString('en-US'), edge,
    loadBad: lr > 1, p95Bad: p95 > 1000, overBad: l.over > 0,
    pill: lr > 1 ? { text: 'origin overloaded', cls: 'bad' } : lr > 0.85 ? { text: 'origin busy', cls: 'warn' } : { text: 'healthy', cls: 'ok' },
  }
}
function refreshViews() {
  const m = Math.max(0, mDone - 1)
  lanes.forEach((l, i) => { views[i] = laneView(l, m) })
  REGIONS.forEach((r, i) => {
    const h = localHour(simMin.value, r.off)
    const v = regionView[i]!
    v.local = pad(h) + ':' + pad((h % 1) * 60); v.demand = Math.round(demand(h) * 100); v.peak = isPeak(h)
    v.fill = simMin.value >= FILL_AT[i]! - 30 && simMin.value < FILL_AT[i]! + 30
  })
}
function advanceTo(target: number) {
  target = Math.min(DAY, target)
  while (mDone < target) stepMinute(mDone++)
  simMin.value = target
  if (mDone >= DAY) { dayDone.value = true; running.value = false }
}
function resetAll() { setup(); LANES.forEach((_, i) => { views[i] = blank() }); refreshViews() }
function togglePlay() { if (dayDone.value) { resetAll(); running.value = true; return } running.value = !running.value }
function jumpToEvent() {
  const at = cfg.scn === 'premiere' ? PREMIERE_AT - 15 : VIRAL_AT - 15
  if (mDone > at) setup()
  live = false; advanceTo(at); live = true
  for (const l of lanes) l.parts.length = 0
  running.value = true; refreshViews()
}
watch(() => [cfg.scn, cfg.store, cfg.acc, cfg.shield], () => { resetAll(); running.value = true })
setup(); refreshViews()

// ---- drawing
const cvs: (HTMLCanvasElement | null)[] = []
function setCv(el: unknown, i: number) { cvs[i] = (el as HTMLCanvasElement) || null }
const cvChart = ref<HTMLCanvasElement>()
interface Cols { ink: string, muted: string, line: string, sunk: string, surface: string, ok: string, bad: string, spark: string, fill: string, lane: string[], fm: string }
let cols: Cols = { ink: '#111', muted: '#666', line: '#ccc', sunk: '#eee', surface: '#fff', ok: '#2a7', bad: '#c33', spark: '#d80', fill: '#0e8f8a', lane: ['#d97706', '#4f46e5'], fm: 'monospace' }
function readColors() {
  const cs = getComputedStyle(document.documentElement), g = (n: string) => cs.getPropertyValue(n).trim()
  cols = { ink: g('--ink'), muted: g('--muted'), line: g('--line'), sunk: g('--sunk'), surface: g('--surface'), ok: g('--ok'), bad: g('--bad'), spark: g('--spark'), fill: g('--c-5'), lane: LANES.map(l => g(l.color)), fm: g('--f-mono') || 'monospace' }
}
function fit(cv: HTMLCanvasElement) {
  const dpr = window.devicePixelRatio || 1, w = cv.clientWidth, h = cv.clientHeight
  if (!w || !h) return null
  if (cv.width !== Math.round(w * dpr) || cv.height !== Math.round(h * dpr)) { cv.width = Math.round(w * dpr); cv.height = Math.round(h * dpr) }
  const ctx = cv.getContext('2d')!
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0); ctx.clearRect(0, 0, w, h)
  return { ctx, w, h }
}
function rrect(ctx: CanvasRenderingContext2D, x: number, y: number, w: number, h: number, r: number) { ctx.beginPath(); ctx.roundRect(x, y, w, h, r) }
function drawLane(i: number) {
  const cv = cvs[i], l = lanes[i]; if (!cv || !l) return
  const f = fit(cv); if (!f) return
  const { ctx, w, h } = f, c = cols
  const ox = w / 2, oy = 22, sy = 70, ey = h - 24, useShield = !!l.shield
  const ex = (k: number) => (k + 0.5) * w / 4
  const m = Math.max(0, mDone - 1)
  let load = 0; for (let k = Math.max(0, m - 2); k <= m; k++) load += l.origin[k]!; load /= Math.min(3, m + 1)
  const lr = load / CAP
  ctx.strokeStyle = c.line; ctx.lineWidth = 1.5
  for (let k = 0; k < 4; k++) { ctx.beginPath(); ctx.moveTo(ex(k), ey - 14); ctx.lineTo(ox, useShield ? sy + 12 : oy + 13); ctx.stroke() }
  if (useShield) { ctx.beginPath(); ctx.moveTo(ox, sy - 12); ctx.lineTo(ox, oy + 13); ctx.stroke() }
  // particles
  const keep: Part[] = []
  for (const p of l.parts) {
    const a = (nowMs - p.t0) / FLY
    if (a < 0) { keep.push(p); continue }
    if (a >= 1) continue
    keep.push(p)
    // path: edge -> (shield) -> origin; fetches go up and come back, push fills come down
    const pts: [number, number][] = [[ex(p.r), ey - 14]]
    if (useShield) pts.push([ox, sy + 12])
    if (p.kind !== 1) { if (useShield) pts.push([ox, sy - 12]); pts.push([ox, oy + 13]) }
    const u = p.kind === 2 ? 1 - a : a < 0.5 ? a * 2 : (1 - a) * 2
    const seg = u * (pts.length - 1), si = Math.min(pts.length - 2, Math.floor(seg)), fr = seg - si
    const pa = pts[si]!, pb = pts[si + 1]!
    const x = pa[0] + (pb[0] - pa[0]) * fr, y = pa[1] + (pb[1] - pa[1]) * fr
    ctx.fillStyle = p.kind === 0 ? c.bad : p.kind === 1 ? c.spark : c.fill
    ctx.beginPath(); ctx.arc(x, y, 3.5, 0, Math.PI * 2); ctx.fill()
  }
  l.parts = keep
  // origin
  ctx.fillStyle = lr > 1 ? c.bad : lr > 0.85 ? c.spark : c.surface
  rrect(ctx, ox - 50, oy - 13, 100, 26, 6); ctx.fill(); ctx.strokeStyle = c.ink; ctx.lineWidth = 1.5; ctx.stroke()
  ctx.fillStyle = lr > 0.85 ? c.surface : c.ink; ctx.font = `600 14px ${c.fm}`; ctx.textAlign = 'center'; ctx.textBaseline = 'middle'
  ctx.fillText('origin', ox, oy + 1)
  if (useShield) {
    ctx.fillStyle = c.surface; rrect(ctx, ox - 44, sy - 12, 88, 24, 6); ctx.fill(); ctx.strokeStyle = c.spark; ctx.lineWidth = 2; ctx.stroke()
    ctx.fillStyle = c.ink; ctx.fillText('shield', ox, sy + 1)
  }
  // edges: box with a bar showing hit ratio over the last 10 minutes
  for (let k = 0; k < 4; k++) {
    let a = 0, b = 0; for (let q = Math.max(0, m - 9); q <= m; q++) { a += l.rReq[q * 4 + k]!; b += l.rHit[q * 4 + k]! }
    const hr = a ? b / a : 0, bw = Math.min(96, w / 4 - 14), x = ex(k) - bw / 2
    ctx.fillStyle = c.sunk; rrect(ctx, x, ey - 14, bw, 28, 5); ctx.fill(); ctx.strokeStyle = c.line; ctx.lineWidth = 1; ctx.stroke()
    ctx.fillStyle = c.ok; rrect(ctx, x + 2, ey - 12, Math.max(0, (bw - 4) * hr), 24, 4); ctx.fill()
  }
}
function drawChart() {
  const cv = cvChart.value; if (!cv) return
  const f = fit(cv); if (!f) return
  const { ctx, w, h } = f, c = cols
  const left = 44, right = 10, top = 10, bottom = 24, pw = w - left - right, ph = h - top - bottom
  let mx = CAP * 1.25; for (const l of lanes) for (let k = 0; k < mDone; k++) mx = Math.max(mx, l.origin[k]!)
  const max = Math.ceil(mx / 50) * 50
  const y = (v: number) => top + ph - (v / max) * ph, x = (m: number) => left + pw * (m / DAY)
  ctx.font = `14px ${c.fm}`; ctx.lineWidth = 1
  ctx.textAlign = 'right'; ctx.textBaseline = 'middle'
  for (let g = 0; g <= max; g += max / 4) { ctx.strokeStyle = c.line; ctx.beginPath(); ctx.moveTo(left, y(g)); ctx.lineTo(w - right, y(g)); ctx.stroke(); ctx.fillStyle = c.muted; ctx.fillText(String(Math.round(g)), left - 6, y(g)) }
  ctx.textAlign = 'center'; ctx.textBaseline = 'top'
  const step = pw < 420 ? 6 : 3
  for (let hh = 0; hh <= 24; hh += step) ctx.fillText(pad(hh), x(hh * 60), top + ph + 6)
  // event marker
  const ev = cfg.scn === 'premiere' ? PREMIERE_AT : cfg.scn === 'viral' ? VIRAL_AT : -1
  if (ev > 0) { ctx.strokeStyle = c.muted; ctx.setLineDash([3, 3]); ctx.beginPath(); ctx.moveTo(x(ev), top); ctx.lineTo(x(ev), top + ph); ctx.stroke(); ctx.setLineDash([]) }
  // capacity
  ctx.strokeStyle = c.bad; ctx.lineWidth = 2; ctx.setLineDash([2, 3]); ctx.beginPath(); ctx.moveTo(left, y(CAP)); ctx.lineTo(w - right, y(CAP)); ctx.stroke(); ctx.setLineDash([])
  // fills
  ctx.fillStyle = c.fill
  for (const fm of FILL_AT) { const fx = x(fm); ctx.beginPath(); ctx.moveTo(fx, top + ph); ctx.lineTo(fx - 5, top + ph - 9); ctx.lineTo(fx + 5, top + ph - 9); ctx.closePath(); ctx.fill() }
  lanes.forEach((l, k) => {
    ctx.strokeStyle = c.lane[k]!; ctx.lineWidth = 1.8; ctx.setLineDash(DASH[k]!.split(' ').filter(Boolean).map(Number))
    ctx.beginPath()
    for (let m = 0; m < mDone; m++) { const px = x(m), py = y(l.origin[m]!); if (m) ctx.lineTo(px, py); else ctx.moveTo(px, py) }
    ctx.stroke(); ctx.setLineDash([])
  })
  if (mDone < DAY) { ctx.strokeStyle = c.ink; ctx.lineWidth = 1; ctx.beginPath(); ctx.moveTo(x(simMin.value), top); ctx.lineTo(x(simMin.value), top + ph); ctx.stroke() }
}

let raf = 0, stopped = false, uiAcc = 0, visible = true
let io: IntersectionObserver | undefined, mo: MutationObserver | undefined, mq: MediaQueryList | undefined
onMounted(() => {
  readColors()
  mq = window.matchMedia('(prefers-color-scheme: dark)'); mq.addEventListener('change', readColors)
  mo = new MutationObserver(readColors); mo.observe(document.documentElement, { attributes: true, attributeFilter: ['data-theme'] })
  const root = cvChart.value?.closest('.bench')
  io = new IntersectionObserver(([e]) => { visible = !!e?.isIntersecting })
  if (root) io.observe(root)
  let last = performance.now()
  const frame = (now: number) => {
    if (stopped) return
    const dt = Math.min(100, now - last); last = now; nowMs = now
    if (visible) {
      if (running.value && !dayDone.value) {
        advanceTo(simMin.value + dt / 1000 * MIN_PER_SEC * speed.value)
        uiAcc += dt
        if (uiAcc >= 250 || dayDone.value) { uiAcc = 0; refreshViews() }
      }
      drawLane(0); drawLane(1); drawChart()
    }
    raf = requestAnimationFrame(frame)
  }
  raf = requestAnimationFrame(frame)
})
onBeforeUnmount(() => { stopped = true; cancelAnimationFrame(raf); io?.disconnect(); mo?.disconnect(); mq?.removeEventListener('change', readColors) })
</script>

<style scoped>
.intro { display: flex; flex-direction: column; gap: 12px; }
ul { margin: 0; padding-left: 1.2em; display: grid; gap: 6px; }
.hook { font-family: var(--f-mono); font-size: .95rem; color: var(--muted); border-left: 3px solid var(--signal); padding-left: 12px; }
.tldr { background: var(--surface); border: 1px solid var(--line); border-radius: var(--r-md); padding: 18px 20px; display: flex; flex-direction: column; gap: 8px; }
.tldr .tag, .callout .tag { font-family: var(--f-mono); font-size: .875rem; letter-spacing: .12em; text-transform: uppercase; font-weight: 500; color: var(--signal); }
.story { display: grid; border-left: 2px solid var(--line); margin-left: 6px; }
.beat { position: relative; padding: 0 0 18px 20px; display: flex; flex-direction: column; gap: 4px; }
.beat::before { content: ""; position: absolute; left: -7px; top: 6px; width: 12px; height: 12px; border-radius: 50%; background: var(--surface); border: 2px solid var(--signal); }
.beat .lbl { font-family: var(--f-mono); font-size: .875rem; letter-spacing: .1em; text-transform: uppercase; color: var(--muted); }
.callout { display: flex; flex-direction: column; gap: 6px; }
.callout.c-gotcha { background: color-mix(in srgb, var(--spark) 14%, transparent); }
.callout.c-gotcha .tag { color: var(--spark); }
.callout.c-num { background: color-mix(in srgb, var(--c-4) 14%, transparent); }
.callout.c-num .tag { color: var(--c-4); }
.analogy { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 12px; }
.tile { background: var(--surface); border: 1px solid var(--line); border-radius: var(--r-md); padding: 14px; display: flex; flex-direction: column; gap: 6px; min-width: 0; }
.tile .t { font-family: var(--f-mono); font-size: .875rem; color: var(--muted); }
.tbl { border: 1px solid var(--line); border-radius: var(--r-md); background: var(--surface); }
.tbl table { min-width: 640px; }
.tbl th { background: var(--sunk); }
.tbl tr:last-child td { border-bottom: 0; }
.t-bad { color: var(--bad); font-weight: 600; } .t-good { color: var(--ok); font-weight: 600; } .t-meh { color: var(--spark); font-weight: 600; }
.ctl small { color: var(--muted); font-size: .875rem; line-height: 1.35; }
.btns { flex-wrap: wrap; }
.legend i.dot { width: 11px; height: 11px; border-radius: 50%; display: inline-block; margin-right: 6px; }
.legend i.tri { width: 0; height: 0; border-left: 6px solid transparent; border-right: 6px solid transparent; border-bottom: 10px solid var(--c-5); display: inline-block; margin-right: 6px; }
.legend svg { margin-right: 6px; }
.cdn-lane-head i.sq { width: 14px; height: 14px; border-radius: 3px; display: inline-block; margin-right: 6px; }
.cdn-regions { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 8px; }
@container (max-width: 640px) { .cdn-regions { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
.cdn-reg { border: 1px solid var(--line); border-radius: var(--r-sm); padding: 8px 10px; display: flex; flex-direction: column; gap: 4px; min-width: 0; background: var(--bg); }
.cdn-reg .nm { font-weight: 600; font-size: .9rem; }
.cdn-reg .tz { font-family: var(--f-mono); font-size: .875rem; color: var(--muted); font-variant-numeric: tabular-nums; }
.cdn-reg .bar { height: 6px; background: var(--sunk); border-radius: 3px; overflow: hidden; display: block; }
.cdn-reg .bar i { display: block; height: 100%; background: var(--signal); transition: width .3s; }
.cdn-reg .tags { display: flex; gap: 4px; min-height: 22px; flex-wrap: wrap; }
.tg { font-style: normal; font-family: var(--f-mono); font-size: .875rem; padding: 0 6px; border-radius: 99px; }
.tg.pk { background: color-mix(in srgb, var(--spark) 18%, transparent); color: var(--spark); }
.tg.fl { background: color-mix(in srgb, var(--c-5) 18%, transparent); color: var(--c-5); }
.cdn-lanes { display: grid; grid-template-columns: 1fr; gap: 14px; }
@container (min-width: 1000px) { .cdn-lanes { grid-template-columns: 1fr 1fr; } }
.cdn-lane { border: 1px solid var(--line); border-radius: var(--r-md); padding: 14px; display: flex; flex-direction: column; gap: 10px; min-width: 0; background: var(--bg); }
.cdn-lane-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
.cdn-lane-head h3 { font-size: 1.05rem; display: inline-flex; align-items: center; }
.cdn-lane canvas { height: 130px; }
.cdn-edges { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); text-align: center; gap: 4px; }
.cdn-edges span { display: flex; flex-direction: column; min-width: 0; }
.cdn-edges small { font-size: .875rem; color: var(--muted); overflow-wrap: anywhere; }
.cdn-edges b { font-family: var(--f-mono); font-weight: 500; font-variant-numeric: tabular-nums; }
.cdn-line { font-size: .9rem; color: var(--muted); }
.cdn-line b { color: var(--ink); font-family: var(--f-mono); font-weight: 500; }
.stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; }
@media (max-width: 520px) { .stats { grid-template-columns: repeat(2, 1fr); } }
.stat { background: var(--surface); border: 1px solid var(--line); border-radius: var(--r-sm); padding: 8px 10px; display: flex; flex-direction: column; min-width: 0; }
.stat .v { font-family: var(--f-mono); font-size: 1.05rem; font-weight: 500; font-variant-numeric: tabular-nums; overflow-wrap: anywhere; }
.stat .k { font-size: .875rem; color: var(--muted); line-height: 1.25; }
.stat.alert { border-color: var(--bad); }
.stat.alert .v { color: var(--bad); }
.chart { display: flex; flex-direction: column; gap: 8px; }
.chart canvas { height: 210px; border: 1px solid var(--line); border-radius: var(--r-md); background: var(--surface); }
.try { display: flex; flex-direction: column; gap: 10px; }
.try ol { margin: 0; padding-left: 1.3em; display: grid; gap: 8px; }
details.answer { border-color: var(--signal); }
.prac { display: grid; }
.prow { display: grid; grid-template-columns: 190px 1fr; gap: 12px; padding: 12px 0; border-bottom: 1px solid var(--line); }
.prow:last-child { border-bottom: 0; }
.prow b { font-family: var(--f-mono); font-size: .875rem; color: var(--signal); font-weight: 500; }
@media (max-width: 520px) { .prow { grid-template-columns: 1fr; gap: 2px; } }
.recap { background: var(--ink); color: var(--bg); border-radius: var(--r-md); padding: 22px; display: flex; flex-direction: column; gap: 12px; }
.recap h2 { color: var(--bg); }
</style>
