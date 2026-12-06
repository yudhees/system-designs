<!-- sdl:title: Head-of-Line Blocking in Message Queues -->
<!-- sdl:topic: Messaging -->
<template>
  <div class="labdoc">
    <header class="hero">
      <div class="eyebrow">System Design Lab · 2026-12-06 · Messaging</div>
      <h1>Head-of-line blocking: one slow message, a frozen queue</h1>
      <p class="hook">A partition in a message queue can move about 10,000 messages per second. Uber found theirs moving 1 per second. What was holding it back?</p>
      <div class="tldr">
        <b class="tag">TL;DR</b>
        <p>Most message queues split a topic into <b>partitions</b>, and a consumer handles each partition <b>one message at a time, in order</b>. So one slow or broken message stops every message behind it. This is <b>head-of-line blocking</b>.</p>
        <p>The fix is to keep <b>several messages in flight per partition</b>, save progress only up to the <b>oldest unfinished one</b>, and move messages that keep failing to a <b>dead letter queue</b>. The price: less strict ordering, and some messages run twice after a crash.</p>
      </div>
    </header>

    <section>
      <div class="eyebrow">The real-world problem</div>
      <h2>Uber: a billing queue limited by its slowest payment call</h2>
      <p>By 2021-08, more than <b>300 microservices</b> at Uber used Kafka (an open-source message queue) to pass messages between services. Over 5 years it had grown from <b>1 million to 12 million messages per second</b>. Then the team hit growing pains.</p>
      <div class="story">
        <div class="beat"><span class="lbl">The setup</span><p>Their example is a billing service. It reads trip events from a topic and calls a payment provider for each one. That call takes about <b>1 second</b>. The standard consumer reads one message per partition, processes it, and only moves on after it is "processed and committed".</p></div>
        <div class="beat"><span class="lbl">What broke</span><p>To handle <b>1,000 events per second</b>, they would need a <b>1,000-partition topic</b>. Each partition could carry about <b>10,000 messages per second</b>, but it would carry only 1. Even at a fast <b>100 ms</b> per call, one partition does only <b>10 messages per second</b>.</p><p>Worse, one slow provider delayed trips for a healthy provider in the same partition. A message that fails for good, or takes "a long time (e.g., 10 minutes)", blocks everything behind it.</p></div>
        <div class="beat"><span class="lbl">What they changed</span><p>They built a <b>Consumer Proxy</b>. It reads from the queue and pushes each message to the service separately, so many messages from one partition run in parallel. It saves progress (commits) "only when all previous messages have been acknowledged". A service can return an error code that sends a message to a <b>dead letter queue</b>, so progress can move past it.</p></div>
        <div class="beat"><span class="lbl">What improved</span><p>The number of service instances that can consume a topic is "not limited by the number of Kafka topic partitions anymore". The team reported <b>hundreds of services</b> already onboarded.</p></div>
      </div>
      <div class="callout c-num"><span class="tag">Real numbers: why "just add partitions" stops working</span>
        <ul>
          <li>Uber says a cluster can sustain about <b>200,000 topic partitions</b>. At 1,000 partitions per topic, that is only about <b>200 topics</b> per cluster.</li>
          <li>A consumer group reading a <b>4-partition</b> topic can spread work over <b>at most 4 instances</b>. Running a fifth instance adds nothing.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">The concept</div>
      <h2>The post office window with numbered tickets</h2>
      <p>A post office has 4 windows. Each window calls its tickets strictly in order, and one clerk serves one customer at a time. Most customers take 10 seconds.</p>
      <div class="analogy">
        <div class="tile"><span class="t">The problem</span><p>Customer 41 at window 2 has a strange parcel. It takes 20 minutes. Customers 42 to 90 wait, although each needs only 10 seconds.</p></div>
        <div class="tile"><span class="t">Add windows?</span><p>It helps a little, but each window still has one blocked line. And windows are expensive.</p></div>
        <div class="tile"><span class="t">Real fix</span><p>Several clerks per window serve the next tickets in parallel. A board shows "done up to ticket N", and it moves only when every earlier ticket is finished. A parcel that cannot be sent goes to a side desk.</p></div>
      </div>
      <ul>
        <li><b>Partition</b>: one ordered slice of a topic. Each message has a position number, its <b>offset</b>.</li>
        <li><b>Commit</b>: the consumer saves "I am done up to offset N". After a restart, it continues from there.</li>
        <li><b>Consumer lag</b>: messages written to the queue but not yet committed. Lag in <b>seconds</b> (age of the oldest waiting message) matters more than lag in messages.</li>
        <li><b>Poison message</b>: a message that fails every time, for example bad data.</li>
        <li><b>Dead letter queue (DLQ)</b>: a side queue for messages that keep failing, so they can be fixed and replayed later.</li>
      </ul>

      <div class="callout c-key"><span class="tag">Key idea</span>
        <p>One-at-a-time consuming makes a partition only as fast as <b>its slowest message</b>. Throughput per partition is <b>1 ÷ processing time</b>. Keeping <b>W messages in flight</b> multiplies that by W, as long as you commit only past messages that are truly finished.</p></div>

      <div class="tbl"><table>
        <thead><tr><th>Approach</th><th>Throughput</th><th>Ordering</th><th>How it fails</th></tr></thead>
        <tbody>
          <tr><td><b>One at a time per partition</b></td><td>Partitions ÷ call time</td><td>Strict</td><td class="t-bad">One slow or poison message freezes the partition</td></tr>
          <tr><td><b>More partitions</b></td><td>Grows with partitions</td><td>Strict</td><td class="t-meh">Partitions are a limited cluster resource; still blocks on poison</td></tr>
          <tr><td><b>Window in flight + out-of-order commit</b><br><small>commit only up to the oldest unfinished message</small></td><td>Partitions × window ÷ call time</td><td>None inside the window</td><td class="t-meh">Window fills behind one stuck message; done work runs again after a crash</td></tr>
          <tr><td><b>Parallel by key</b><br><small>in order per key, parallel across keys</small></td><td>Close to the window approach</td><td>Per key</td><td class="t-meh">One very busy key is still serial</td></tr>
          <tr><td><b>Retry queue + DLQ</b></td><td>Keeps the main line moving</td><td>The failed message leaves the line</td><td class="t-good">Fails visibly; someone must watch the DLQ</td></tr>
        </tbody>
      </table></div>

      <div class="callout c-gotcha"><span class="tag">Gotchas</span>
        <ul>
          <li><b>Commits are cumulative.</b> "Done up to 500" means 1 to 500 are all done. If 480 is still running, you cannot commit 490 to 500. They wait, finished but uncommitted.</li>
          <li><b>Uncommitted work runs twice.</b> After a crash, everything after the last commit is delivered again. Handlers must be <b>idempotent</b> (safe to run twice).</li>
          <li><b>The window has a size.</b> A message that takes 10 minutes still fills the window behind it. You need a timeout plus a DLQ, not just a bigger window.</li>
          <li><b>Ordering may matter.</b> "Refund" must not run before "charge" for the same order. If it matters, parallelise <b>by key</b>, not freely.</li>
        </ul></div>
    </section>

    <section id="lab">
      <div class="intro">
        <div class="eyebrow">Interactive lab</div>
        <h2>The payment events queue</h2>
        <p><b>Try this:</b> keep every partition's oldest unfinished message under 3 seconds while a payment provider slows down and a poison message arrives.</p>
        <p class="hint">An app writes one event per order to a topic. A consumer calls a payment provider for each event. Both lanes get exactly the same messages. The left lane handles one message per partition at a time. The right lane keeps a window of messages in flight per partition, commits only up to the oldest unfinished one, and dead-letters a message after {{ MAX_TRIES }} failed tries. The service behind it can run {{ CAP_CALLS }} calls at once.</p>
      </div>
      <div class="bench">
        <div class="controls">
          <div class="ctl"><label for="hl-rate">Incoming events <output>{{ cfg.rate }}/s</output></label><input id="hl-rate" v-model.number="cfg.rate" type="range" min="10" max="150" step="5"></div>
          <div class="ctl"><label for="hl-lat">Normal call time <output>{{ cfg.lat }} ms</output></label><input id="hl-lat" v-model.number="cfg.lat" type="range" min="50" max="300" step="10"><small>Each call varies by ±50%.</small></div>
          <div class="ctl"><span class="lbl">Partitions</span>
            <div class="seg" role="group" aria-label="Number of partitions">
              <button v-for="n in [4, 8]" :key="n" type="button" :aria-pressed="cfg.parts === n" @click="setParts(n)">{{ n }}</button>
            </div><small>Changing this restarts the lab.</small></div>
          <div class="ctl"><span class="lbl">One provider is slow</span>
            <div class="seg" role="group" aria-label="Slow provider">
              <button type="button" :aria-pressed="!cfg.slow" @click="cfg.slow = false">Off</button>
              <button type="button" :aria-pressed="cfg.slow" @click="cfg.slow = true">On</button>
            </div><small>When on, 1 in 5 new events takes about {{ SLOW_MS / 1000 }} s.</small></div>
          <div class="ctl"><span class="lbl">Right lane: window per partition</span>
            <div class="seg" role="group" aria-label="Messages in flight per partition">
              <button v-for="n in [1, 8, 32, 128]" :key="n" type="button" :aria-pressed="cfg.win === n" @click="cfg.win = n">{{ n }}</button>
            </div><small>Window 1 is the same as the left lane, plus the DLQ.</small></div>
          <div class="btns">
            <button type="button" class="lbtn primary" @click="injectPoison">Send a poison message</button>
            <button type="button" class="lbtn" @click="crash">Crash and restart</button>
          </div>
          <div class="btns">
            <button type="button" class="lbtn" :aria-pressed="!running" @click="running = !running">{{ running ? 'Pause' : 'Play' }}</button>
            <button type="button" class="lbtn" @click="resetAll">Reset</button>
          </div>
        </div>
        <div class="scope">
          <div class="scope-head">
            <div class="legend">
              <span><i class="sq waiting"></i>waiting</span>
              <span><i class="sq" style="background:var(--c-1)"></i>in flight</span>
              <span><i class="sq" style="background:var(--ok)"></i>done, not committed</span>
              <span><i class="sq dot"></i>slow call</span>
              <span><i class="sq poison">×</i>poison</span>
            </div>
            <span class="clock">t = {{ simSec.toFixed(0) }} s</span>
          </div>
          <div class="hl-lanes">
            <div v-for="(l, i) in LANES" :key="l.id" class="hl-lane">
              <div class="hl-lane-head"><h3><i class="sq" :style="{ background: 'var(' + l.color + ')' }"></i>{{ i === 0 ? l.name : l.name + ' (window ' + cfg.win + ')' }}</h3><span :class="['pill', views[i]!.pill.cls]">{{ views[i]!.pill.text }}</span></div>
              <canvas :ref="el => setCv(el, i)" role="img" :aria-label="'Messages in each partition for ' + l.name + '. ' + views[i]!.aria"></canvas>
              <div class="stats">
                <div :class="['stat', { alert: views[i]!.ageBad }]"><span class="v">{{ views[i]!.age }}</span><span class="k">Oldest unfinished</span></div>
                <div :class="['stat', { alert: views[i]!.lagBad }]"><span class="v">{{ views[i]!.lag }}</span><span class="k">Lag (messages)</span></div>
                <div class="stat"><span class="v">{{ views[i]!.thr }}</span><span class="k">Committed per second</span></div>
                <div class="stat"><span class="v">{{ views[i]!.pending }}</span><span class="k">Done, not committed</span></div>
              </div>
              <p class="hl-line">Calls in flight: <b>{{ views[i]!.calls }}</b> · Most it can do now: <b>~{{ views[i]!.cap }}/s</b> · Dead-lettered: <b>{{ views[i]!.dead }}</b> · Ran twice after a crash: <b>{{ views[i]!.twice }}</b></p>
            </div>
          </div>
          <div class="chart">
            <h3>Consumer lag, last 60 s</h3>
            <div class="legend">
              <span v-for="(l, i) in LANES" :key="l.id"><svg width="26" height="8" aria-hidden="true"><line x1="0" y1="4" x2="26" y2="4" :stroke="'var(' + l.color + ')'" stroke-width="3" :stroke-dasharray="DASH[i]" /></svg>{{ l.name }}</span>
            </div>
            <canvas ref="cvChart" role="img" aria-label="Line chart of consumer lag in messages for both lanes over the last 60 seconds"></canvas>
          </div>
          <div class="try">
            <h3>Try this</h3>
            <ol>
              <li>Raise incoming events to <b>60/s</b>. The left lane can do at most about 40/s (4 partitions × 10 calls per second at 100 ms), so its lag climbs without end. Now pick <b>8 partitions</b>: it recovers. That works, but it is the "more partitions" path Uber found too costly.</li>
              <li>Back at 4 partitions and 30/s, turn on <b>One provider is slow</b>. The left lane's capacity falls to about 8/s and its oldest message keeps getting older. The right lane keeps up, with some finished messages waiting behind a slow one to be committed. Set its window to <b>1</b> and watch it fall behind too.</li>
              <li>With window 32, press <b>Send a poison message</b>. The left lane's partition P2 stops forever. The right lane retries it {{ MAX_TRIES }} times, dead-letters it and moves on. Turn the slow provider on again and press <b>Crash and restart</b>: the right lane runs its finished-but-uncommitted messages again. That is why handlers must be idempotent.</li>
            </ol>
          </div>
        </div>
      </div>
    </section>

    <section id="solve">
      <div class="eyebrow">Solve it</div>
      <h2>Late payment receipts in the evening rush</h2>
      <div class="scenario">
        <p><b>Scenario.</b> A mobile-payments app sends a receipt and updates the wallet balance for each payment. Payment events go to a topic with 12 partitions, keyed by user account. A consumer calls the user's bank to confirm each payment, usually in about 150 ms.</p>
        <p>Every day around 18:00 UTC, which is the evening peak in one region, one bank's interface slows to about 5 s per call. Lag reaches 40 minutes. Customers of <i>other</i> banks also get receipts late, and some retry their payment because they think it failed.</p>
        <p><b>Design the consumer so one slow bank cannot delay everyone, each account's events stay in order, and nothing is lost or applied twice.</b></p>
      </div>
      <details><summary>Hint 1: where is the blocking?</summary><div class="dbody"><p>One partition holds users of many banks. Which message is at the head of the line when the slow bank's call is running?</p></div></details>
      <details><summary>Hint 2: what order do you really need?</summary><div class="dbody"><p>Do two different accounts need to be processed in order? Or only events for the same account?</p></div></details>
      <details><summary>Hint 3: one slow dependency should not use every worker</summary><div class="dbody"><p>If you add parallelism, the slow bank can still fill all the slots. How do you limit how much of the consumer one bank can take?</p></div></details>
      <details class="answer"><summary>Reveal the model answer</summary><div class="dbody">
        <ul>
          <li><b>Parallel by key</b>: inside each partition, keep many messages in flight, but at most one per account. Events for one account stay in order; different accounts run in parallel.</li>
          <li><b>Commit safely</b>: commit only up to the oldest unfinished offset. Cap the window (for example a few hundred messages per partition) so memory and redelivery stay bounded.</li>
          <li><b>A limit per bank</b> (a bulkhead): give each bank its own maximum of concurrent calls, so the slow bank uses only its share and other banks keep flowing. Add a circuit breaker if the bank stops answering.</li>
          <li><b>Timeouts, retries, DLQ</b>: time out a call after a few seconds and move the message to a retry queue with growing delays. After a few tries, send it to a DLQ and alert. Later events for that account must wait or be parked with it, so order is kept.</li>
          <li><b>Idempotent handlers</b>: store a payment ID with the wallet update in one transaction, so a redelivered event after a crash is a no-op and receipts are not sent twice.</li>
          <li><b>Monitor lag in seconds</b> per partition and per bank, and tell users "confirming with your bank" instead of letting them retry the payment.</li>
        </ul></div></details>
    </section>

    <section>
      <div class="eyebrow">In practice</div>
      <h2>Where this lives in real systems</h2>
      <div class="prac">
        <div class="prow"><b>Consumer libraries</b><p>Some client libraries and open-source consumers process one partition in parallel, either freely or in order per key, and track which offsets are safe to commit.</p></div>
        <div class="prow"><b>Push proxies</b><p>A proxy reads from the message queue and pushes each message to a pool of service instances, like Uber's Consumer Proxy. The service scales without adding partitions.</p></div>
        <div class="prow"><b>Retry and dead letter queues</b><p>Failed messages move to a retry topic with a delay, then to a DLQ. Add a tool to inspect, fix and replay DLQ messages, and alert when it is not empty.</p></div>
        <div class="prow"><b>Managed queues</b><p>Queues that track each message separately (acknowledge one message at a time, with a visibility timeout) avoid head-of-line blocking by design, but give weaker or no ordering.</p></div>
        <div class="prow"><b>Monitoring</b><p>Alert on the age of the oldest unprocessed message per partition, not only on message counts. A stuck partition shows up as a single line that grows while others stay flat.</p></div>
      </div>
    </section>

    <section>
      <div class="eyebrow">Recap</div>
      <div class="recap">
        <h2>Remember this</h2>
        <ul>
          <li>One-at-a-time consuming makes each partition <b>only as fast as its slowest message</b>.</li>
          <li>Adding partitions helps, but partitions are limited, and it does nothing against a poison message.</li>
          <li>Keep a window in flight, commit only up to the oldest unfinished message, and dead-letter what keeps failing.</li>
          <li>Out-of-order commits mean redelivery after a crash: make handlers idempotent and keep per-key order when it matters.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">Sources</div>
      <h2>Read the originals</h2>
      <ol class="sources">
        <li><a href="https://www.uber.com/en-US/blog/kafka-async-queuing-with-consumer-proxy/" target="_blank" rel="noopener">Enabling Seamless Kafka Async Queuing with Consumer Proxy</a>: Uber Engineering, Qichao Chu, George Teo and Haitao Zhang, 2021-08-31 (300+ services, 1 to 12 million messages per second, 1,000 partitions for 1,000 events/s at 1 s per call, 10,000 messages/s per partition, 10 messages/s at 100 ms, head-of-line blocking, poison messages, out-of-order commit, DLQ, 200,000 partitions per cluster)</li>
        <li><a href="https://kafka.apache.org/documentation/#intro_concepts_and_terms" target="_blank" rel="noopener">Apache Kafka documentation: main concepts and terminology</a> (topics, partitions, offsets and consumer groups)</li>
      </ol>
    </section>
  </div>
