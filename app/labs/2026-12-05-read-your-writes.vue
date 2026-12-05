<!-- sdl:title: Read-Your-Writes and Replication Lag -->
<!-- sdl:topic: Replication -->
<template>
  <div class="labdoc">
    <header class="hero">
      <div class="eyebrow">System Design Lab · 2026-12-05 · Replication</div>
      <h1>Read-your-writes: why your new post "disappears" after you save it</h1>
      <p class="hook">You post a comment, the page reloads, and the comment is gone. Refresh again and it is back. Nothing was lost. The read simply went to a copy of the database that had not heard about your write yet.</p>
      <div class="tldr">
        <b class="tag">TL;DR</b>
        <p>Big systems send writes to one <b>primary</b> database and spread reads over <b>read replicas</b>, copies that receive changes a little later. That delay is <b>replication lag</b>.</p>
        <p>Most reads do not care about a few hundred milliseconds of lag. The one read that does is <b>a user reading their own write</b>. The fix is to route only those reads carefully: check that the replica has caught up, or send them to the primary.</p>
      </div>
    </header>

    <section>
      <div class="eyebrow">The real-world problem</div>
      <h2>GitHub: the five-second rule</h2>
      <p>GitHub runs relational databases (MySQL, as an example) with one primary and many replicas. Writes go to the primary. The replicas replay its changes <b>asynchronously</b>, a little later, and serve most reads.</p>
      <div class="story">
        <div class="beat"><span class="lbl">The setup</span><p>GitHub "commonly expect[s] sub-second replication lag". But lag is never zero, and a lagging replica means "someone may make a change and then not see it reflected". Reading everything from the primary was not an option: it "does not scale".</p></div>
        <div class="beat"><span class="lbl">The old fix</span><p>A blunt timer. A web or API read went to a replica <b>only if the user's last write was more than five seconds ago</b>. Otherwise it went to the primary, just in case.</p></div>
        <div class="beat"><span class="lbl">What they changed</span><p>They built <b>freno</b>, a small service that constantly measures replication lag. After a write, the app asks freno for the <b>maximum lag across the cluster</b>. If that lag is smaller than the time since the write, every replica already has the change, so the read safely goes to a replica.</p></div>
        <div class="beat"><span class="lbl">What improved</span><p>About <b>30% of the requests that used to go to the primary</b> now go to replicas, with the same guarantee: you still see your own change.</p></div>
      </div>
      <div class="callout c-num"><span class="tag">Real numbers from 2026</span>
        <ul>
          <li><b>incident.io</b> moved all reads to a replica by default. Then <b>0.1% to 0.5%</b> of background jobs failed with "not found": the job started faster than the replica received the row the job was about.</li>
          <li>Their fix: stamp each write with the primary's <b>log position</b> (a counter of how far the change log has gone). A reader first checks that the replica has replayed up to that position. If not, the job waits <b>100 ms</b> and tries again; failures fell to about <b>0.03%</b>.</li>
          <li>For the public API, only about <b>0.01%</b> of requests fail the position check; those few fall back to the primary. Result: <b>more than 60%</b> of read queries go to the replica and primary CPU was <b>cut in half</b>.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">The concept</div>
      <h2>The notice board and the couriers</h2>
      <p>A company has a main notice board at head office and copies of it in three branch offices. Couriers carry every new notice to the branches. Most of the time they arrive within a second; on a busy day, much later.</p>
      <div class="analogy">
        <div class="tile"><span class="t">Everyone reads at head office</span><p>Always up to date, but the corridor at head office is packed. This is "all reads on the primary".</p></div>
        <div class="tile"><span class="t">Read at any branch</span><p>No crowd. But you pin a notice at head office, walk to a branch, and your notice is not there yet.</p></div>
        <div class="tile"><span class="t">Ask before you look</span><p>"Has my notice arrived here?" If yes, read here. If not, wait a moment or go to head office. Only people who just posted need to ask.</p></div>
      </div>
      <ul>
        <li><b>Replication lag</b>: how far behind the primary a replica is, in time or in log position.</li>
        <li><b>Stale read</b>: a read that returns older data than the latest write.</li>
        <li><b>Read-your-writes</b> (also "read-after-write"): a promise that a user always sees their own changes. Other users may still see older data for a moment.</li>
        <li><b>Monotonic reads</b>: a user never sees time go backwards (new data on one refresh, old data on the next).</li>
        <li><b>Log position</b>: a number for "how much of the change log is applied". In PostgreSQL it is the LSN (log sequence number); other databases have similar counters.</li>
      </ul>

      <div class="callout c-key"><span class="tag">Key idea</span>
        <p>You do not need every read to be fresh. You need <b>the reads that follow a user's own write</b> to be fresh. Route those few carefully, and let everything else use any replica.</p></div>

      <div class="tbl"><table>
        <thead><tr><th>Strategy</th><th>Own writes visible?</th><th>Load on primary</th><th>Main risk</th></tr></thead>
        <tbody>
          <tr><td><b>All reads on primary</b></td><td class="t-good">Always</td><td class="t-bad">All of it</td><td>The primary is the bottleneck</td></tr>
          <tr><td><b>Any replica</b><br><small>naive split</small></td><td class="t-bad">Not if you read within the lag</td><td class="t-good">Writes only</td><td>"My post vanished" bugs, failed jobs</td></tr>
          <tr><td><b>Pin to primary for N s</b><br><small>after each write</small></td><td class="t-meh">Only while lag is under N</td><td class="t-meh">Every read in the window</td><td>A lag spike longer than N breaks it silently</td></tr>
          <tr><td><b>Lag check</b><br><small>max lag vs time since write</small></td><td class="t-good">Yes</td><td class="t-meh">Only reads faster than the lag</td><td>Needs a fresh, trusted lag measurement</td></tr>
          <tr><td><b>Log position token</b><br><small>wait or fall back</small></td><td class="t-good">Yes</td><td class="t-good">Rare fallbacks</td><td>Token must travel with the user or job</td></tr>
        </tbody>
      </table></div>

      <div class="callout c-gotcha"><span class="tag">Gotchas</span>
        <ul>
          <li><b>Big batch jobs create big lag.</b> GitHub never changes 100,000 rows at once; it works in small batches of "50 or 100 rows" and slows down when replicas fall behind.</li>
          <li><b>Lag in seconds can lie.</b> incident.io recommends measuring how many bytes of log a replica is behind, not only a time estimate.</li>
          <li><b>The token must follow the user, not the server.</b> If it lives in one server's memory, the next request on another server, another device or a background job does not know about the write.</li>
          <li><b>Load balancers can break monotonic reads.</b> Two refreshes on two replicas with different lag can show new, then old, data. Stick a user to one replica, or remember the highest position they have seen.</li>
        </ul></div>
    </section>

    <section id="lab">
      <div class="intro">
        <div class="eyebrow">Interactive lab</div>
        <h2>Post a photo, then reload your profile</h2>
        <p><b>Try this:</b> get "Stale own reads" to 0% on the right while keeping "Reads on primary" as low as you can, even during a lag spike.</p>
        <p class="hint">A photo app has one primary and {{ REPLICAS }} replicas. Every second, <b>{{ WRITES }} users post a photo</b> and then read their profile {{ FOLLOW.length }} times (after the reload delay, then 1 s, 2.5 s and 5.5 s later). Another <b>{{ BG }} reads per second</b> come from people browsing other profiles; those always go to replicas. Both lanes get the same traffic. The left lane reads from any replica. The right lane uses the strategy you pick.</p>
      </div>
      <div class="bench">
        <div class="controls">
          <div class="ctl"><span class="lbl">Right lane strategy</span>
            <div class="seg" role="group" aria-label="Right lane strategy">
              <button v-for="s in STRATS" :key="s.id" type="button" :aria-pressed="cfg.strat === s.id" @click="cfg.strat = s.id">{{ s.short }}</button>
            </div>
            <small>{{ STRATS.find(s => s.id === cfg.strat)!.help }}</small>
          </div>
          <div class="ctl"><label for="ryw-lag">Typical replica lag <output>{{ fmtMs(cfg.lag) }}</output></label><input id="ryw-lag" v-model.number="cfg.lag" type="range" min="0" max="2000" step="50"><small>Replica 1 runs at 60% of this, replica 3 at 150%, with some noise.</small></div>
          <div class="ctl"><label for="ryw-delay">User reloads after <output>{{ fmtMs(cfg.delay) }}</output></label><input id="ryw-delay" v-model.number="cfg.delay" type="range" min="50" max="3000" step="50"><small>How soon the first profile read comes after the post (±40%).</small></div>
          <div class="btns">
            <button type="button" :class="['lbtn', spike ? '' : 'primary']" :disabled="spike" @click="startSpike">{{ spike ? 'Batch job running… (' + spikeLeft + ' s)' : 'Run a big batch job (' + SPIKE_S + ' s)' }}</button>
          </div>
          <small class="note">A big update on the primary that the replicas replay slowly. Lag grows by about half a second every second, then drains.</small>
          <div class="btns">
            <button type="button" class="lbtn" :aria-pressed="!running" @click="running = !running">{{ running ? 'Pause' : 'Play' }}</button>
            <button type="button" class="lbtn" @click="resetAll">Reset</button>
          </div>
        </div>
        <div class="scope">
          <div class="scope-head">
            <div class="legend">
              <span><b class="shape" style="color: var(--c-2)">▲</b>write (post)</span>
              <span><b class="shape" style="color: var(--c-1)">●</b>own read on a replica</span>
              <span><b class="shape" style="color: var(--c-5)">■</b>own read on the primary</span>
              <span><b class="shape x">×</b>stale: the photo is missing</span>
            </div>
            <span class="clock">t = {{ simSec.toFixed(0) }} s<template v-if="spike"> · <b class="t-meh">batch job</b></template></span>
          </div>
          <div class="ryw-lanes">
            <div v-for="(l, i) in LANES" :key="l.id" class="ryw-lane">
              <div class="ryw-lane-head"><h3><i class="sq" :style="{ background: 'var(' + l.color + ')' }"></i>{{ i === 0 ? l.name : STRATS.find(s => s.id === cfg.strat)!.name }}</h3><span :class="['pill', views[i]!.pill.cls]">{{ views[i]!.pill.text }}</span></div>
              <canvas :ref="el => setCv(el, i)" role="img" :aria-label="(i === 0 ? l.name : 'Right lane') + '. ' + views[i]!.aria"></canvas>
              <div class="stats">
                <div :class="['stat', { alert: views[i]!.staleBad, good: views[i]!.staleGood }]"><span class="v">{{ views[i]!.stale }}</span><span class="k">Stale own reads</span></div>
                <div :class="['stat', { alert: views[i]!.primBad }]"><span class="v">{{ views[i]!.prim }}</span><span class="k">Reads on primary</span></div>
                <div class="stat"><span class="v">{{ views[i]!.primRate }}</span><span class="k">Primary reads / s</span></div>
                <div class="stat"><span class="v">{{ views[i]!.wait }}</span><span class="k">Avg extra wait (own reads)</span></div>
              </div>
            </div>
          </div>
          <div class="chart">
            <h3>Share of own reads that are stale, last 60 s</h3>
            <div class="legend">
              <span v-for="(l, i) in LANES" :key="l.id"><svg width="26" height="8" aria-hidden="true"><line x1="0" y1="4" x2="26" y2="4" :stroke="'var(' + l.color + ')'" stroke-width="3" :stroke-dasharray="DASH[i]" /></svg>{{ i === 0 ? 'Any replica' : 'Right lane' }}</span>
              <span><i class="sq band"></i>batch job</span>
            </div>
            <canvas ref="cvChart" role="img" aria-label="Line chart over time of the share of users' own reads that return stale data in each lane, from 0 to 100 percent."></canvas>
          </div>
          <div class="try">
            <h3>Try this</h3>
            <ol>
              <li>Start with the defaults (lag 300 ms, reload after 200 ms). The left lane shows a <b>large share of stale own reads</b>: users reload faster than the replicas catch up. The right lane (<b>Lag check</b>) shows <b>0%</b>, and only the first, fast reload goes to the primary.</li>
              <li>Switch to <b>Pin 5 s</b>. Still 0% stale, but every own read in the 5-second window hits the primary, so "Reads on primary" jumps. Now press <b>Run a big batch job</b>. Once a replica's lag passes the <b>5 s</b> mark on its meter, Pin 5 s starts serving stale reads. Lag check stays at 0%: it just sends more reads to the primary while the lag is high.</li>
              <li>Switch to <b>Log position</b>. It checks the one replica it picked, waits 100 ms if needed, and only then falls back. It keeps the fewest reads on the primary, at the cost of a small wait. Finally set the reload delay to <b>3 s</b>: with lag well below the delay, even the naive lane is almost always fresh. Lag only hurts when users read faster than it.</li>
            </ol>
          </div>
        </div>
      </div>
    </section>

    <section id="solve">
      <div class="eyebrow">Solve it</div>
      <h2>The moved pickup pin</h2>
      <div class="scenario">
        <p><b>Scenario.</b> A ride-hailing app keeps its primary database in one region and read replicas in three regions, close to riders and drivers. Replicas in the same region usually lag well under a second; far regions lag more, and much more during nightly batch jobs.</p>
        <p>A rider moves the pickup pin on their phone. Three things can go wrong: the rider's app reloads and shows the <b>old pin</b>; the rider opens the trip on a <b>second device</b> and sees the old pin; the <b>driver's app</b>, in another region, gets a push message "pickup changed" and loads the old pin.</p>
        <p><b>Design the read routing so the rider and the driver always see the new pin, without sending all trip reads to the primary.</b></p>
      </div>
      <details><summary>Hint 1: whose write is it?</summary><div class="dbody"><p>Read-your-writes is usually about one user. Here the driver must see the rider's write. What could the push message carry so the driver's read knows what "fresh enough" means?</p></div></details>
      <details><summary>Hint 2: where does the token live?</summary><div class="dbody"><p>A cookie on the phone does not help the second device. A value in one server's memory does not help the next server. What record do both devices and the driver already share?</p></div></details>
      <details><summary>Hint 3: far replicas and batch jobs</summary><div class="dbody"><p>A replica in a far region may be seconds behind. Should a read wait for it, go to another replica, or go to the primary? How long is a user willing to wait?</p></div></details>
      <details class="answer"><summary>Reveal the model answer</summary><div class="dbody">
        <ul>
          <li><b>Stamp the write</b>: when the pin moves, the service records the primary's log position after the commit and stores it on the <b>trip record</b> as "trip version" (and returns it to the rider's app).</li>
          <li><b>Carry it</b>: the push message to the driver includes the trip ID and that position. The rider's second device reads the position from the trip summary it already loads.</li>
          <li><b>Check before reading</b>: a read for that trip goes to the nearest replica and first checks "applied position ≥ trip version". If yes, read there. If not, wait a short, fixed time (for example 100 ms) and check again.</li>
          <li><b>Fall back</b>: still behind? Try a replica in the primary's region, then the primary. Keep a small budget for primary reads and alert if fallbacks grow.</li>
          <li><b>Monotonic reads</b>: each app remembers the highest trip version it has shown and never accepts an older one, so a refresh never moves the pin back.</li>
          <li><b>Keep lag low</b>: batch jobs write in small chunks and pause when replicas fall behind (a lag-aware throttle). Monitoring measures lag in log bytes or position, and removes a replica that falls too far behind from the read pool.</li>
          <li><b>Critical reads</b>: payment status right after paying reads from the primary. It is rare, and being wrong is expensive.</li>
        </ul></div></details>
    </section>

    <section>
      <div class="eyebrow">In practice</div>
      <h2>Where this lives in real systems</h2>
      <div class="prac">
        <div class="prow"><b>Database driver / data layer</b><p>One place decides where each query goes: primary, any replica, or "read-after-write". incident.io made "replica unless pinned" the default and gave developers a few named strategies.</p></div>
        <div class="prow"><b>Lag monitor</b><p>A service or heartbeat table that measures lag on every replica (GitHub writes a heartbeat timestamp every 100 ms). Apps and batch jobs ask it before reading or writing in bulk.</p></div>
        <div class="prow"><b>Session or user record</b><p>Stores "last write position" (or "last write time") for the user, so any server and any device can route the next read correctly.</p></div>
        <div class="prow"><b>Message queue consumers</b><p>A job message carries the write's position. The consumer checks the replica first, waits briefly or retries, and does not fail with "not found".</p></div>
        <div class="prow"><b>Load balancer / proxy</b><p>Removes replicas that lag too much from the read pool, and can keep one user on one replica for monotonic reads.</p></div>
      </div>
    </section>

    <section>
      <div class="eyebrow">Recap</div>
      <div class="recap">
        <h2>Remember this</h2>
        <ul>
          <li>Read replicas are always a little behind. That is fine for most reads, and wrong for <b>a user reading their own write</b>.</li>
          <li>Fixed timers ("primary for 5 s after a write") are simple but costly, and they fail silently when lag passes the timer.</li>
          <li>Compare <b>lag with time since the write</b>, or better, compare <b>log positions</b>: read from a replica that has caught up, wait briefly, else use the primary.</li>
          <li>The token must follow the user, the device and the job, and batch jobs must be throttled so lag stays small.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">Sources</div>
      <h2>Read the originals</h2>
      <ol class="sources">
        <li><a href="https://github.blog/engineering/infrastructure/mitigating-replication-lag-and-reducing-read-load-with-freno/" target="_blank" rel="noopener">Mitigating replication lag and reducing read load with freno</a>: GitHub Engineering, 2017-10-13 (sub-second lag, the five-second rule, max-lag-vs-elapsed routing, ~30% of primary reads moved to replicas, batches of 50 or 100 rows, 100 ms heartbeat)</li>
        <li><a href="https://incident.io/blog/dont-add-a-read-replica-until-youve-read-this" target="_blank" rel="noopener">Don't add a read replica until you've read this</a>: incident.io, 2026-07-21 (0.1–0.5% "not found" jobs, log position stamping, 100 ms retry and ~0.03%, ~0.01% API fallbacks, more than 60% of reads on the replica, primary CPU halved, measure lag in bytes)</li>
        <li><a href="https://github.com/github/freno" target="_blank" rel="noopener">freno</a>: GitHub's open-source, cooperative replication-lag throttler (MIT license)</li>
      </ol>
    </section>
  </div>
