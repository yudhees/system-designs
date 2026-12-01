<!-- sdl:title: Circuit Breakers -->
<!-- sdl:topic: Resilience -->
<template>
  <div class="labdoc">
    <header class="hero">
      <div class="eyebrow">System Design Lab · 2026-12-01 · Resilience</div>
      <h1>Circuit breakers: stop waiting for a service that is not coming back</h1>
      <p class="hook">A worker that served 5 requests a second dropped to half a request a second. Nothing had crashed. It was just waiting on a dead dependency, 2 seconds at a time.</p>
      <div class="tldr">
        <b class="tag">TL;DR</b>
        <p>When a service you call gets slow or dies, every request that calls it sits and waits for a timeout. Your servers run out of workers and your whole app goes down with it.</p>
        <p>A <b>circuit breaker</b> counts failures. After a few in a row it <b>stops calling for a while</b> and returns a fallback at once. Now and then it lets <b>one test call</b> through to see if the service is back. Get its settings wrong and it can still cost you everything.</p>
      </div>
    </header>

    <section>
      <div class="eyebrow">The real-world problem</div>
      <h2>Shopify: the breaker was on, the math said outage</h2>
      <p>Shopify keeps user sessions in a data store (Redis, in their case) that many web workers call on every request. They wrap those calls in circuit breakers from their own open-source library. In 2020-02, engineer Damian Polan published what he found when he did the math on their settings.</p>
      <div class="story">
        <div class="beat"><span class="lbl">What happened</span><p>When the data store is down, every connection attempt waits for its timeout. In his example each timeout is <b>2 seconds</b>. A worker doing <b>5 requests per second</b> drops to <b>half a request per second</b>: a <b>tenfold</b> loss of throughput.</p></div>
        <div class="beat"><span class="lbl">What broke</span><p>Breakers fixed the waiting, but not fully. A worker had <b>2 threads</b> and talked to <b>42 data store instances</b>, each with its own breaker. Timeout 0.25 s, open after <b>3 errors</b>, stay open <b>2 s</b>, then one test call with a 0.25 s timeout. Every instance kept re-testing a dead server. The equation said workers needed <b>263% extra capacity</b> just to absorb that waiting. His target: <b>under 30%</b>.</p></div>
        <div class="beat"><span class="lbl">What they changed</span><p>Two numbers. The test-call timeout dropped to <b>50 ms</b>, because 99% of normal requests finish under 50 ms. The open time went up to <b>30 seconds</b>, so dead instances are tested far less often.</p></div>
        <div class="beat"><span class="lbl">What improved</span><p>The extra capacity needed fell from <b>263% to 4%</b>. In his words, "the difference between complete outage and a slight delay." A live test closely matched what the equation predicted.</p></div>
      </div>
      <div class="callout c-num"><span class="tag">Real numbers from the same analysis</span>
        <ul>
          <li><b>Opening takes time.</b> With 40 instances, a 1 s timeout and 3 errors to open, it takes <b>around 2 minutes</b> to open every breaker.</li>
          <li><b>False alarms are rare.</b> With a normal timeout rate of 0.1% and 3 errors to open, the chance of a false open is about <b>0.0000001%</b>.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">The concept</div>
      <h2>A shop clerk on hold</h2>
      <p>A shop calls a supplier for every order. One day the supplier stops answering. Without a rule, every clerk sits on hold for a full minute, and customers queue out of the door.</p>
      <div class="analogy">
        <div class="tile"><span class="t">Closed (normal)</span><p>Clerks call the supplier as usual. Someone counts unanswered calls.</p></div>
        <div class="tile"><span class="t">Open (stop calling)</span><p>After 3 unanswered calls in a row, a note goes on the wall: "Supplier down. Do not call until 10:05." Clerks tell customers "no delivery date yet" right away.</p></div>
        <div class="tile"><span class="t">Half-open (one test)</span><p>At 10:05, one clerk makes one short call. Answered twice? Remove the note. No answer? New note, new time.</p></div>
      </div>
      <ul>
        <li><b>Dependency</b>: another service your request calls, like a reviews service or a payment provider.</li>
        <li><b>Timeout</b>: the longest you wait for an answer before you give up.</li>
        <li><b>Fallback</b>: what you return when you skip the call, for example the page without reviews.</li>
        <li><b>Open time</b>: how long the breaker stays open before it tests again.</li>
        <li><b>Test-call timeout</b>: the timeout for that single half-open test. It can be shorter than the normal timeout.</li>
      </ul>

      <div class="callout c-key"><span class="tag">Key idea</span>
        <p>Timeouts limit how long <b>one</b> request waits. A breaker limits how many requests wait <b>at all</b>. A slow failure is worse than a fast one, because waiting holds a worker that could serve someone else.</p></div>

      <div class="tbl"><table>
        <thead><tr><th>Tool</th><th>What it stops</th><th>What it costs</th><th>How it fails</th></tr></thead>
        <tbody>
          <tr><td><b>Timeout only</b></td><td>Endless waiting</td><td>Nothing extra</td><td class="t-bad">Every request still waits the full timeout</td></tr>
          <tr><td><b>Retries</b></td><td>Short blips</td><td>More calls</td><td class="t-bad">Multiplies load on a sick service</td></tr>
          <tr><td><b>Circuit breaker</b></td><td>Waiting on a dead service</td><td>State per dependency; a fallback</td><td class="t-meh">Wrong settings; one breaker for a sharded service</td></tr>
          <tr><td><b>Bulkhead</b><br><small>cap concurrent calls per dependency</small></td><td>One dependency using every worker</td><td>Some requests rejected early</td><td class="t-meh">Cap too low wastes capacity</td></tr>
          <tr><td><b>Load shedding</b></td><td>Queues growing without limit</td><td>Some users get a fast error</td><td class="t-good">Fails visibly, recovers fast</td></tr>
        </tbody>
      </table></div>

      <div class="callout c-gotcha"><span class="tag">Gotchas</span>
        <ul>
          <li><b>One breaker for a sharded service.</b> If one shard (one slice of the data) is sick, a single shared breaker trips for everyone. Marc Brooker: "Circuit breakers are designed to turn partial failures into complete failures." Keep one breaker per shard or per host.</li>
          <li><b>Test calls are not free.</b> Each half-open test waits a full test-call timeout. Many breakers times frequent tests can use up your workers, as in the Shopify math.</li>
          <li><b>Open time is a trade-off.</b> Longer means fewer wasted tests, but slower recovery and longer outages after a false alarm.</li>
          <li><b>No fallback, little gain.</b> A breaker that only returns an error faster still breaks the page. Decide what "good enough" looks like without the dependency.</li>
        </ul></div>
    </section>

    <section id="lab">
      <div class="intro">
        <div class="eyebrow">Interactive lab</div>
        <h2>Break the reviews service</h2>
        <p><b>Try this:</b> take the reviews service down and keep the product page fast, without wasting your workers on test calls.</p>
        <p class="hint">An online store's product page calls a reviews service. Both lanes get the exact same visitors. Each lane has 16 workers. A page takes 20 ms of its own work plus a reviews call (about 40 ms when healthy). Reviews are split over several shards, and the right lane has one breaker per shard. A visitor gives up after waiting 3 s in the queue.</p>
      </div>
      <div class="bench">
        <div class="controls">
          <div class="btns">
            <button type="button" :class="['lbtn', outage ? '' : 'primary']" @click="toggleOutage">{{ outage ? 'Fix the reviews service' : 'Break the reviews service' }}</button>
          </div>
          <div class="ctl"><span class="lbl">How it breaks</span>
            <div class="seg" role="group" aria-label="Failure type">
              <button type="button" :aria-pressed="cfg.kind === 'hang'" @click="cfg.kind = 'hang'">Hangs</button>
              <button type="button" :aria-pressed="cfg.kind === 'fast'" @click="cfg.kind = 'fast'">Fails fast</button>
            </div><small>Hangs: calls wait until the timeout. Fails fast: calls get an error in 5 ms.</small></div>
          <div class="ctl"><label for="cb-traffic">Visitors <output>{{ cfg.traffic }}/s</output></label><input id="cb-traffic" v-model.number="cfg.traffic" type="range" min="50" max="250" step="10"><small>Healthy capacity is about 266 pages per second.</small></div>
          <div class="ctl"><label for="cb-timeout">Call timeout <output>{{ cfg.timeout }} ms</output></label><input id="cb-timeout" v-model.number="cfg.timeout" type="range" min="250" max="3000" step="250"><small>Both lanes use it for normal calls.</small></div>
          <div class="ctl"><span class="lbl">Reviews shards</span>
            <div class="seg" role="group" aria-label="Number of shards">
              <button v-for="n in [1, 10, 40]" :key="n" type="button" :aria-pressed="cfg.shards === n" @click="setShards(n)">{{ n }}</button>
            </div><small>All shards fail together in this outage. Each has its own breaker.</small></div>
          <div class="ctl"><label for="cb-thr">Failures before it opens <output>{{ cfg.threshold }}</output></label><input id="cb-thr" v-model.number="cfg.threshold" type="range" min="1" max="10" step="1"><small>Failures in a row on one shard.</small></div>
          <div class="ctl"><label for="cb-open">Open time <output>{{ cfg.openSec }} s</output></label><input id="cb-open" v-model.number="cfg.openSec" type="range" min="1" max="30" step="1"><small>How long to skip calls before one test call. Closing needs 2 good tests.</small></div>
          <div class="ctl"><label for="cb-half">Test-call timeout <output>{{ cfg.halfMs }} ms</output></label><input id="cb-half" v-model.number="cfg.halfMs" type="range" min="50" max="2000" step="50"><small>The timeout for the half-open test only.</small></div>
          <div class="btns">
            <button type="button" class="lbtn" :aria-pressed="!running" @click="running = !running">{{ running ? 'Pause' : 'Play' }}</button>
            <button type="button" class="lbtn" @click="resetAll">Reset</button>
          </div>
        </div>
        <div class="scope">
          <div class="scope-head">
            <div class="legend">
              <span><i class="sq" style="background:var(--ok)"></i>worker doing useful work</span>
              <span><i class="sq striped"></i>worker stuck on a failing call</span>
              <span><i class="sq ring"></i>half-open test call</span>
              <span><i class="sq" style="background:var(--sunk);border:1px solid var(--line)"></i>idle</span>
            </div>
            <span class="clock">t = {{ simSec.toFixed(0) }} s · reviews: <b :class="outage ? 't-bad' : 't-good'">{{ outage ? (cfg.kind === 'hang' ? 'down (hanging)' : 'down (errors)') : 'healthy' }}</b></span>
          </div>
          <div class="cb-lanes">
            <div v-for="(l, i) in LANES" :key="l.id" class="cb-lane">
              <div class="cb-lane-head"><h3><i class="sq" :style="{ background: 'var(' + l.color + ')' }"></i>{{ l.name }}</h3><span :class="['pill', views[i]!.pill.cls]">{{ views[i]!.pill.text }}</span></div>
              <canvas :ref="el => setCv(el, i)" role="img" :aria-label="'Worker and queue state for ' + l.name"></canvas>
              <p class="cb-qline">Queue: <b>{{ views[i]!.queue }}</b> waiting · Calls to reviews: <b>{{ views[i]!.calls }}</b>/s</p>
              <div v-if="i === 1" class="cb-shards" :aria-label="'Breaker states: ' + views[i]!.counts">
                <span v-for="(s, k) in views[i]!.shards" :key="k" :class="['cb-sh', 'st-' + s]" :title="'Shard ' + (k + 1) + ': ' + s">{{ s === 'open' ? '×' : s === 'half' ? '?' : '' }}</span>
                <small>{{ views[i]!.counts }}</small>
              </div>
              <div class="stats">
                <div class="stat"><span class="v">{{ views[i]!.ok }}</span><span class="k">Pages served /s</span></div>
                <div :class="['stat', { alert: views[i]!.failBad }]"><span class="v">{{ views[i]!.fail }}</span><span class="k">Visitors who gave up</span></div>
                <div :class="['stat', { alert: views[i]!.p95Bad }]"><span class="v">{{ views[i]!.p95 }}</span><span class="k">P95 page time</span></div>
                <div :class="['stat', { alert: views[i]!.wasteBad }]"><span class="v">{{ views[i]!.waste }}</span><span class="k">Worker time wasted waiting</span></div>
              </div>
              <p class="cb-qline">Pages shown without reviews: <b>{{ views[i]!.degraded }}</b></p>
            </div>
          </div>
          <div class="chart">
            <h3>Pages served per second, last 60 s</h3>
            <div class="legend">
              <span v-for="(l, i) in LANES" :key="l.id"><svg width="26" height="8" aria-hidden="true"><line x1="0" y1="4" x2="26" y2="4" :stroke="'var(' + l.color + ')'" stroke-width="3" :stroke-dasharray="DASH[i]" /></svg>{{ l.name }}</span>
              <span><i class="sq band"></i>reviews service down</span>
            </div>
            <canvas ref="cvChart" role="img" aria-label="Line chart of pages served per second for both lanes over time"></canvas>
          </div>
          <div class="try">
            <h3>Try this</h3>
            <ol>
              <li>Press <b>Break the reviews service</b>. On the left, every worker gets stuck on a 1 s timeout. Capacity falls to about 16 pages a second, the queue fills and visitors give up. On the right, breakers open within a couple of seconds and pages keep loading, just without reviews.</li>
              <li>With the outage on, set <b>Reviews shards</b> to <b>40</b>. Now 40 breakers each send a 1 s test call every 2 s. That is about 20 workers' worth of waiting for 16 workers, so the breaker lane collapses too. This is the Shopify problem. Fix it like they did: <b>Test-call timeout 50 ms</b> and <b>Open time 30 s</b>. Wasted time drops near zero.</li>
              <li>Press <b>Fix the reviews service</b>. The left lane recovers once its queue drains. The right lane keeps hiding reviews until each shard's open time ends, up to 30 s. That is the price of a long open time. Then try <b>Fails fast</b>: the left lane copes fine. Breakers matter most when failures are slow.</li>
            </ol>
          </div>
        </div>
      </div>
    </section>

    <section id="solve">
      <div class="eyebrow">Solve it</div>
      <h2>The wallet home screen at evening peak</h2>
      <div class="scenario">
        <p><b>Scenario.</b> A mobile-payments wallet app loads its home screen from one API. That API calls five services: account balance, recent transactions, offers, exchange rates and loyalty points. Many users are on slow mobile networks.</p>
        <p>The offers service runs in 3 regions with 30 shards each. Last week, during the evening peak in one time zone, the offers service in that region started to hang. The home screen API ran out of workers, and users could not even see their balance. Retries in the mobile app made it worse.</p>
        <p><b>Design the protection so that one sick service never takes the balance screen down, and the system recovers on its own.</b></p>
      </div>
      <details><summary>Hint 1: not every dependency is equal</summary><div class="dbody"><p>Which calls can the screen live without? What is the fallback for each one? Balance is not the same as offers.</p></div></details>
      <details><summary>Hint 2: where do the breakers live?</summary><div class="dbody"><p>One breaker for "offers" would trip all 30 shards in all regions when one shard is sick. Think about scope.</p></div></details>
      <details><summary>Hint 3: count the waiting</summary><div class="dbody"><p>Breakers × test calls per second × test-call timeout = workers spent waiting. Keep that small even when every shard is down.</p></div></details>
      <details class="answer"><summary>Reveal the model answer</summary><div class="dbody">
        <ul>
          <li><b>Timeouts first</b>: set each call's timeout from its normal P99 latency (the time 99% of calls beat), not a default of several seconds. Give the whole screen a deadline, and pass the remaining time to each call.</li>
          <li><b>Fallbacks per dependency</b>: offers and loyalty points are optional, so hide the card. Exchange rates can come from a cache with the time shown. Balance gets the last known value marked "as of" a time in UTC, converted to local time on the device. Never show a guessed balance.</li>
          <li><b>Breaker scope</b>: one breaker per dependency, per region, per shard (or per host). A sick shard only hides offers for the users on that shard.</li>
          <li><b>Breaker settings</b>: open after a few failures in a row. Keep the test-call timeout close to normal P99, far below the regular timeout. Choose the open time so that (breakers × test-call timeout ÷ open time) stays a small share of workers. Close after 2 or more good tests.</li>
          <li><b>Bulkheads</b>: cap concurrent calls to each dependency, for example a few workers for offers. Even before a breaker opens, offers cannot use every worker.</li>
          <li><b>Retries</b>: no retries on optional calls when the breaker is open. The app uses backoff with jitter and a retry budget. The server can tell it "degraded, do not retry".</li>
          <li><b>Proof</b>: run the outage on purpose in a test region. Watch worker time spent waiting, home screen P95 latency and breaker state per shard. Alert on breakers that stay open.</li>
        </ul></div></details>
    </section>

    <section>
      <div class="eyebrow">In practice</div>
      <h2>Where this lives in real systems</h2>
      <div class="prac">
        <div class="prow"><b>Client libraries</b><p>Most resilience libraries offer a breaker with closed, open and half-open states. Check whether they let you set a separate test-call timeout and a "successes to close" count.</p></div>
        <div class="prow"><b>Service mesh and proxies</b><p>Sidecar proxies and load balancers often offer "outlier detection": they eject one bad host for a while. That is a breaker per host, which fits sharded systems well.</p></div>
        <div class="prow"><b>API gateway</b><p>A breaker at the edge protects backends from all clients at once. Return a clear "temporarily unavailable" status with a retry-after hint, so mobile apps back off.</p></div>
        <div class="prow"><b>Bulkheads</b><p>Separate worker pools or concurrency limits per dependency. They keep one slow call from using every worker, even before a breaker opens.</p></div>
        <div class="prow"><b>Testing</b><p>Inject slow responses, not only errors, in a test environment. Hanging calls are the failure that breakers exist for, and the one teams test least.</p></div>
      </div>
    </section>

    <section>
      <div class="eyebrow">Recap</div>
      <div class="recap">
        <h2>Remember this</h2>
        <ul>
          <li>A slow dependency is more dangerous than a dead one. Waiting holds your workers.</li>
          <li><b>A breaker stops calling after a few failures, returns a fallback, and tests now and then.</b></li>
          <li>Do the math: breakers × test-call timeout ÷ open time is waste you pay during an outage. Shopify cut it from 263% to 4%.</li>
          <li>Scope breakers per shard or host, or a partial failure becomes a total one.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">Sources</div>
      <h2>Read the originals</h2>
      <ol class="sources">
        <li><a href="https://shopify.engineering/circuit-breaker-misconfigured" target="_blank" rel="noopener">Your Circuit Breaker is Misconfigured</a>: Shopify Engineering, Damian Polan, 2020-02-18 (2 s timeout, 5 to 0.5 requests per second, 42 instances, 263% to 4% extra utilization, 50 ms and 30 s settings)</li>
        <li><a href="https://www.brooker.co.za/blog/2022/02/16/circuit-breakers.html" target="_blank" rel="noopener">Will circuit breakers solve my problems?</a>: Marc Brooker, 2022-02-16 (breakers in sharded and cell-based systems; the idea is commonly attributed to Michael Nygard's book "Release It!")</li>
      </ol>
    </section>
  </div>
</template>

<script setup lang="ts">
// Circuit breaker lab: one shared stream of page requests hits two lanes of 16 workers.
// Each page does 20 ms of its own work, then calls a sharded reviews service.
// Lane 0 relies on timeouts only. Lane 1 has one circuit breaker per shard.
type Kind = 'hang' | 'fast'
type St = 'closed' | 'open' | 'half'
const LANES = [
  { id: 'naive', name: 'Timeouts only', color: '--c-2', guard: false },
  { id: 'breaker', name: 'Circuit breaker per shard', color: '--c-3', guard: true },
]
const DASH = ['6 3', '']
const W = 16, OWN = 20, GIVEUP = 3000, QCAP = 300, WIN = 3000, HIST = 60, CLOSE_AFTER = 2
const cfg = reactive({ traffic: 150, timeout: 1000, shards: 10, threshold: 3, openSec: 2, halfMs: 1000, kind: 'hang' as Kind })
const outage = ref(false)
const running = ref(true)
const simSec = ref(0)

interface View { ok: string, fail: string, p95: string, waste: string, degraded: string, queue: number, calls: string, failBad: boolean, p95Bad: boolean, wasteBad: boolean, pill: { text: string, cls: string }, shards: St[], counts: string }
const blankView = (): View => ({ ok: '–', fail: '0%', p95: '–', waste: '0%', degraded: '0%', queue: 0, calls: '0', failBad: false, p95Bad: false, wasteBad: false, pill: { text: 'healthy', cls: 'ok' }, shards: Array(cfg.shards).fill('closed'), counts: '' })
const views = reactive<View[]>(LANES.map(blankView))

function mulberry(s: number) {
  return () => { s = (s + 0x6D2B79F5) | 0; let t = Math.imul(s ^ (s >>> 15), 1 | s); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296 }
}
const fmt = (ms: number) => (ms < 1000 ? Math.round(ms) + ' ms' : (ms / 1000).toFixed(1) + ' s')
const pct = (x: number) => (x < 10 ? x.toFixed(1) : x.toFixed(0)) + '%'

interface Job { at: number, shard: number, dep: number }
interface Br { st: St, fails: number, openedAt: number, probe: boolean, good: number }
interface Wk { busy: boolean, end: number, job: Job | null, callStart: number, called: boolean, fail: boolean, probe: boolean }
interface Done { t: number, lat: number, ok: boolean, degraded: boolean }

class Lane {
  guard: boolean
  wk: Wk[] = Array.from({ length: W }, () => ({ busy: false, end: 0, job: null, callStart: 0, called: false, fail: false, probe: false }))
  q: Job[] = []
  br: Br[] = []
  done: Done[] = []
  waste: { s: number, e: number }[] = []
  calls: number[] = []
  hist: number[] = []
  cv: HTMLCanvasElement | null = null
  constructor(guard: boolean) { this.guard = guard; this.resetBreakers() }
  resetBreakers() { this.br = Array.from({ length: cfg.shards }, () => ({ st: 'closed' as St, fails: 0, openedAt: 0, probe: false, good: 0 })) }
  start(w: Wk, job: Job, s: number) {
    w.busy = true; w.job = job; w.callStart = s + OWN; w.probe = false; w.called = true; w.fail = false
    let to = cfg.timeout
    if (this.guard) {
      const b = this.br[job.shard % this.br.length]!
      if (b.st === 'open' && w.callStart - b.openedAt >= cfg.openSec * 1000) { b.st = 'half'; b.probe = false; b.good = 0 }
      if (b.st === 'open' || (b.st === 'half' && b.probe)) { w.called = false; w.end = w.callStart; return }
      if (b.st === 'half') { b.probe = true; w.probe = true; to = cfg.halfMs }
    }
    this.calls.push(w.callStart)
    let dur: number
    if (!outage.value) { dur = Math.min(job.dep, to); w.fail = job.dep > to }
    else if (cfg.kind === 'hang') { dur = to; w.fail = true }
    else { dur = Math.min(5, to); w.fail = true }
    w.end = w.callStart + dur
    if (w.fail) this.waste.push({ s: w.callStart, e: w.end })
  }
  finish(w: Wk) {
    const t = w.end, job = w.job!
    this.done.push({ t, lat: t - job.at, ok: true, degraded: !w.called || w.fail })
    if (this.guard && w.called) {
      const b = this.br[job.shard % this.br.length]!
      if (w.probe) {
        b.probe = false
        if (w.fail) { b.st = 'open'; b.openedAt = t; b.fails = 0 } else if (++b.good >= CLOSE_AFTER) { b.st = 'closed'; b.fails = 0 }
      } else if (b.st === 'closed') {
        if (w.fail) { if (++b.fails >= cfg.threshold) { b.st = 'open'; b.openedAt = t } } else b.fails = 0
      }
    }
    w.busy = false; w.job = null
    while (this.q.length) {
      const j = this.q.shift()!
      if (t - j.at > GIVEUP) { this.done.push({ t: j.at + GIVEUP, lat: GIVEUP, ok: false, degraded: false }); continue }
      this.start(w, j, t); break
    }
  }
  advance(t: number) {
    for (;;) {
      let wi = -1, m = Infinity
      for (let k = 0; k < W; k++) { const w = this.wk[k]!; if (w.busy && w.end < m) { m = w.end; wi = k } }
      const qh = this.q[0], qe = qh ? qh.at + GIVEUP : Infinity
      if (qe <= t && qe < m) { this.q.shift(); this.done.push({ t: qe, lat: GIVEUP, ok: false, degraded: false }); continue }
      if (wi < 0 || m > t) return
      this.finish(this.wk[wi]!)
    }
  }
  arrive(job: Job) {
    this.advance(job.at)
    const w = this.wk.find(x => !x.busy)
    if (w) this.start(w, job, job.at)
    else if (this.q.length < QCAP) this.q.push(job)
    else this.done.push({ t: job.at, lat: 0, ok: false, degraded: false })
  }
  prune(t: number) {
    const lo = t - WIN
    let i = 0; while (i < this.done.length && this.done[i]!.t < lo) i++; if (i) this.done.splice(0, i)
    i = 0; while (i < this.calls.length && this.calls[i]! < lo) i++; if (i) this.calls.splice(0, i)
    this.waste = this.waste.filter(x => x.e >= lo)
  }
  okRate() { return this.done.filter(d => d.ok).length / (WIN / 1000) }
  view(t: number): View {
    this.prune(t)
    const lo = t - WIN
    const okN = this.done.filter(d => d.ok).length, failN = this.done.length - okN
    const lats = this.done.map(d => d.lat).sort((a, b) => a - b)
    const p95 = lats.length ? lats[Math.min(lats.length - 1, Math.floor(lats.length * 0.95))]! : 0
    let wasted = 0
    for (const x of this.waste) wasted += Math.max(0, Math.min(x.e, t) - Math.max(x.s, lo))
    const wastePct = (wasted / (W * WIN)) * 100
    const failPct = this.done.length ? (failN / this.done.length) * 100 : 0
    const degN = this.done.filter(d => d.ok && d.degraded).length
    const pill = failPct > 5 ? { text: 'overloaded', cls: 'bad' } : (p95 > 1000 || wastePct > 30) ? { text: 'struggling', cls: 'warn' } : { text: 'healthy', cls: 'ok' }
    const shards = this.br.map(b => (b.st === 'open' && t - b.openedAt >= cfg.openSec * 1000 ? 'half' : b.st))
    const c = { closed: 0, open: 0, half: 0 }; shards.forEach(s => c[s]++)
    return {
      ok: String(Math.round(okN / (WIN / 1000))), fail: pct(failPct), p95: lats.length ? fmt(p95) : '–', waste: pct(wastePct),
      degraded: okN ? pct((degN / okN) * 100) : '0%', queue: this.q.length, calls: String(Math.round(this.calls.length / (WIN / 1000))),
      failBad: failPct > 1, p95Bad: p95 > 1000, wasteBad: wastePct > 30, pill, shards,
      counts: `Closed ${c.closed} · Open ${c.open} · Half-open ${c.half}`,
    }
  }
}

let lanes: Lane[] = []
let arr = mulberry(7)
let t = 0, nextArr = 0, nextHist = 1000, epoch = 1
const outHist: boolean[] = []
function newLanes() {
  const old = lanes
  lanes = LANES.map(l => new Lane(l.guard))
  lanes.forEach((l, i) => { l.cv = old[i]?.cv ?? null })
}
function step(dt: number) {
  const end = t + dt
  while (nextArr <= end) {
    const job = { at: nextArr, shard: Math.floor(arr() * 40), dep: 20 - Math.log(1 - arr()) * 20 }
    for (const l of lanes) l.arrive(job)
    nextArr += -Math.log(1 - arr()) * 1000 / cfg.traffic
  }
  t = end
  for (const l of lanes) l.advance(t)
  while (t >= nextHist) {
    for (const l of lanes) { l.prune(t); l.hist.push(l.okRate()); if (l.hist.length > HIST) l.hist.shift() }
    outHist.push(outage.value); if (outHist.length > HIST) outHist.shift()
    nextHist += 1000
  }
}
function toggleOutage() { outage.value = !outage.value }
function setShards(n: number) { cfg.shards = n; for (const l of lanes) l.resetBreakers() }
function resetAll() {
  epoch++; arr = mulberry(7 + epoch); t = 0; nextArr = 0; nextHist = 1000; outage.value = false; outHist.length = 0
  newLanes(); LANES.forEach((_, i) => { views[i] = blankView() })
}
newLanes()

const cvs: (HTMLCanvasElement | null)[] = []
function setCv(el: unknown, i: number) { cvs[i] = (el as HTMLCanvasElement) || null; if (lanes[i]) lanes[i]!.cv = cvs[i]! }
const cvChart = ref<HTMLCanvasElement>()

interface Cols { ink: string, muted: string, line: string, sunk: string, surface: string, signal: string, ok: string, bad: string, lane: string[], fm: string }
const fallback: Cols = { ink: '#111', muted: '#666', line: '#ccc', sunk: '#eee', surface: '#fff', signal: '#44f', ok: '#2a7', bad: '#c33', lane: ['#d97706', '#15803d'], fm: 'monospace' }
let cols: Cols = fallback
function readColors() {
  const cs = getComputedStyle(document.documentElement), g = (n: string) => cs.getPropertyValue(n).trim()
  cols = { ink: g('--ink'), muted: g('--muted'), line: g('--line'), sunk: g('--sunk'), surface: g('--surface'), signal: g('--signal'), ok: g('--ok'), bad: g('--bad'), lane: LANES.map(l => g(l.color)), fm: g('--f-mono') || fallback.fm }
}
function fit(cv: HTMLCanvasElement) {
  const dpr = window.devicePixelRatio || 1, w = cv.clientWidth, h = cv.clientHeight
  if (!w || !h) return null
  if (cv.width !== Math.round(w * dpr) || cv.height !== Math.round(h * dpr)) { cv.width = Math.round(w * dpr); cv.height = Math.round(h * dpr) }
  const ctx = cv.getContext('2d')!
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0); ctx.clearRect(0, 0, w, h)
  return { ctx, w, h }
}
function drawLane(l: Lane) {
  if (!l.cv) return
  const f = fit(l.cv); if (!f) return
  const { ctx, w, h } = f, c = cols
  const qw = Math.max(40, w * 0.16), gw = w - qw - 16, cols8 = 8, rows = 2, gap = 6
  const cell = Math.min((gw - gap * (cols8 - 1)) / cols8, (h - 16 - gap) / rows)
  l.wk.forEach((wk, i) => {
    const x = (i % cols8) * (cell + gap), y = 8 + Math.floor(i / cols8) * (cell + gap)
    if (!wk.busy) { ctx.fillStyle = c.sunk; ctx.fillRect(x, y, cell, cell); ctx.strokeStyle = c.line; ctx.lineWidth = 1; ctx.strokeRect(x + 0.5, y + 0.5, cell - 1, cell - 1) }
    else if (wk.fail && t >= wk.callStart) {
      ctx.fillStyle = c.bad; ctx.fillRect(x, y, cell, cell)
      ctx.save(); ctx.beginPath(); ctx.rect(x, y, cell, cell); ctx.clip(); ctx.strokeStyle = c.surface; ctx.lineWidth = 3
      for (let d = -cell; d < cell; d += 9) { ctx.beginPath(); ctx.moveTo(x + d, y + cell); ctx.lineTo(x + d + cell, y); ctx.stroke() }
      ctx.restore()
      // remaining wait shown as a shrinking bar
      const span = wk.end - wk.callStart, left = span > 0 ? Math.max(0, (wk.end - t) / span) : 0
      ctx.fillStyle = c.ink; ctx.fillRect(x, y + cell - 5, cell * left, 5)
    } else { ctx.fillStyle = c.ok; ctx.fillRect(x, y, cell, cell) }
    if (wk.busy && wk.probe) { ctx.strokeStyle = c.signal; ctx.lineWidth = 3; ctx.strokeRect(x - 1.5, y - 1.5, cell + 3, cell + 3) }
  })
  // queue gauge
  const qx = w - qw, top = 8, ph = h - 16, fill = Math.min(1, l.q.length / QCAP)
  ctx.strokeStyle = c.line; ctx.lineWidth = 1; ctx.strokeRect(qx + 0.5, top + 0.5, qw - 1, ph - 1)
  ctx.fillStyle = fill > 0.5 ? c.bad : c.muted; ctx.fillRect(qx + 2, top + ph - 2 - (ph - 4) * fill, qw - 4, (ph - 4) * fill)
  ctx.fillStyle = c.ink; ctx.font = `600 14px ${c.fm}`; ctx.textAlign = 'center'
  ctx.fillText(String(l.q.length), qx + qw / 2, top + 18)
}
function drawChart() {
  const cv = cvChart.value; if (!cv) return
  const f = fit(cv); if (!f) return
  const { ctx, w, h } = f, c = cols
  const left = 46, right = 12, top = 10, bottom = 10, pw = w - left - right, ph = h - top - bottom
  const peak = Math.max(cfg.traffic * 1.2, ...lanes.flatMap(l => l.hist))
  const max = Math.max(100, Math.ceil(peak / 50) * 50)
  const y = (v: number) => top + ph - (Math.min(max, v) / max) * ph
  const xAt = (j: number, n: number) => left + pw * ((j + HIST - n) / (HIST - 1))
  ctx.fillStyle = c.bad; ctx.globalAlpha = 0.12
  outHist.forEach((o, j) => { if (o) { const x0 = xAt(j - 0.5, outHist.length), x1 = xAt(j + 0.5, outHist.length); ctx.fillRect(Math.max(left, x0), top, Math.min(x1, w - right) - Math.max(left, x0), ph) } })
  ctx.globalAlpha = 1
  ctx.font = `14px ${c.fm}`; ctx.textAlign = 'right'; ctx.lineWidth = 1
  for (let g = 0; g <= max; g += max / 4) {
    const gy = y(g); ctx.strokeStyle = c.line; ctx.beginPath(); ctx.moveTo(left, gy); ctx.lineTo(w - right, gy); ctx.stroke()
    ctx.fillStyle = c.muted; ctx.fillText(String(Math.round(g)), left - 6, gy + 5)
  }
  lanes.forEach((l, k) => {
    ctx.strokeStyle = c.lane[k]!; ctx.lineWidth = 2.5; ctx.setLineDash(DASH[k]!.split(' ').filter(Boolean).map(Number))
    ctx.beginPath()
    l.hist.forEach((v, j) => { const x = xAt(j, l.hist.length); if (j) ctx.lineTo(x, y(v)); else ctx.moveTo(x, y(v)) })
    ctx.stroke(); ctx.setLineDash([])
  })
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
  lanes.forEach((l, i) => { l.cv = cvs[i] ?? null })
  let last = performance.now()
  const frame = (now: number) => {
    if (stopped) return
    const dt = Math.min(100, now - last); last = now
    if (visible) {
      if (running.value) {
        step(dt)
        uiAcc += dt
        if (uiAcc >= 300) { uiAcc = 0; lanes.forEach((l, i) => { views[i] = l.view(t) }); simSec.value = t / 1000 }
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
.lbtn[aria-pressed="true"] { background: var(--signal-soft); border-color: var(--signal); color: var(--signal); }
.legend i.sq, .cb-lane-head i.sq { width: 14px; height: 14px; border-radius: 3px; display: inline-block; margin-right: 6px; }
.legend i.striped { background: repeating-linear-gradient(135deg, var(--bad) 0 4px, var(--surface) 4px 6px); }
.legend i.ring { border: 3px solid var(--signal); background: var(--ok); }
.legend i.band { background: color-mix(in srgb, var(--bad) 18%, transparent); border: 1px solid var(--line); }
.legend svg { margin-right: 6px; }
.cb-lanes { display: grid; grid-template-columns: 1fr; gap: 14px; }
@container (min-width: 1000px) { .cb-lanes { grid-template-columns: 1fr 1fr; } }
.cb-lane { border: 1px solid var(--line); border-radius: var(--r-md); padding: 14px; display: flex; flex-direction: column; gap: 10px; min-width: 0; background: var(--bg); }
.cb-lane-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
.cb-lane-head h3 { font-size: 1.05rem; display: inline-flex; align-items: center; }
.cb-lane canvas { height: 120px; }
.cb-qline { font-size: .9rem; color: var(--muted); }
.cb-qline b { color: var(--ink); font-family: var(--f-mono); font-weight: 500; }
.cb-shards { display: flex; flex-wrap: wrap; gap: 3px; align-items: center; }
.cb-shards small { font-size: .875rem; color: var(--muted); margin-left: 6px; font-family: var(--f-mono); }
.cb-sh { width: 20px; height: 20px; border-radius: 3px; font: 600 14px/20px var(--f-mono); text-align: center; color: var(--surface); }
.cb-sh.st-closed { background: var(--ok); }
.cb-sh.st-open { background: var(--bad); }
.cb-sh.st-half { background: var(--spark); }
.stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; }
@media (max-width: 520px) { .stats { grid-template-columns: repeat(2, 1fr); } }
.stat { background: var(--surface); border: 1px solid var(--line); border-radius: var(--r-sm); padding: 8px 10px; display: flex; flex-direction: column; min-width: 0; }
.stat .v { font-family: var(--f-mono); font-size: 1.15rem; font-weight: 500; font-variant-numeric: tabular-nums; white-space: nowrap; }
.stat .k { font-size: .875rem; color: var(--muted); line-height: 1.25; }
.stat.alert { border-color: var(--bad); }
.stat.alert .v { color: var(--bad); }
.chart { display: flex; flex-direction: column; gap: 8px; }
.chart canvas { height: 190px; border: 1px solid var(--line); border-radius: var(--r-md); background: var(--surface); }
.try { display: flex; flex-direction: column; gap: 10px; }
.try ol { margin: 0; padding-left: 1.3em; display: grid; gap: 8px; }
details.answer { border-color: var(--signal); }
.prac { display: grid; }
.prow { display: grid; grid-template-columns: 170px 1fr; gap: 12px; padding: 12px 0; border-bottom: 1px solid var(--line); }
.prow:last-child { border-bottom: 0; }
.prow b { font-family: var(--f-mono); font-size: .875rem; color: var(--signal); font-weight: 500; }
@media (max-width: 520px) { .prow { grid-template-columns: 1fr; gap: 2px; } }
.recap { background: var(--ink); color: var(--bg); border-radius: var(--r-md); padding: 22px; display: flex; flex-direction: column; gap: 12px; }
.recap h2 { color: var(--bg); }
</style>