</template>

<script setup lang="ts">
import { reactive, ref, onMounted, onBeforeUnmount } from 'vue'

// Head-of-line blocking lab: a discrete simulation of a partitioned topic.
// Lane 0 processes one message per partition at a time (classic consumer, retries a poison message forever).
// Lane 1 keeps up to `win` messages in flight per partition, commits only a contiguous prefix of finished
// messages, and moves a message to a dead letter queue after MAX_TRIES failures.
const LANES = [
  { id: 'classic', name: 'One at a time', color: '--c-2' },
  { id: 'window', name: 'Window + DLQ', color: '--c-3' },
]
const DASH = ['6 3', '']
const CAP_CALLS = 64, POISON_MS = 1000, SLOW_MS = 2000, SLOW_SHARE = 0.2, MAX_TRIES = 3, HIST = 60, SCAN = 256
const cfg = reactive({ rate: 30, lat: 100, parts: 4, slow: false, win: 32 })
const running = ref(true)
const simSec = ref(0)

// st: 0 waiting, 1 in flight, 2 done (not yet committed), 3 dead-lettered
interface Msg { born: number, base: number, slow: boolean, poison: boolean, st: number, end: number, tries: number, ran: boolean }
interface View { age: string, lag: string, thr: string, pending: string, calls: string, cap: string, dead: string, twice: string, aria: string, ageBad: boolean, lagBad: boolean, pill: { text: string, cls: string } }
const blankView = (): View => ({ age: '0 ms', lag: '0', thr: '0', pending: '0', calls: '0', cap: '–', dead: '0', twice: '0', aria: '', ageBad: false, lagBad: false, pill: { text: 'keeping up', cls: 'ok' } })
const views = reactive<View[]>(LANES.map(blankView))