</template>

<script setup lang="ts">
// Read-your-writes lab: one primary and three asynchronous replicas.
// Each user posts (a write) and then reads their own profile a few times.
// Lane 0 reads from a random replica. Lane 1 uses the chosen strategy.
// A read is stale if the replica has not yet applied the user's write: (t - lag) < writeTime.
const REPLICAS = 3, WRITES = 20, BG = 160, SUB = 10, HIST = 60, WIN = 5
const FOLLOW = [0, 1000, 2500, 5500] // extra offsets after the reload delay
const LAGF = [0.6, 1.0, 1.5]
const GROW = [0.45, 0.55, 0.7], DRAIN = 1.3, SPIKE_S = 12, PIN = 5000, TOKEN_WAIT = 100
const STRATS = [
  { id: 'pin', short: 'Pin 5 s', name: 'Pin to primary for 5 s after a write', help: 'Like GitHub\'s old rule: any own read within 5 s of the write goes to the primary.' },
  { id: 'lag', short: 'Lag check', name: 'Lag check: max lag vs time since write', help: 'Like freno: if the largest replica lag is smaller than the time since the write, read from a replica; else the primary.' },
  { id: 'pos', short: 'Log position', name: 'Log position token: wait or fall back', help: 'Check the picked replica\'s applied position. Behind? Wait 100 ms and check again, then fall back to the primary.' },
] as const
type StratId = typeof STRATS[number]['id']
const LANES = [
  { id: 'naive', name: 'Any replica (naive split)', color: '--c-2' },
  { id: 'smart', name: 'Right lane', color: '--c-3' },
]
const DASH = ['6 3', '']
const cfg = reactive<{ strat: StratId, lag: number, delay: number }>({ strat: 'lag', lag: 300, delay: 200 })
const running = ref(true)
const simSec = ref(0)
const spike = ref(false)
const spikeLeft = ref(0)

