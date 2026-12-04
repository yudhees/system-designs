<!-- sdl:title: Prioritized Load Shedding -->
<!-- sdl:topic: Resilience -->
<template>
  <div class="labdoc">
    <header class="hero">
      <div class="eyebrow">System Design Lab · 2026-12-04 · Resilience</div>
      <h1>Prioritized load shedding: drop the right requests first</h1>
      <p class="hook">Netflix once saw a 12x spike in background requests. More than half of all requests were turned away, yet over 99.4% of the "press play" requests still got through. How?</p>
      <div class="tldr">
        <b class="tag">TL;DR</b>
        <p>When a server gets more work than it can do, it will fail some requests either way. With no plan, it fails <b>all of them slowly</b>: the queue grows, everyone times out, and the server keeps working on requests nobody is waiting for.</p>
        <p><b>Load shedding</b> means saying "no" early and cheaply. <b>Prioritized</b> shedding means saying "no" to the least important work first, so the critical requests (pay, play, send) keep working.</p>
      </div>
    </header>

    <section>
      <div class="eyebrow">The real-world problem</div>
      <h2>Netflix: the pre-fetch flood</h2>
      <p>When you open Netflix, the app does two kinds of playback calls. Some are <b>user-initiated</b>: you pressed play. Others are <b>pre-fetch</b>: the app guesses what you might play next and gets ready early.</p>
      <div class="story">
        <div class="beat"><span class="lbl">The setup</span><p>The playback service (PlayAPI) had one concurrency limiter, a cap on how many requests run at once. It treated both kinds of calls the same.</p></div>
        <div class="beat"><span class="lbl">What broke</span><p>A spike in pre-fetch traffic used up the same slots as real "press play" requests. So a burst of guesses could block people who were actually waiting for a video to start.</p></div>
        <div class="beat"><span class="lbl">What they changed</span><p>They split the limiter by priority. User-initiated requests got <b>guaranteed 100% throughput</b>. Pre-fetch could use only the <b>excess capacity</b>. The limiter reads the request type from a header, so it decides without parsing the body. In normal times nothing is throttled; priority only matters when the server is at its limit.</p></div>
        <div class="beat"><span class="lbl">What improved</span><p>After an infrastructure outage, Android devices sent a <b>12x spike in pre-fetch requests per second</b>. Pre-fetch availability fell as low as <b>20%</b>. User-initiated availability stayed <b>above 99.4%</b>, even when more than <b>50% of all requests</b> were throttled.</p></div>
      </div>
      <div class="callout c-num"><span class="tag">Real numbers from two more giants</span>
        <ul>
          <li><b>WeChat</b> (Tencent's messaging app) runs <b>more than 3000 services on over 20000 machines</b>. Its daily peak is about <b>3x</b> the daily average, and on the eve of Chinese Lunar New Year it can reach about <b>10x</b>. Its overload control, DAGOR, watches <b>queuing time</b> (how long a request waits before work starts), not CPU, and sheds by <b>business priority</b> first and then by a hashed <b>user priority</b>.</li>
          <li><b>Uber</b>'s shedder, Cinnamon, gives each request one of <b>6 tiers</b> and one of <b>128 user cohorts</b>: 768 priorities. In its test, two backends could serve about 1,300 requests per second. Without shedding the service "dies" above 3,000 RPS. With Cinnamon at 2,000 RPS it rejected about <b>30%</b> and kept goodput at <b>1,302</b> per second, all with about <b>1 microsecond</b> of overhead per request.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">The concept</div>
      <h2>The emergency room</h2>
      <p>A hospital emergency room on a bad night has more patients than doctors. It does not serve people in arrival order. A nurse does <b>triage</b>: heart attacks go first, a sprained ankle waits, and some people are told to come back tomorrow.</p>
      <div class="analogy">
        <div class="tile"><span class="t">No shedding</span><p>Everyone takes a ticket and waits. The queue gets so long that the heart-attack patient waits behind 200 sprained ankles.</p></div>
        <div class="tile"><span class="t">Plain shedding</span><p>The door closes when the room is full. Fair, but the next person turned away might be the heart attack.</p></div>
        <div class="tile"><span class="t">Prioritized shedding</span><p>Triage at the door. The least urgent are sent away first, quickly, so the most urgent always get a doctor.</p></div>
      </div>
      <ul>
        <li><b>Overload</b>: more requests arrive per second than the server can finish per second. The extra has to go somewhere: a queue, or a "no".</li>
        <li><b>Goodput</b>: requests finished <i>in time</i> per second. Throughput counts all finished work; goodput counts only work someone was still waiting for.</li>
        <li><b>Shedding</b>: rejecting a request on purpose, early, before spending real work on it. A fast "no" costs microseconds; a slow timeout costs a full request of work.</li>
        <li><b>Priority</b>: a label set at the edge of the system (for example "critical", "degraded", "best effort") and passed along to every service the request touches.</li>
      </ul>

      <div class="callout c-key"><span class="tag">Key idea</span>
        <p>Under overload, <b>you will fail some requests no matter what</b>. You only get to choose which ones, and how fast. Choose the least valuable ones, and fail them in microseconds instead of seconds.</p></div>

      <div class="tbl"><table>
        <thead><tr><th>Approach</th><th>At 2x load</th><th>Critical requests</th><th>Main risk</th></tr></thead>
        <tbody>
          <tr><td><b>No limit</b><br><small>unbounded queue</small></td><td class="t-bad">Queue grows, waits pass the timeout, goodput falls toward zero</td><td class="t-bad">Fail with everyone else</td><td>Congestive collapse: busy servers doing useless work</td></tr>
          <tr><td><b>Fixed rate limit</b></td><td class="t-meh">Extra requests rejected at the door</td><td class="t-meh">Rejected as often as anything else</td><td>A fixed number goes stale when capacity changes</td></tr>
          <tr><td><b>Adaptive shedding</b><br><small>one class</small></td><td class="t-good">Sheds just enough to keep the queue short</td><td class="t-meh">Shed at the same rate as background work</td><td>A background spike still hurts users</td></tr>
          <tr><td><b>Prioritized shedding</b></td><td class="t-good">Sheds the lowest class first</td><td class="t-good">Served while capacity exists</td><td>Wrong labels; too aggressive a threshold</td></tr>
        </tbody>
      </table></div>

      <div class="callout c-key"><span class="tag">Which signal tells you "overloaded"?</span>
        <ul>
          <li><b>CPU</b>: Netflix's generic library sheds non-critical work only after CPU passes the autoscaling target (for example 60%), so autoscaling gets a chance first.</li>
          <li><b>Queuing time</b>: WeChat rejects CPU and full response time. High CPU is fine if requests still start quickly, and response time includes slow downstream calls. It uses average queue wait, with a <b>20 ms</b> threshold against a 500 ms timeout.</li>
          <li><b>Latency and concurrency</b>: Uber tunes an in-flight limit from endpoint latency, and treats a queue that has not emptied for about 10 seconds as overload.</li>
        </ul></div>

      <div class="callout c-gotcha"><span class="tag">Gotchas</span>
        <ul>
          <li><b>Drop expired work.</b> If a request has already waited longer than the client will wait, do not start it. Uber's queue timeout is typically <b>33% of the normal request timeout</b>.</li>
          <li><b>Shed the same users together.</b> If a page needs five calls and each call is shed at random, almost every page breaks. WeChat's paper shows the math: a service called twice per task, shedding 50% at random, leaves <b>50% × 50% = 25%</b> of tasks working. Hashing the user ID into a priority (WeChat changes the hash every hour) keeps whole sessions alive.</li>
          <li><b>Do not over-shed.</b> Netflix warns that shedding too hard is its own failure: successful requests per second drop even though the server could do more.</li>
          <li><b>Tell clients to back off.</b> A shed request that is retried at once just comes back. Return a clear "overloaded, retry later" status.</li>
        </ul></div>
    </section>

    <section id="lab">
      <div class="intro">
        <div class="eyebrow">Interactive lab</div>
        <h2>Lunch rush at a food-delivery app</h2>
        <p><b>Try this:</b> keep "Critical success" near 100% while the load goes past capacity and a background spike hits.</p>
        <p class="hint">One server has {{ WORKERS }} workers and finishes about <b>{{ CAP }} requests per second</b>. Traffic is {{ pct(CLASSES[0]!.share) }} <b>critical</b> (checkout and pay), {{ pct(CLASSES[1]!.share) }} <b>degraded</b> (recommendations), {{ pct(CLASSES[2]!.share) }} <b>bulk</b> (image pre-fetch and analytics). Both lanes get the same requests. The left lane queues everything in arrival order. The right lane sheds by priority.</p>
      </div>
      <div class="bench">
        <div class="controls">
          <div class="btns">
            <button type="button" :class="['lbtn', spike ? '' : 'primary']" :disabled="spike" @click="startSpike">{{ spike ? 'Bulk spike… (' + spikeLeft + ' s)' : 'Bulk spike: 12x for ' + SPIKE_S + ' s' }}</button>
          </div>
          <div class="ctl"><label for="ls-load">Load (share of capacity) <output>{{ cfg.load }}%</output></label><input id="ls-load" v-model.number="cfg.load" type="range" min="50" max="400" step="10"><small>{{ Math.round(CAP * cfg.load / 100) }} requests per second before any spike.</small></div>
          <div class="ctl"><label for="ls-timeout">Client timeout <output>{{ fmtMs(cfg.timeout) }}</output></label><input id="ls-timeout" v-model.number="cfg.timeout" type="range" min="300" max="3000" step="100"><small>After this, the app gives up. Work done later is wasted.</small></div>
          <div class="ctl"><label for="ls-thr">Right lane: shed bulk when queue wait passes <output>{{ cfg.thr }} ms</output></label><input id="ls-thr" v-model.number="cfg.thr" type="range" min="10" max="500" step="10"><small>Degraded is shed at {{ cfg.thr * MULT[1]! }} ms, critical at {{ cfg.thr * MULT[0]! }} ms. Requests that can no longer finish in time are dropped before work starts.</small></div>
          <div class="btns">
            <button type="button" class="lbtn" :aria-pressed="!running" @click="running = !running">{{ running ? 'Pause' : 'Play' }}</button>
            <button type="button" class="lbtn" @click="resetAll">Reset</button>
          </div>
        </div>
        <div class="scope">
          <div class="scope-head">
            <div class="legend">
              <span v-for="c in CLASSES" :key="c.id"><b class="shape" :style="{ color: 'var(' + c.color + ')' }">{{ c.glyph }}</b>{{ c.name }}</span>
              <span><b class="shape x">×</b>worker on a request nobody waits for</span>
            </div>
            <span class="clock">t = {{ simSec.toFixed(0) }} s<template v-if="spike"> · <b class="t-meh">bulk spike</b></template></span>
          </div>
          <div class="ls-lanes">
            <div v-for="(l, i) in LANES" :key="l.id" class="ls-lane">
              <div class="ls-lane-head"><h3><i class="sq" :style="{ background: 'var(' + l.color + ')' }"></i>{{ l.name }}</h3><span :class="['pill', views[i]!.pill.cls]">{{ views[i]!.pill.text }}</span></div>
              <canvas :ref="el => setCv(el, i)" role="img" :aria-label="l.name + '. ' + views[i]!.aria"></canvas>
              <div class="stats">
                <div :class="['stat', { alert: views[i]!.critBad, good: views[i]!.critGood }]"><span class="v">{{ views[i]!.crit }}</span><span class="k">Critical success</span></div>
                <div class="stat"><span class="v">{{ views[i]!.bulk }}</span><span class="k">Bulk success</span></div>
                <div :class="['stat', { alert: views[i]!.goodBad }]"><span class="v">{{ views[i]!.good }}</span><span class="k">Goodput / s (max {{ CAP }})</span></div>
                <div :class="['stat', { alert: views[i]!.wasteBad }]"><span class="v">{{ views[i]!.waste }}</span><span class="k">Wasted work</span></div>
              </div>
              <p class="ls-line">{{ views[i]!.extra }}</p>
            </div>
          </div>
          <div class="chart">
            <h3>Critical requests that succeed, last 60 s</h3>
            <div class="legend">
              <span v-for="(l, i) in LANES" :key="l.id"><svg width="26" height="8" aria-hidden="true"><line x1="0" y1="4" x2="26" y2="4" :stroke="'var(' + l.color + ')'" stroke-width="3" :stroke-dasharray="DASH[i]" /></svg>{{ l.name }}</span>
              <span><i class="sq band"></i>bulk spike</span>
            </div>
            <canvas ref="cvChart" role="img" aria-label="Line chart over time of the share of critical requests that succeed in each lane, from 0 to 100 percent."></canvas>
          </div>
          <div class="try">
            <h3>Try this</h3>
            <ol>
              <li>Set load to <b>150%</b>. The left queue fills up, every request waits longer than the timeout, and goodput falls toward <b>0</b> while wasted work climbs toward <b>100%</b>. The workers are busy the whole time, on requests nobody is waiting for. The right lane sheds bulk and keeps goodput near {{ CAP }}.</li>
              <li>Press <b>Reset</b>, keep load at <b>80%</b> (healthy) and press <b>Bulk spike</b>. The left lane collapses for everyone, including checkout. The right lane drops bulk success sharply (like Netflix's pre-fetch at 20%) and critical success stays at <b>100%</b>. Now watch the left lane after the spike ends: it <b>does not recover</b>. Its queue is so full that it drains at only a few requests per second, and every request in it is already too old.</li>
              <li>Push load to <b>400%</b>. Now critical traffic alone is more than the server can do, so even the right lane must shed some of it. Shedding picks who fails; it does not create capacity. Then set load to <b>150%</b> and move the threshold: at <b>500 ms</b> the queue grows, some work finishes too late and is wasted, and bulk success falls. At <b>10 ms</b> the queue stays tiny, but degraded requests start to be shed too.</li>
            </ol>
          </div>
        </div>
      </div>
    </section>

    <section id="solve">
      <div class="eyebrow">Solve it</div>
      <h2>The live final and the chat flood</h2>
      <div class="scenario">
        <p><b>Scenario.</b> A video streaming service shows a live sports final to viewers in many countries. Kick-off is 19:00 UTC. In the first minute, millions of apps call the same backend for four things: <b>start the stream</b>, <b>live chat</b> messages, <b>"who is watching" counters</b>, and <b>analytics</b> events.</p>
        <p>Last year the backend hit 3x its capacity at kick-off. Every call slowed down, apps retried, and many viewers on slow mobile networks never got the video to start. Autoscaling took several minutes to add servers.</p>
        <p><b>Design the overload behaviour so the stream starts for as many viewers as possible in that first minute, and the backend recovers by itself.</b></p>
      </div>
      <details><summary>Hint 1: rank the four calls</summary><div class="dbody"><p>If you could only serve one of the four calls, which one? Which one could be lost entirely without any viewer noticing today?</p></div></details>
      <details><summary>Hint 2: where does the label come from?</summary><div class="dbody"><p>The backend should not have to guess. Who knows the request type best, and how does every service downstream learn it without parsing the request body?</p></div></details>
      <details><summary>Hint 3: the retries and the minutes</summary><div class="dbody"><p>A rejected call that is retried at once makes the spike bigger. And autoscaling takes minutes. What does the rejected client do, and what keeps the servers alive until new ones arrive?</p></div></details>
      <details class="answer"><summary>Reveal the model answer</summary><div class="dbody">
        <ul>
          <li><b>Priorities</b>: stream start = critical; live chat = degraded; viewer counters = best effort; analytics = bulk. Write this table down and review it with product owners before the event, not during it.</li>
          <li><b>Label at the edge</b>: the API gateway sets a priority header from the endpoint and passes it to every downstream call. Services that get no header use a safe default (low).</li>
          <li><b>Shed on a fast signal</b>: each server tracks queue wait (or in-flight requests against a latency-tuned limit). Bulk is shed first, then best effort, then degraded. Critical is shed only when it alone exceeds capacity. Never start a request that can no longer finish before its deadline.</li>
          <li><b>Shed whole viewers, not random calls</b>: within a class, shed by a hash of the viewer ID, so a viewer's chat either works or is cleanly off, instead of half-loading.</li>
          <li><b>Cheap "no"</b>: reject in the gateway or a filter before parsing the body, and return "overloaded, retry after N seconds". Apps retry with exponential backoff and jitter, and hide chat or counters instead of showing an error.</li>
          <li><b>Buy time</b>: scale up before 19:00 UTC on a schedule, because autoscaling reacts too slowly. Shedding covers the gap between the spike and the new capacity.</li>
          <li><b>Prove it</b>: run a load test at 3x with the real traffic mix and with fault injection on downstream latency. Pass criteria: stream-start success stays near 100% and goodput stays near capacity.</li>
        </ul></div></details>
    </section>

    <section>
      <div class="eyebrow">In practice</div>
      <h2>Where this lives in real systems</h2>
      <div class="prac">
        <div class="prow"><b>API gateway / edge</b><p>Classifies each request into a priority from the endpoint, the user and the device, and adds it as a header. Can shed globally when it is itself overloaded.</p></div>
        <div class="prow"><b>Service middleware</b><p>A filter in front of the handlers keeps a concurrency limit or a queue-wait estimate per priority. It rejects early, before parsing or doing any work.</p></div>
        <div class="prow"><b>RPC framework / tracing context</b><p>Passes the priority and the deadline to every downstream call, so deep services shed the same users and skip expired work.</p></div>
        <div class="prow"><b>Clients</b><p>Respect "retry later" responses, back off with jitter, and degrade the screen (hide a widget) instead of failing it.</p></div>
        <div class="prow"><b>Testing</b><p>Netflix validated its shedding with fault injection: adding 2 seconds of latency to pre-fetch calls (normally under 200 ms at p99) kept user-initiated availability at 100% in the canary.</p></div>
      </div>
    </section>

    <section>
      <div class="eyebrow">Recap</div>
      <div class="recap">
        <h2>Remember this</h2>
        <ul>
          <li>Under overload, something fails anyway. An unbounded queue makes <b>everything</b> fail, slowly, while the servers do useless work.</li>
          <li>Shed early and cheaply. A fast "no" costs almost nothing; a timeout costs a full request.</li>
          <li>Label priority at the edge, pass it down, and shed the lowest class (and the same users) first.</li>
          <li>Watch a fast signal like queue wait, drop expired work, and do not over-shed.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">Sources</div>
      <h2>Read the originals</h2>
      <ol class="sources">
        <li><a href="https://netflixtechblog.com/enhancing-netflix-reliability-with-service-level-prioritized-load-shedding-e735e6ce8f7d" target="_blank" rel="noopener">Enhancing Netflix Reliability with Service-Level Prioritized Load Shedding</a>: Netflix Technology Blog, 2024-06 (PlayAPI user-initiated vs pre-fetch, partitioned limiter, 12x pre-fetch spike, 20% and above 99.4% availability, over 50% throttled, CPU and latency signals, over-shedding)</li>
        <li><a href="https://netflixtechblog.com/keeping-netflix-reliable-using-prioritized-load-shedding-6cc827b02f94" target="_blank" rel="noopener">Keeping Netflix Reliable Using Prioritized Load Shedding</a>: Netflix Technology Blog, 2020 (priority shedding at the API gateway; summary in <a href="https://www.infoq.com/news/2020/11/netflix-load-shedding/" target="_blank" rel="noopener">InfoQ, 2020-11</a>)</li>
        <li><a href="https://arxiv.org/abs/1806.04075" target="_blank" rel="noopener">Overload Control for Scaling WeChat Microservices</a>: Zhou et al., ACM SoCC 2018 (DAGOR; 3000+ services on 20000+ machines; 3x daily and about 10x Lunar New Year peaks; queuing-time signal; business and user priority; the 25% subsequent-overload example)</li>
        <li><a href="https://www.uber.com/blog/cinnamon-using-century-old-tech-to-build-a-mean-load-shedder/" target="_blank" rel="noopener">Cinnamon: Using Century Old Tech to Build a Mean Load Shedder</a>: Uber Engineering, 2023-11 (6 tiers × 128 cohorts, queue timeout at 33% of request timeout, about 1 microsecond overhead, goodput 1,302 at 2,000 RPS)</li>
      </ol>
    </section>
  </div>
</template>

<script setup lang="ts">
// Load-shedding lab: a time-stepped model of one server with a fixed worker pool.
// Lane 0 queues every request in arrival order (no limit).
// Lane 1 sheds by priority on an estimated queue wait and drops requests that can no longer finish in time.
const WORKERS = 20, SVC = 100, CAP = Math.round(WORKERS * 1000 / SVC)
const QCAP = 4000, SUB = 5, HIST = 60, SPIKE_S = 15, SPIKE_X = 12, WIN = 5
const MULT = [4, 2, 1]
const CLASSES = [
  { id: 'crit', name: 'Critical', share: 0.3, color: '--c-1', glyph: '●' },
  { id: 'deg', name: 'Degraded', share: 0.3, color: '--c-5', glyph: '■' },
  { id: 'bulk', name: 'Bulk', share: 0.4, color: '--c-6', glyph: '▲' },
]
const LANES = [
  { id: 'fifo', name: 'No shedding: one queue, arrival order', color: '--c-2' },
  { id: 'prio', name: 'Prioritized shedding', color: '--c-3' },
]
const DASH = ['6 3', '']
const cfg = reactive({ load: 80, timeout: 1000, thr: 50 })
const running = ref(true)
const simSec = ref(0)
const spike = ref(false)
const spikeLeft = ref(0)

const pct = (x: number) => Math.round(x * 100) + '%'
const num = (x: number) => Math.round(x).toLocaleString('en')
const fmtMs = (ms: number) => (ms < 1000 ? Math.round(ms) + ' ms' : (ms / 1000).toFixed(1) + ' s')

interface View { crit: string, bulk: string, good: string, waste: string, extra: string, aria: string, critBad: boolean, critGood: boolean, goodBad: boolean, wasteBad: boolean, pill: { text: string, cls: string } }
const blankView = (): View => ({ crit: '–', bulk: '–', good: '0', waste: '0%', extra: '–', aria: '', critBad: false, critGood: false, goodBad: false, wasteBad: false, pill: { text: 'warming up', cls: 'ok' } })
const views = reactive<View[]>(LANES.map(blankView))

function mulberry(s: number) {
  return () => { s = (s + 0x6D2B79F5) | 0; let t = Math.imul(s ^ (s >>> 15), 1 | s); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296 }
}
let rnd = mulberry(11)
let t = 0

interface Req { c: number, arr: number, gone: boolean }
interface Worker { r: Req, end: number, dur: number }
interface Bucket { ok: number[], fail: number[], shed: number[], busy: number, waste: number }
const newBucket = (): Bucket => ({ ok: [0, 0, 0], fail: [0, 0, 0], shed: [0, 0, 0], busy: 0, waste: 0 })
interface Particle { c: number, t0: number, x: number }

// A FIFO with a moving head, compacted now and then.
class Fifo {
  a: Req[] = []; h = 0; off = 0 // off: items removed from the array start by compaction
  get size() { return this.a.length - this.h }
  push(r: Req) { this.a.push(r) }
  peek() { return this.h < this.a.length ? this.a[this.h]! : undefined }
  shift() { const r = this.a[this.h++]; if (this.h > 4096) { this.off += this.h; this.a = this.a.slice(this.h); this.h = 0 } return r }
  at(k: number) { return this.a[this.h + k] }
}

class Lane {
  idx: number
  queues: Fifo[]
  workers: (Worker | null)[] = Array.from({ length: WORKERS }, () => null)
  cur: Bucket = newBucket()
  buckets: Bucket[] = []
  hist: (number | null)[] = []
  lat: number[] = []
  parts: Particle[] = []
  expPtr = 0 // lane 0: absolute index up to which waiting requests are marked as given up
  cv: HTMLCanvasElement | null = null
  constructor(idx: number) { this.idx = idx; this.queues = idx === 0 ? [new Fifo()] : [new Fifo(), new Fifo(), new Fifo()] }
  qlen() { return this.queues.reduce((s, q) => s + q.size, 0) }
  estWait(c: number) { let n = 0; for (let k = 0; k <= c; k++) n += this.queues[k]!.size; return n * SVC / WORKERS }
  fail(r: Req) { this.cur.fail[r.c]!++ }
  shed(r: Req) { this.cur.shed[r.c]!++; if (this.parts.length < 90) this.parts.push({ c: r.c, t0: t, x: rnd() }) }
  arrive(r: Req) {
    if (this.idx === 0) {
      if (this.queues[0]!.size >= QCAP) { this.fail(r); return } // connection refused when the buffer is full
      this.queues[0]!.push(r)
    } else {
      if (this.estWait(r.c) > cfg.thr * MULT[r.c]!) { this.shed(r); return }
      this.queues[r.c]!.push(r)
    }
  }
  expire() {
    if (this.idx === 0) {
      // the client gives up, but the server does not know: the request stays in the queue
      const q = this.queues[0]!
      let k = Math.max(this.expPtr - q.off, q.h)
      while (k < q.a.length && q.a[k]!.arr + cfg.timeout < t) { const r = q.a[k]!; r.gone = true; this.fail(r); k++ }
      this.expPtr = k + q.off
    } else {
      for (const q of this.queues) { while (q.size && t - q.peek()!.arr > cfg.timeout) this.shed(q.shift()!) }
    }
  }
  next(): Req | undefined {
    if (this.idx === 0) { const q = this.queues[0]!; return q.size ? q.shift() : undefined }
    for (const q of this.queues) {
      while (q.size) {
        const r = q.shift()!
        if (t - r.arr + SVC > cfg.timeout) { this.shed(r); continue } // cannot finish in time: drop before doing work
        return r
      }
    }
    return undefined
  }
  tick() {
    for (let w = 0; w < WORKERS; w++) {
      const k = this.workers[w]
      if (k && k.end <= t) {
        const r = k.r, late = k.end - r.arr > cfg.timeout
        if (r.gone || late) { this.cur.waste += k.dur; if (!r.gone) this.fail(r) } else { this.cur.ok[r.c]!++; if (r.c === 0) { this.lat.push(k.end - r.arr); if (this.lat.length > 400) this.lat.shift() } }
        this.workers[w] = null
      }
      if (!this.workers[w]) {
        const r = this.next()
        if (r) { const dur = SVC * (0.7 + 0.6 * rnd()); this.workers[w] = { r, end: t + dur, dur } }
      }
      if (this.workers[w]) this.cur.busy += SUB
    }
  }
  roll() {
    this.buckets.push(this.cur); if (this.buckets.length > WIN) this.buckets.shift()
    const okc = this.cur.ok[0]!, tot = okc + this.cur.fail[0]! + this.cur.shed[0]!
    this.hist.push(tot ? okc / tot : null); if (this.hist.length > HIST) this.hist.shift()
    this.cur = newBucket()
  }
  view(): View {
    const B = this.buckets.length ? this.buckets : [this.cur]
    const sum = (f: (b: Bucket) => number) => B.reduce((s, b) => s + f(b), 0)
    const rate = (c: number) => { const ok = sum(b => b.ok[c]!), all = ok + sum(b => b.fail[c]! + b.shed[c]!); return all ? ok / all : null }
    const cr = rate(0), br = rate(2), dr = rate(1)
    const good = sum(b => b.ok[0]! + b.ok[1]! + b.ok[2]!) / B.length
    const busy = sum(b => b.busy), waste = busy ? sum(b => b.waste) / busy : 0
    const shed = sum(b => b.shed[0]! + b.shed[1]! + b.shed[2]!) / B.length
    const s = [...this.lat].sort((a, b) => a - b), p95 = s.length ? s[Math.floor(s.length * 0.95)]! : 0
    const show = (x: number | null) => (x === null ? '–' : (x * 100).toFixed(x > 0.995 && x < 1 ? 1 : 0) + '%')
    const extra = `Degraded success: ${show(dr)} · Queue: ${num(this.qlen())} · ${this.idx === 0 ? 'Est. wait: ' + fmtMs(this.qlen() * SVC / WORKERS) : 'Shed: ' + num(shed) + '/s'} · Critical p95: ${s.length ? fmtMs(p95) : '–'}`
    const collapsed = good < CAP * 0.5 && (cr ?? 1) < 0.5
    const pill = collapsed ? { text: 'collapsed', cls: 'bad' } : (cr ?? 1) >= 0.99 ? { text: 'critical protected', cls: 'ok' } : { text: 'degrading', cls: 'warn' }
    return { crit: show(cr), bulk: show(br), good: num(good), waste: Math.round(waste * 100) + '%', extra, critBad: cr !== null && cr < 0.9, critGood: cr !== null && cr >= 0.99, goodBad: good < CAP * 0.5 && this.qlen() > 0, wasteBad: waste > 0.2, pill, aria: `Critical success ${show(cr)}, goodput ${num(good)} per second, ${num(this.qlen())} waiting.` }
  }
}

let lanes: Lane[] = []
const acc = [0, 0, 0]
let nextRoll = 1000, spikeEnd = 0, epoch = 0
const spikeHist: boolean[] = []
function newLanes() {
  const old = lanes
  lanes = LANES.map((_, i) => new Lane(i))
  lanes.forEach((l, i) => { l.cv = old[i]?.cv ?? cvs[i] ?? null })
}
function step(dt: number) {
  const end = t + dt
  while (t + SUB <= end + 1e-9) {
    t += SUB
    const base = CAP * cfg.load / 100
    CLASSES.forEach((c, k) => {
      const r = base * c.share * (k === 2 && spike.value ? SPIKE_X : 1)
      acc[k]! += r * SUB / 1000
      while (acc[k]! >= 1) { acc[k]! -= 1; const arr = t - rnd() * SUB; lanes.forEach(l => l.arrive({ c: k, arr, gone: false })) }
    })
    for (const l of lanes) { l.expire(); l.tick() }
    if (spike.value && t >= spikeEnd) spike.value = false
    while (t >= nextRoll) { lanes.forEach(l => l.roll()); spikeHist.push(spike.value); if (spikeHist.length > HIST) spikeHist.shift(); nextRoll += 1000 }
  }
  if (spike.value) spikeLeft.value = Math.max(0, Math.ceil((spikeEnd - t) / 1000))
  for (const l of lanes) l.parts = l.parts.filter(p => t - p.t0 < 900)
}
function startSpike() { spike.value = true; spikeEnd = t + SPIKE_S * 1000; spikeLeft.value = SPIKE_S }
function resetAll() {
  epoch++; rnd = mulberry(11 + epoch); t = 0; acc.fill(0); nextRoll = 1000
  spike.value = false; spikeHist.length = 0; simSec.value = 0
  newLanes(); LANES.forEach((_, i) => { views[i] = blankView() })
}

const cvs: (HTMLCanvasElement | null)[] = []
function setCv(el: unknown, i: number) { cvs[i] = (el as HTMLCanvasElement) || null; if (lanes[i]) lanes[i]!.cv = cvs[i]! }
const cvChart = ref<HTMLCanvasElement>()
newLanes()

interface Cols { ink: string, muted: string, line: string, surface: string, sunk: string, bad: string, ok: string, spark: string, cls: string[], lane: string[], fm: string }
const fallback: Cols = { ink: '#111', muted: '#666', line: '#ccc', surface: '#fff', sunk: '#f3f3f3', bad: '#c33', ok: '#15803d', spark: '#d97706', cls: ['#4f46e5', '#0e8f8a', '#be3a8f'], lane: ['#d97706', '#15803d'], fm: 'monospace' }
let cols: Cols = fallback
function readColors() {
  const cs = getComputedStyle(document.documentElement), g = (n: string) => cs.getPropertyValue(n).trim()
  cols = { ink: g('--ink') || fallback.ink, muted: g('--muted') || fallback.muted, line: g('--line') || fallback.line, surface: g('--surface') || fallback.surface, sunk: g('--sunk') || fallback.sunk, bad: g('--bad') || fallback.bad, ok: g('--ok') || fallback.ok, spark: g('--spark') || fallback.spark, cls: CLASSES.map((c, i) => g(c.color) || fallback.cls[i]!), lane: LANES.map((l, i) => g(l.color) || fallback.lane[i]!), fm: g('--f-mono') || fallback.fm }
}
function fit(cv: HTMLCanvasElement) {
  const dpr = window.devicePixelRatio || 1, w = cv.clientWidth, h = cv.clientHeight
  if (!w || !h) return null
  if (cv.width !== Math.round(w * dpr) || cv.height !== Math.round(h * dpr)) { cv.width = Math.round(w * dpr); cv.height = Math.round(h * dpr) }
  const ctx = cv.getContext('2d')!
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0); ctx.clearRect(0, 0, w, h)
  return { ctx, w, h }
}
function shape(ctx: CanvasRenderingContext2D, c: number, x: number, y: number, r: number) {
  ctx.fillStyle = cols.cls[c]!
  ctx.beginPath()
  if (c === 0) ctx.arc(x, y, r, 0, Math.PI * 2)
  else if (c === 1) ctx.rect(x - r * 0.9, y - r * 0.9, r * 1.8, r * 1.8)
  else { ctx.moveTo(x, y - r * 1.1); ctx.lineTo(x + r * 1.1, y + r * 0.9); ctx.lineTo(x - r * 1.1, y + r * 0.9); ctx.closePath() }
  ctx.fill()
}
function drawLane(l: Lane) {
  if (!l.cv) return
  const f = fit(l.cv); if (!f) return
  const { ctx, w, h } = f, c = cols
  const narrow = w < 520
  ctx.font = `14px ${c.fm}`; ctx.textBaseline = 'alphabetic'; ctx.textAlign = 'left'
  // queue area
  const qx = 8, qy = 26, qw = narrow ? w * 0.5 : w * 0.56, qh = h - qy - 26
  ctx.fillStyle = c.muted
  ctx.fillText(narrow ? 'Queue' : 'Queue (next to be served at right)', qx, 16)
  ctx.strokeStyle = c.line; ctx.lineWidth = 1; ctx.strokeRect(qx, qy, qw, qh)
  const cell = 11, colsN = Math.max(1, Math.floor((qw - 8) / cell)), rowsN = Math.max(1, Math.floor((qh - 8) / cell)), slots = colsN * rowsN
  const order: number[] = []
  if (l.idx === 0) { const q = l.queues[0]!; for (let k = 0; k < Math.min(slots, q.size); k++) order.push(q.at(k)!.c) }
  else { for (const q of l.queues) for (let k = 0; k < q.size && order.length < slots; k++) order.push(q.at(k)!.c) }
  order.forEach((cl, k) => {
    const col = colsN - 1 - (k % colsN), row = Math.floor(k / colsN)
    shape(ctx, cl, qx + 4 + col * cell + cell / 2, qy + 4 + row * cell + cell / 2, 3.6)
  })
  const qn = l.qlen()
  ctx.fillStyle = qn > slots ? c.bad : c.muted
  ctx.fillText(qn > slots && !narrow ? `${num(qn)} waiting (+${num(qn - slots)} not shown)` : `${num(qn)} waiting`, qx, h - 8)
  // shed particles fall out of the queue entrance
  for (const p of l.parts) {
    const a = (t - p.t0) / 900
    ctx.globalAlpha = Math.max(0, 1 - a)
    shape(ctx, p.c, qx + 6 + p.x * 40, qy + qh * a + 6, 3.6)
  }
  ctx.globalAlpha = 1
  // workers
  const wx = qx + qw + (narrow ? 14 : 24), ww = w - wx - 8
  ctx.fillStyle = c.muted
  ctx.fillText(`${WORKERS} workers`, wx, 16)
  const per = narrow ? 4 : 5, rows = Math.ceil(WORKERS / per)
  const gw = ww / per, gh = Math.min(28, qh / rows)
  for (let k = 0; k < WORKERS; k++) {
    const x = wx + (k % per) * gw, y = qy + Math.floor(k / per) * gh
    ctx.strokeStyle = c.line; ctx.strokeRect(x + 1, y + 1, gw - 4, gh - 4)
    const wk = l.workers[k]
    if (!wk) continue
    const cx = x + gw / 2 - 1, cy = y + gh / 2 - 1
    const doomed = wk.r.gone || wk.end - wk.r.arr > cfg.timeout
    shape(ctx, wk.r.c, cx, cy, Math.min(7, gh / 3))
    if (doomed) {
      ctx.strokeStyle = c.bad; ctx.lineWidth = 2
      const s = Math.min(gw, gh) / 2 - 4
      ctx.beginPath(); ctx.moveTo(cx - s, cy - s); ctx.lineTo(cx + s, cy + s); ctx.moveTo(cx + s, cy - s); ctx.lineTo(cx - s, cy + s); ctx.stroke()
      ctx.lineWidth = 1
    }
  }
  const busy = l.workers.filter(Boolean).length, wasted = l.workers.filter(k => k && (k.r.gone || k.end - k.r.arr > cfg.timeout)).length
  ctx.fillStyle = wasted > WORKERS / 2 ? c.bad : c.muted
  ctx.fillText(narrow ? `${busy} busy · ${wasted} ×` : `${busy} busy · ${wasted} wasted`, wx, h - 8)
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
.ctl small { color: var(--muted); font-size: .875rem; line-height: 1.35; }
.btns { flex-wrap: wrap; }
.lbtn:disabled { opacity: .75; cursor: default; }
.lbtn[aria-pressed="true"] { background: var(--signal-soft); border-color: var(--signal); color: var(--signal); }
.legend i.sq, .ls-lane-head i.sq { width: 14px; height: 14px; border-radius: 3px; display: inline-block; margin-right: 6px; }
.legend b.shape { font-size: 1rem; margin-right: 6px; line-height: 1; }
.legend b.shape.x { color: var(--bad); font-family: var(--f-mono); font-size: 1.1rem; }
.legend i.band { background: color-mix(in srgb, var(--spark) 20%, transparent); border: 1px solid var(--line); }
.legend svg { margin-right: 6px; }
.ls-lanes { display: grid; grid-template-columns: 1fr; gap: 14px; }
@container (min-width: 1000px) { .ls-lanes { grid-template-columns: 1fr 1fr; } }
.ls-lane { border: 1px solid var(--line); border-radius: var(--r-md); padding: 14px; display: flex; flex-direction: column; gap: 10px; min-width: 0; background: var(--bg); }
.ls-lane-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
.ls-lane-head h3 { font-size: 1.05rem; display: inline-flex; align-items: center; }
.ls-lane canvas { height: 190px; }
.ls-line { font-size: .9rem; color: var(--muted); }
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
.prow { display: grid; grid-template-columns: 190px 1fr; gap: 12px; padding: 12px 0; border-bottom: 1px solid var(--line); }
.prow:last-child { border-bottom: 0; }
.prow b { font-family: var(--f-mono); font-size: .875rem; color: var(--signal); font-weight: 500; }
@media (max-width: 520px) { .prow { grid-template-columns: 1fr; gap: 2px; } }
.recap { background: var(--ink); color: var(--bg); border-radius: var(--r-md); padding: 22px; display: flex; flex-direction: column; gap: 12px; }
.recap h2 { color: var(--bg); }
</style>