function mulberry(s: number) {
  return () => { s = (s + 0x6D2B79F5) | 0; let t = Math.imul(s ^ (s >>> 15), 1 | s); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296 }
}
let rnd = mulberry(7)
const num = (x: number) => Math.round(x).toLocaleString('en')
const fmtAge = (ms: number) => (ms < 1000 ? Math.round(ms) + ' ms' : ms < 60000 ? (ms / 1000).toFixed(1) + ' s' : Math.floor(ms / 60000) + ' min ' + Math.floor((ms % 60000) / 1000) + ' s')

class Lane {
  classic: boolean
  parts: Msg[][] = []
  dead = 0
  twice = 0
  commits = 0
  rot = 0
  m = { thr: 0 }
  now = { lag: 0, age: 0, pending: 0, calls: 0, stuck: false }
  hist: number[] = []
  cv: HTMLCanvasElement | null = null
  constructor(classic: boolean) { this.classic = classic; this.parts = Array.from({ length: cfg.parts }, () => []) }
  add(p: number, src: Omit<Msg, 'st' | 'end' | 'tries' | 'ran'>) { this.parts[p]!.push({ ...src, st: 0, end: 0, tries: 0, ran: false }) }
  dur(msg: Msg) { return msg.poison ? POISON_MS : msg.base }
  step(t: number, dt: number) {
    const W = this.classic ? 1 : cfg.win
    const cap = this.classic ? cfg.parts : CAP_CALLS
    let calls = 0, done = 0
    // 1. finish calls, 2. commit the finished prefix, count calls still running
    for (const q of this.parts) {
      const n = Math.min(q.length, SCAN)
      for (let i = 0; i < n; i++) {
        const msg = q[i]!
        if (msg.st === 1 && msg.end <= t) {
          if (msg.poison) {
            msg.tries++
            if (!this.classic && msg.tries >= MAX_TRIES) { msg.st = 3; this.dead++ } else msg.st = 0
          } else { msg.st = 2; msg.ran = true }
        }
      }
      while (q.length && q[0]!.st >= 2) { q.shift(); done++ }
      const k = Math.min(q.length, SCAN)
      for (let i = 0; i < k; i++) if (q[i]!.st === 1) calls++
    }
    // 3. start new calls inside each partition's window, rotating which partition goes first
    const P = this.parts.length
    for (let j = 0; j < P; j++) {
      const q = this.parts[(j + this.rot) % P]!
      const n = Math.min(q.length, W)
      for (let i = 0; i < n && calls < cap; i++) {
        const msg = q[i]!
        if (msg.st === 0) { msg.st = 1; msg.end = t + this.dur(msg); calls++ }
      }
    }
    this.rot = (this.rot + 1) % P
    this.commits += done
    const a = 1 - Math.exp(-dt / 1500)
    this.m.thr += (done / (dt / 1000) - this.m.thr) * a
    let lag = 0, age = 0, pending = 0, stuck = false
    for (const q of this.parts) {
      lag += q.length
      if (q.length) {
        age = Math.max(age, t - q[0]!.born)
        if (q[0]!.poison && q[0]!.tries >= MAX_TRIES) stuck = true
      }
      const k = Math.min(q.length, SCAN)
      for (let i = 0; i < k; i++) if (q[i]!.st === 2) pending++
    }
    this.now = { lag, age, pending, calls, stuck }
  }
  crash() {
    for (const q of this.parts) for (const msg of q) {
      if (msg.st === 2) { msg.st = 0; this.twice++ } else if (msg.st === 1) msg.st = 0
    }
  }
  capacity() {
    const avg = cfg.slow ? (1 - SLOW_SHARE) * cfg.lat + SLOW_SHARE * SLOW_MS : cfg.lat
    const slots = this.classic ? cfg.parts : Math.min(cfg.parts * cfg.win, CAP_CALLS)
    return slots * 1000 / avg
  }
  view(): View {
    const n = this.now
    const pill = this.classic && n.stuck ? { text: 'stuck on poison', cls: 'bad' } : n.age > 10000 ? { text: 'falling behind', cls: 'bad' } : n.age > 3000 ? { text: 'lagging', cls: 'warn' } : { text: 'keeping up', cls: 'ok' }
    return {
      age: fmtAge(n.age), lag: num(n.lag), thr: num(this.m.thr), pending: num(n.pending), calls: num(n.calls), cap: num(this.capacity()), dead: num(this.dead), twice: num(this.twice),
      ageBad: n.age > 3000, lagBad: n.lag > cfg.rate * 2, pill,
      aria: `Oldest unfinished message ${fmtAge(n.age)}. Lag ${num(n.lag)} messages. ${num(n.pending)} done but not committed.`,
    }
  }
}