const num = (x: number) => Math.round(x).toLocaleString('en')
const fmtMs = (ms: number) => (ms < 1000 ? Math.round(ms) + ' ms' : (ms / 1000).toFixed(ms < 10000 ? 2 : 1) + ' s')

interface View { stale: string, prim: string, primRate: string, wait: string, aria: string, staleBad: boolean, staleGood: boolean, primBad: boolean, pill: { text: string, cls: string } }
const blankView = (): View => ({ stale: '–', prim: '–', primRate: '0', wait: '0 ms', aria: '', staleBad: false, staleGood: false, primBad: false, pill: { text: 'warming up', cls: 'ok' } })
const views = reactive<View[]>(LANES.map(blankView))

function mulberry(s: number) {
  return () => { s = (s + 0x6D2B79F5) | 0; let x = Math.imul(s ^ (s >>> 15), 1 | s); x = (x + Math.imul(x ^ (x >>> 7), 61 | x)) ^ x; return ((x ^ (x >>> 14)) >>> 0) / 4294967296 }
}
let rnd = mulberry(7)
let t = 0

// replica state, shared by both lanes (same databases, different routing)
const noise = [0, 0, 0]
const extra = [0, 0, 0]
let maxLagCached = 0, nextProbe = 0
const lagOf = (i: number) => Math.max(0, cfg.lag * LAGF[i]! * (1 + noise[i]!) + extra[i]!)
const applied = (i: number) => t - lagOf(i)