let lanes: Lane[] = []
let t = 0, acc = 0, nextHist = 1000, epoch = 0
function newLanes() {
  const old = lanes
  lanes = LANES.map((_, i) => new Lane(i === 0))
  lanes.forEach((l, i) => { l.cv = old[i]?.cv ?? null })
}
function emit(poison: boolean, p?: number) {
  const slow = !poison && cfg.slow && rnd() < SLOW_SHARE
  const base = slow ? SLOW_MS * (0.8 + rnd() * 0.4) : cfg.lat * (0.5 + rnd())
  const part = p ?? Math.floor(rnd() * cfg.parts)
  const src = { born: t, base, slow, poison }
  for (const l of lanes) l.add(part, src)
}
function step(dt: number) {
  t += dt
  acc += cfg.rate * dt / 1000
  while (acc >= 1) { acc -= 1; emit(false) }
  for (const l of lanes) l.step(t, dt)
  while (t >= nextHist) {
    for (const l of lanes) { l.hist.push(l.now.lag); if (l.hist.length > HIST) l.hist.shift() }
    nextHist += 1000
  }
}
function injectPoison() { emit(true, Math.min(1, cfg.parts - 1)) }
function crash() { for (const l of lanes) l.crash() }
function setParts(n: number) { cfg.parts = n; resetAll() }
function resetAll() {
  epoch++; rnd = mulberry(7 + epoch); t = 0; acc = 0; nextHist = 1000; simSec.value = 0
  newLanes(); LANES.forEach((_, i) => { views[i] = blankView() })
}
newLanes()