interface Bucket { own: number, stale: number, prim: number, reads: number, wait: number }
const newBucket = (): Bucket => ({ own: 0, stale: 0, prim: 0, reads: 0, wait: 0 })
interface Particle { kind: number, tgt: number, stale: boolean, t0: number, y0: number }
interface Pending { at: number, tw: number, rep: number }

class Lane {
  idx: number
  cur: Bucket = newBucket()
  buckets: Bucket[] = []
  hist: (number | null)[] = []
  parts: Particle[] = []
  pending: Pending[] = []
  cv: HTMLCanvasElement | null = null
  constructor(idx: number) { this.idx = idx }
  addPart(p: Omit<Particle, 't0' | 'y0'>) { if (this.parts.length < 160) this.parts.push({ ...p, t0: t, y0: rnd() }) }
  finish(tgt: number, tw: number, wait: number) {
    const stale = tgt >= 0 && applied(tgt) < tw
    this.cur.own++; this.cur.reads++; this.cur.wait += wait
    if (tgt < 0) this.cur.prim++
    if (stale) this.cur.stale++
    this.addPart({ kind: 1, tgt, stale })
  }
  ownRead(tw: number) {
    const rep = Math.floor(rnd() * REPLICAS)
    if (this.idx === 0) { this.finish(rep, tw, 0); return }
    const since = t - tw
    if (cfg.strat === 'pin') this.finish(since < PIN ? -1 : rep, tw, 0)
    else if (cfg.strat === 'lag') this.finish(maxLagCached < since ? rep : -1, tw, 0)
    else {
      if (applied(rep) >= tw) this.finish(rep, tw, 0)
      else this.pending.push({ at: t + TOKEN_WAIT, tw, rep })
    }
  }
  bgRead() { this.cur.reads++; if (rnd() < 0.08) this.addPart({ kind: 2, tgt: Math.floor(rnd() * REPLICAS), stale: false }) }
  write() { this.addPart({ kind: 0, tgt: -1, stale: false }) }
  tick() {
    if (!this.pending.length) return
    const keep: Pending[] = []
    for (const p of this.pending) {
      if (p.at > t) { keep.push(p); continue }
      this.finish(applied(p.rep) >= p.tw ? p.rep : -1, p.tw, TOKEN_WAIT)
    }
    this.pending = keep
  }
  roll() {
    this.buckets.push(this.cur); if (this.buckets.length > WIN) this.buckets.shift()
    this.hist.push(this.cur.own ? this.cur.stale / this.cur.own : null); if (this.hist.length > HIST) this.hist.shift()
    this.cur = newBucket()
  }
  view(): View {
    const B = this.buckets.length ? this.buckets : [this.cur]
    const sum = (f: (b: Bucket) => number) => B.reduce((s, b) => s + f(b), 0)
    const own = sum(b => b.own), stale = sum(b => b.stale), reads = sum(b => b.reads), prim = sum(b => b.prim)
    const sr = own ? stale / own : null, pr = reads ? prim / reads : null
    const show = (x: number | null) => (x === null ? '–' : (x * 100).toFixed(x > 0 && x < 0.1 ? 1 : 0) + '%')
    const wait = own ? sum(b => b.wait) / own : 0
    const pill = sr === null ? { text: 'warming up', cls: 'ok' } : sr === 0 ? { text: 'no stale reads', cls: 'ok' } : sr < 0.05 ? { text: 'some stale reads', cls: 'warn' } : { text: 'users miss their own posts', cls: 'bad' }
    return { stale: show(sr), prim: show(pr), primRate: num(prim / B.length), wait: Math.round(wait) + ' ms', staleBad: sr !== null && sr > 0, staleGood: sr === 0, primBad: pr !== null && pr > 0.15, pill, aria: `Stale own reads ${show(sr)}, reads on primary ${show(pr)}.` }
  }
}

let lanes: Lane[] = []
const acc = [0, 0]
let nextRoll = 1000, spikeEnd = 0, epoch = 0
const spikeHist: boolean[] = []
let follows: { at: number, tw: number }[] = []
function newLanes() {
  const old = lanes
  lanes = LANES.map((_, i) => new Lane(i))
  lanes.forEach((l, i) => { l.cv = old[i]?.cv ?? cvs[i] ?? null })
}
function step(dt: number) {
  const end = t + dt
  while (t + SUB <= end + 1e-9) {
    t += SUB
    // replica lag: slow noise plus batch-job backlog
    for (let i = 0; i < REPLICAS; i++) {
      noise[i] = Math.max(-0.4, Math.min(0.4, noise[i]! * 0.998 + (rnd() - 0.5) * 0.03))
      extra[i] = spike.value ? extra[i]! + SUB * GROW[i]! : Math.max(0, extra[i]! - SUB * DRAIN)
    }
    if (t >= nextProbe) { maxLagCached = Math.max(lagOf(0), lagOf(1), lagOf(2)); nextProbe = t + 100 }
    acc[0]! += WRITES * SUB / 1000
    while (acc[0]! >= 1) {
      acc[0]! -= 1
      const tw = t
      lanes.forEach(l => l.write())
      const d = cfg.delay * (0.6 + 0.8 * rnd())
      for (const off of FOLLOW) follows.push({ at: tw + d + off, tw })
    }
    acc[1]! += BG * SUB / 1000
    while (acc[1]! >= 1) { acc[1]! -= 1; lanes.forEach(l => l.bgRead()) }
    if (follows.length) {
      const keep: typeof follows = []
      for (const f of follows) { if (f.at <= t) lanes.forEach(l => l.ownRead(f.tw)); else keep.push(f) }
      follows = keep
    }
    lanes.forEach(l => l.tick())
    if (spike.value && t >= spikeEnd) spike.value = false
    while (t >= nextRoll) { lanes.forEach(l => l.roll()); spikeHist.push(spike.value); if (spikeHist.length > HIST) spikeHist.shift(); nextRoll += 1000 }
  }
  if (spike.value) spikeLeft.value = Math.max(0, Math.ceil((spikeEnd - t) / 1000))
  for (const l of lanes) l.parts = l.parts.filter(p => t - p.t0 < 1100)
}
function startSpike() { spike.value = true; spikeEnd = t + SPIKE_S * 1000; spikeLeft.value = SPIKE_S }
function resetAll() {
  epoch++; rnd = mulberry(7 + epoch); t = 0; acc.fill(0); nextRoll = 1000; nextProbe = 0
  noise.fill(0); extra.fill(0); follows = []
  spike.value = false; spikeHist.length = 0; simSec.value = 0
  newLanes(); LANES.forEach((_, i) => { views[i] = blankView() })
}
// a new strategy starts with fresh numbers in the right lane
watch(() => cfg.strat, () => { const l = lanes[1]; if (l) { l.buckets = []; l.cur = newBucket(); l.pending = []; views[1] = blankView() } })