const cvs: (HTMLCanvasElement | null)[] = []
function setCv(el: unknown, i: number) { cvs[i] = (el as HTMLCanvasElement) || null; if (lanes[i]) lanes[i]!.cv = cvs[i]! }
const cvChart = ref<HTMLCanvasElement>()

interface Cols { ink: string, muted: string, line: string, surface: string, sunk: string, bad: string, ok: string, flight: string, slow: string, lane: string[], fm: string }
const fallback: Cols = { ink: '#111', muted: '#666', line: '#ccc', surface: '#fff', sunk: '#f3f3f3', bad: '#c33', ok: '#15803d', flight: '#4f46e5', slow: '#d97706', lane: ['#d97706', '#15803d'], fm: 'monospace' }
let cols: Cols = fallback
function readColors() {
  const cs = getComputedStyle(document.documentElement), g = (n: string) => cs.getPropertyValue(n).trim()
  cols = { ink: g('--ink') || fallback.ink, muted: g('--muted') || fallback.muted, line: g('--line') || fallback.line, surface: g('--surface') || fallback.surface, sunk: g('--sunk') || fallback.sunk, bad: g('--bad') || fallback.bad, ok: g('--ok') || fallback.ok, flight: g('--c-1') || fallback.flight, slow: g('--spark') || fallback.slow, lane: LANES.map((l, i) => g(l.color) || fallback.lane[i]!), fm: g('--f-mono') || fallback.fm }
}
function fit(cv: HTMLCanvasElement, hCss?: number) {
  const dpr = window.devicePixelRatio || 1, w = cv.clientWidth
  if (hCss && Math.abs(cv.clientHeight - hCss) > 0.5) cv.style.height = hCss + 'px'
  const h = hCss ?? cv.clientHeight
  if (!w || !h) return null
  if (cv.width !== Math.round(w * dpr) || cv.height !== Math.round(h * dpr)) { cv.width = Math.round(w * dpr); cv.height = Math.round(h * dpr) }
  const ctx = cv.getContext('2d')!
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0); ctx.clearRect(0, 0, w, h)
  return { ctx, w, h }
}
const CELL = 12, GAP = 3, ROW = 20, LABEL = 34, TAIL = 58
function drawLane(l: Lane) {
  if (!l.cv) return
  const P = l.parts.length
  const f = fit(l.cv, P * ROW + 6); if (!f) return
  const { ctx, w } = f, c = cols
  const fitN = Math.max(4, Math.floor((w - LABEL - TAIL) / (CELL + GAP)))
  ctx.font = `14px ${c.fm}`; ctx.textBaseline = 'middle'
  l.parts.forEach((q, p) => {
    const y = 3 + p * ROW + (ROW - CELL) / 2, cy = y + CELL / 2
    ctx.fillStyle = c.muted; ctx.textAlign = 'left'; ctx.fillText('P' + (p + 1), 0, cy)
    const n = Math.min(q.length, fitN)
    for (let i = 0; i < n; i++) {
      const msg = q[i]!, x = LABEL + i * (CELL + GAP)
      if (msg.poison) {
        ctx.fillStyle = c.bad; ctx.fillRect(x, y, CELL, CELL)
        ctx.strokeStyle = c.surface; ctx.lineWidth = 2
        ctx.beginPath(); ctx.moveTo(x + 3, y + 3); ctx.lineTo(x + CELL - 3, y + CELL - 3); ctx.moveTo(x + CELL - 3, y + 3); ctx.lineTo(x + 3, y + CELL - 3); ctx.stroke()
        if (msg.st === 1) { ctx.strokeStyle = c.flight; ctx.lineWidth = 2; ctx.strokeRect(x - 1.5, y - 1.5, CELL + 3, CELL + 3) }
        continue
      }
      if (msg.st === 0) { ctx.fillStyle = c.sunk; ctx.fillRect(x, y, CELL, CELL); ctx.strokeStyle = c.muted; ctx.lineWidth = 1; ctx.strokeRect(x + 0.5, y + 0.5, CELL - 1, CELL - 1) }
      else { ctx.fillStyle = msg.st === 1 ? c.flight : c.ok; ctx.fillRect(x, y, CELL, CELL) }
      if (msg.slow) { ctx.fillStyle = msg.st === 0 ? c.slow : c.surface; ctx.beginPath(); ctx.arc(x + CELL / 2, cy, 2.6, 0, Math.PI * 2); ctx.fill() }
    }
    if (q.length > fitN) { ctx.fillStyle = c.ink; ctx.textAlign = 'right'; ctx.fillText('+' + num(q.length - fitN), w - 2, cy) }
    if (!q.length) { ctx.fillStyle = c.muted; ctx.textAlign = 'left'; ctx.fillText('empty', LABEL, cy) }
  })
}
function drawChart() {
  const cv = cvChart.value; if (!cv) return
  const f = fit(cv); if (!f) return
  const { ctx, w, h } = f, c = cols
  const left = 60, right = 12, top = 12, bottom = 10, pw = w - left - right, ph = h - top - bottom
  const peak = Math.max(20, ...lanes.flatMap(l => l.hist))
  const mag = Math.pow(10, Math.floor(Math.log10(peak))), stepG = peak / mag > 5 ? mag * 2 : peak / mag > 2 ? mag : mag / 2
  const max = Math.ceil(peak / stepG) * stepG
  const y = (v: number) => top + ph - (Math.min(max, v) / max) * ph
  const xAt = (j: number, n: number) => left + pw * ((j + HIST - n) / (HIST - 1))
  ctx.font = `14px ${c.fm}`; ctx.textAlign = 'right'; ctx.lineWidth = 1; ctx.textBaseline = 'alphabetic'
  for (let g = 0; g <= max + 1e-9; g += stepG) {
    const gy = y(g); ctx.strokeStyle = c.line; ctx.beginPath(); ctx.moveTo(left, gy); ctx.lineTo(w - right, gy); ctx.stroke()
    ctx.fillStyle = c.muted; ctx.fillText(num(g), left - 6, gy + 5)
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
.beat { position: relative; padding: 0 0 18px 20px; display: flex; flex-direction: column; gap: 6px; }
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
.legend i.sq, .hl-lane-head i.sq { width: 14px; height: 14px; border-radius: 3px; display: inline-flex; align-items: center; justify-content: center; margin-right: 6px; font-style: normal; }
.legend i.waiting { background: var(--sunk); border: 1px solid var(--muted); }
.legend i.dot { background: radial-gradient(circle, var(--spark) 0 3px, var(--sunk) 3.5px); border: 1px solid var(--muted); }
.legend i.poison { background: var(--bad); color: var(--surface); font-size: 14px; line-height: 1; font-weight: 700; }
.legend svg { margin-right: 6px; }
.hl-lanes { display: grid; grid-template-columns: 1fr; gap: 14px; }
@container (min-width: 1000px) { .hl-lanes { grid-template-columns: 1fr 1fr; } }
.hl-lane { border: 1px solid var(--line); border-radius: var(--r-md); padding: 14px; display: flex; flex-direction: column; gap: 10px; min-width: 0; background: var(--bg); }
.hl-lane-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
.hl-lane-head h3 { font-size: 1.05rem; display: inline-flex; align-items: center; }
.hl-lane canvas { height: 86px; }
.hl-line { font-size: .9rem; color: var(--muted); }
.hl-line b { color: var(--ink); font-family: var(--f-mono); font-weight: 500; }
.stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; }
@container (max-width: 1000px) { .stats { grid-template-columns: repeat(4, 1fr); } }
@media (max-width: 520px) { .stats { grid-template-columns: repeat(2, 1fr); } }
.stat { background: var(--surface); border: 1px solid var(--line); border-radius: var(--r-sm); padding: 8px 10px; display: flex; flex-direction: column; min-width: 0; }
.stat .v { font-family: var(--f-mono); font-size: 1.1rem; font-weight: 500; font-variant-numeric: tabular-nums; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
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