const cvs: (HTMLCanvasElement | null)[] = []
function setCv(el: unknown, i: number) { cvs[i] = (el as HTMLCanvasElement) || null; if (lanes[i]) lanes[i]!.cv = cvs[i]! }
const cvChart = ref<HTMLCanvasElement>()
newLanes()

interface Cols { ink: string, muted: string, line: string, surface: string, sunk: string, bad: string, ok: string, spark: string, write: string, rep: string, prim: string, lane: string[], fm: string }
const fallback: Cols = { ink: '#111', muted: '#666', line: '#ccc', surface: '#fff', sunk: '#f3f3f3', bad: '#c33', ok: '#15803d', spark: '#d97706', write: '#d97706', rep: '#4f46e5', prim: '#0e8f8a', lane: ['#d97706', '#15803d'], fm: 'monospace' }
let cols: Cols = fallback
function readColors() {
  const cs = getComputedStyle(document.documentElement), g = (n: string) => cs.getPropertyValue(n).trim()
  cols = { ink: g('--ink') || fallback.ink, muted: g('--muted') || fallback.muted, line: g('--line') || fallback.line, surface: g('--surface') || fallback.surface, sunk: g('--sunk') || fallback.sunk, bad: g('--bad') || fallback.bad, ok: g('--ok') || fallback.ok, spark: g('--spark') || fallback.spark, write: g('--c-2') || fallback.write, rep: g('--c-1') || fallback.rep, prim: g('--c-5') || fallback.prim, lane: LANES.map((l, i) => g(l.color) || fallback.lane[i]!), fm: g('--f-mono') || fallback.fm }
}
function fit(cv: HTMLCanvasElement) {
  const dpr = window.devicePixelRatio || 1, w = cv.clientWidth, h = cv.clientHeight
  if (!w || !h) return null
  if (cv.width !== Math.round(w * dpr) || cv.height !== Math.round(h * dpr)) { cv.width = Math.round(w * dpr); cv.height = Math.round(h * dpr) }
  const ctx = cv.getContext('2d')!
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0); ctx.clearRect(0, 0, w, h)
  return { ctx, w, h }
}
function rrect(ctx: CanvasRenderingContext2D, x: number, y: number, w: number, h: number, r: number) {
  ctx.beginPath(); ctx.moveTo(x + r, y); ctx.arcTo(x + w, y, x + w, y + h, r); ctx.arcTo(x + w, y + h, x, y + h, r); ctx.arcTo(x, y + h, x, y, r); ctx.arcTo(x, y, x + w, y, r); ctx.closePath()
}
const LAG_SCALE = 8000
function drawLane(l: Lane) {
  if (!l.cv) return
  const f = fit(l.cv); if (!f) return
  const { ctx, w, h } = f, c = cols
  const narrow = w < 460
  ctx.font = `14px ${c.fm}`; ctx.textBaseline = 'alphabetic'; ctx.textAlign = 'left'
  const top = 24
  ctx.fillStyle = c.muted; ctx.fillText('Users', 4, 16)
  // geometry
  const pw = Math.max(74, Math.min(120, w * 0.24)), px = narrow ? 44 : Math.max(60, w * 0.17), ph = 64, py = top + (h - top - ph) / 2
  const rx = px + pw + (narrow ? 22 : 50), rw = w - rx - 4, gap = 8, rh = (h - top - gap * (REPLICAS - 1)) / REPLICAS
  const rY = (i: number) => top + i * (rh + gap)
  // replication streams
  ctx.strokeStyle = c.line; ctx.lineWidth = 1; ctx.setLineDash([4, 4])
  for (let i = 0; i < REPLICAS; i++) { ctx.beginPath(); ctx.moveTo(px + pw, py + ph / 2); ctx.lineTo(rx, rY(i) + rh / 2); ctx.stroke() }
  ctx.setLineDash([])
  // particles (drawn under the boxes so labels stay readable)
  for (const p of l.parts) {
    const a = Math.min(1, (t - p.t0) / 550)
    const sx = 8, sy = top + 8 + p.y0 * (h - top - 16)
    const ex = p.tgt < 0 ? px - 6 : rx - 10, ey = p.tgt < 0 ? py + ph / 2 + (p.y0 - 0.5) * ph * 0.6 : rY(p.tgt) + rh / 2 + (p.y0 - 0.5) * rh * 0.4
    const x = sx + (ex - sx) * a, y = sy + (ey - sy) * a
    const fade = t - p.t0 > 550 ? Math.max(0, 1 - (t - p.t0 - 550) / 550) : 1
    ctx.globalAlpha = fade
    if (p.kind === 2) { ctx.globalAlpha = fade * 0.4; ctx.fillStyle = c.muted; ctx.beginPath(); ctx.arc(x, y, 2, 0, Math.PI * 2); ctx.fill() }
    else if (p.kind === 0) { ctx.fillStyle = c.write; ctx.beginPath(); ctx.moveTo(x, y - 5); ctx.lineTo(x + 5, y + 4); ctx.lineTo(x - 5, y + 4); ctx.closePath(); ctx.fill() }
    else if (p.tgt < 0) { ctx.fillStyle = c.prim; ctx.fillRect(x - 4, y - 4, 8, 8) }
    else { ctx.fillStyle = c.rep; ctx.beginPath(); ctx.arc(x, y, 4, 0, Math.PI * 2); ctx.fill() }
    if (p.stale && a >= 1) {
      ctx.strokeStyle = c.bad; ctx.lineWidth = 2.5; const s = 7
      ctx.beginPath(); ctx.moveTo(x - s, y - s); ctx.lineTo(x + s, y + s); ctx.moveTo(x + s, y - s); ctx.lineTo(x - s, y + s); ctx.stroke(); ctx.lineWidth = 1
    }
  }
  ctx.globalAlpha = 1
  // primary
  ctx.fillStyle = c.sunk; rrect(ctx, px, py, pw, ph, 8); ctx.fill(); ctx.strokeStyle = c.ink; ctx.lineWidth = 1.5; ctx.stroke()
  ctx.fillStyle = c.ink; ctx.textAlign = 'center'; ctx.fillText('Primary', px + pw / 2, py + 26)
  ctx.fillStyle = c.muted; ctx.fillText(narrow ? 'writes' : 'all writes', px + pw / 2, py + 48)
  // replicas
  for (let i = 0; i < REPLICAS; i++) {
    const y = rY(i), lag = lagOf(i)
    ctx.fillStyle = c.surface; rrect(ctx, rx, y, rw, rh, 6); ctx.fill(); ctx.strokeStyle = c.line; ctx.lineWidth = 1; ctx.stroke()
    ctx.textAlign = 'left'; ctx.fillStyle = lag > PIN ? c.bad : c.ink
    ctx.fillText(narrow ? `R${i + 1} ${fmtMs(lag)}` : `Replica ${i + 1} · lag ${fmtMs(lag)}`, rx + 8, y + 18)
    // lag meter with a 5 s tick
    const bx = rx + 8, bw = rw - 16, by = y + rh - 14, bh = 7
    ctx.fillStyle = c.sunk; ctx.fillRect(bx, by, bw, bh)
    ctx.fillStyle = lag > PIN ? c.bad : lag > 1000 ? c.spark : c.ok
    ctx.fillRect(bx, by, bw * Math.min(1, lag / LAG_SCALE), bh)
    const tx = bx + bw * PIN / LAG_SCALE
    ctx.strokeStyle = c.ink; ctx.lineWidth = 1.5; ctx.beginPath(); ctx.moveTo(tx, by - 4); ctx.lineTo(tx, by + bh + 2); ctx.stroke()
    if (rh > 52 && !narrow) { ctx.fillStyle = c.muted; ctx.textAlign = 'center'; ctx.fillText('5 s', tx, by - 6); ctx.textAlign = 'left' }
  }
  ctx.globalAlpha = 1
}
function drawChart() {
  const cv = cvChart.value; if (!cv) return
  const f = fit(cv); if (!f) return
  const { ctx, w, h } = f, c = cols
  const left = 50, right = 12, top = 10, bottom = 10, pw = w - left - right, ph = h - top - bottom
  const y = (v: number) => top + ph - v * ph
  const xAt = (j: number, n: number) => left + pw * ((j + HIST - n) / (HIST - 1))
  ctx.fillStyle = c.spark; ctx.globalAlpha = 0.14
  spikeHist.forEach((o, j) => { if (o) { const x0 = Math.max(left, xAt(j - 0.5, spikeHist.length)), x1 = Math.min(w - right, xAt(j + 0.5, spikeHist.length)); ctx.fillRect(x0, top, x1 - x0, ph) } })
  ctx.globalAlpha = 1
  ctx.font = `14px ${c.fm}`; ctx.textAlign = 'right'; ctx.lineWidth = 1
  for (let g = 0; g <= 1.0001; g += 0.25) {
    const gy = y(g); ctx.strokeStyle = c.line; ctx.beginPath(); ctx.moveTo(left, gy); ctx.lineTo(w - right, gy); ctx.stroke()
    ctx.fillStyle = c.muted; ctx.fillText(Math.round(g * 100) + '%', left - 6, gy + 5)
  }
  lanes.forEach((l, k) => {
    ctx.strokeStyle = c.lane[k]!; ctx.lineWidth = 2.5; ctx.setLineDash(DASH[k]!.split(' ').filter(Boolean).map(Number))
    ctx.beginPath(); let pen = false
    l.hist.forEach((v, j) => { if (v === null) { pen = false; return } const x = xAt(j, l.hist.length); if (pen) ctx.lineTo(x, y(v)); else { ctx.moveTo(x, y(v)); pen = true } })
    ctx.stroke(); ctx.setLineDash([])
  })
}

let raf = 0, stopped = false, uiAcc = 0, visible = true
let io: IntersectionObserver | undefined, mo: MutationObserver | undefined, mq: MediaQueryList | undefined
onMounted(() => {
  readColors()
  mq = window.matchMedia('(prefers-color-scheme: dark)'); mq.addEventListener('change', readColors)
  mo = new MutationObserver(readColors); mo.observe(document.documentElement, { attributes: true, attributeFilter: ['data-theme', 'class'] })
  const root = cvChart.value?.closest('.bench')
  io = new IntersectionObserver(([e]) => { visible = !!e?.isIntersecting })
  if (root) io.observe(root)
  lanes.forEach((l, i) => { l.cv = cvs[i] ?? null })
  let last = performance.now()
  const frame = (now: number) => {
    if (stopped) return
    const dt = Math.min(100, now - last); last = now
    if (visible) {
      if (running.value) {
        step(dt)
        uiAcc += dt
        if (uiAcc >= 250) { uiAcc = 0; lanes.forEach((l, i) => { views[i] = l.view() }); simSec.value = t / 1000 }
      }
      lanes.forEach(drawLane); drawChart()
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
.hook { font-family: var(--f-mono); font-size: .95rem; color: var(--muted); border-left: 3px solid var(--bad); padding-left: 12px; }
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
.tbl small { color: var(--muted); font-size: .875rem; }
.t-bad { color: var(--bad); font-weight: 600; } .t-good { color: var(--ok); font-weight: 600; } .t-meh { color: var(--spark); font-weight: 600; }
.ctl small, small.note { color: var(--muted); font-size: .875rem; line-height: 1.35; }
.btns { flex-wrap: wrap; }
.lbtn:disabled { opacity: .75; cursor: default; }
.lbtn[aria-pressed="true"] { background: var(--signal-soft); border-color: var(--signal); color: var(--signal); }
.legend i.sq, .ryw-lane-head i.sq { width: 14px; height: 14px; border-radius: 3px; display: inline-block; margin-right: 6px; flex: none; }
.legend b.shape { font-size: 1rem; margin-right: 6px; line-height: 1; }
.legend b.shape.x { color: var(--bad); font-family: var(--f-mono); font-size: 1.1rem; }
.legend i.band { background: color-mix(in srgb, var(--spark) 20%, transparent); border: 1px solid var(--line); }
.legend svg { margin-right: 6px; }
.ryw-lanes { display: grid; grid-template-columns: 1fr; gap: 14px; }
@container (min-width: 1000px) { .ryw-lanes { grid-template-columns: 1fr 1fr; } }
.ryw-lane { border: 1px solid var(--line); border-radius: var(--r-md); padding: 14px; display: flex; flex-direction: column; gap: 10px; min-width: 0; background: var(--bg); }
.ryw-lane-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
.ryw-lane-head h3 { font-size: 1.05rem; display: inline-flex; align-items: center; }
.ryw-lane canvas { height: 210px; }
.stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; }
@media (max-width: 520px) { .stats { grid-template-columns: repeat(2, 1fr); } }
.stat { background: var(--surface); border: 1px solid var(--line); border-radius: var(--r-sm); padding: 8px 10px; display: flex; flex-direction: column; min-width: 0; }
.stat .v { font-family: var(--f-mono); font-size: 1.15rem; font-weight: 500; font-variant-numeric: tabular-nums; white-space: nowrap; }
.stat .k { font-size: .875rem; color: var(--muted); line-height: 1.25; }
.stat.alert { border-color: var(--bad); }
.stat.alert .v { color: var(--bad); }
.stat.good { border-color: var(--ok); }
.stat.good .v { color: var(--ok); }
.chart { display: flex; flex-direction: column; gap: 8px; }
.chart canvas { height: 190px; border: 1px solid var(--line); border-radius: var(--r-md); background: var(--surface); }
.try { display: flex; flex-direction: column; gap: 10px; }
.try ol { margin: 0; padding-left: 1.3em; display: grid; gap: 8px; }
details.answer { border-color: var(--signal); }
.prac { display: grid; }
.prow { display: grid; grid-template-columns: 210px 1fr; gap: 12px; padding: 12px 0; border-bottom: 1px solid var(--line); }
.prow:last-child { border-bottom: 0; }
.prow b { font-family: var(--f-mono); font-size: .875rem; color: var(--signal); font-weight: 500; }
@media (max-width: 520px) { .prow { grid-template-columns: 1fr; gap: 2px; } }
.recap { background: var(--ink); color: var(--bg); border-radius: var(--r-md); padding: 22px; display: flex; flex-direction: column; gap: 12px; }
.recap h2 { color: var(--bg); }
</style>
