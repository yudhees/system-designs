<!-- sdl:title: Transactional Outbox -->
<!-- sdl:topic: Messaging -->
<template>
  <div class="labdoc">
    <header class="hero">
      <div class="eyebrow">System Design Lab · 2026-12-03 · Messaging</div>
      <h1>The transactional outbox: never lose the "order placed" event</h1>
      <p class="hook">The order is saved. The customer is charged. Then the server restarts, and the ticket is never sent. Which line of code was wrong?</p>
      <div class="tldr">
        <b class="tag">TL;DR</b>
        <p>Saving to a database and then publishing to a message queue is a <b>dual write</b>: two systems, no shared transaction. A crash or outage between the two steps leaves them out of sync, and nobody notices.</p>
        <p>The fix: write the event into an <b>outbox table in the same database transaction</b> as the order. A separate <b>relay</b> reads the outbox and publishes it. Events can be late or sent twice, but <b>never lost</b>.</p>
      </div>
    </header>

    <section>
      <div class="eyebrow">The real-world problem</div>
      <h2>Brex: 100+ services, each with its own database</h2>
      <p>Brex, a business finance company, wrote in 2023-02 about how its services share data. Each service owns its own PostgreSQL database. Other systems, like search and the data warehouse, still need to know when something changes.</p>
      <div class="story">
        <div class="beat"><span class="lbl">The setup</span><p>Brex runs <b>over 100 microservices</b>. To keep other data stores in sync, teams used two classic tricks: <b>dual writes</b> (write the database, then send a message) and <b>periodic fetching</b> (copy changes on a timer).</p></div>
        <div class="beat"><span class="lbl">What broke</span><p>Both tricks have gaps. A dual write has no transaction across the two systems, so one write can succeed while the other fails. Periodic fetching is slow: the busiest tables were synced <b>every 15 minutes</b>, and most tables <b>every hour or more</b>.</p></div>
        <div class="beat"><span class="lbl">What they changed</span><p>They built <b>change data capture</b> (CDC: reading the database's own change log) and a library called Transactional Event Publishing. The library <b>inserts the event into an outbox table in the same transaction</b> as the business data. A connector reads that insert from the log and sends it to the message broker.</p></div>
        <div class="beat"><span class="lbl">What improved</span><p>An event exists <b>if and only if</b> its transaction committed. There is no window where the data is saved but the message is lost, and no timer to wait for. The same change-data-capture platform also carried a data migration of <b>hundreds of millions of rows</b>.</p></div>
      </div>
      <div class="callout c-num"><span class="tag">Two more teams, same problem</span>
        <ul>
          <li><b>SeatGeek</b> (live-event tickets) needed real-time data for "last-minute ticket on-sales". They named the <b>dual-write problem</b> as the risk and used the outbox idea, reading events from the database log. They skipped a plain outbox table because one table "can become the bottleneck" and needs a separate cleanup process.</li>
          <li><b>Fever</b> (a live-experiences platform) first ran an outbox that a worker <b>polled</b>. Its two limits were "constant polling of the database" and no way to process the outbox in parallel. They moved to log reading, with <b>20 partitions for about 100 event types</b>.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">The concept</div>
      <h2>The restaurant order pad</h2>
      <p>A waiter takes your order. Version one: they shout it to the kitchen, then write it on the bill. If they get distracted between the two, you pay for food that never comes, or get food you never pay for.</p>
      <div class="analogy">
        <div class="tile"><span class="t">Dual write</span><p>Shout to the kitchen, then write the bill. Two separate actions. Any interruption splits them.</p></div>
        <div class="tile"><span class="t">Outbox</span><p>Write the order once on a pad with a carbon copy. The bill and the kitchen ticket are created in one action.</p></div>
        <div class="tile"><span class="t">Relay</span><p>A runner takes the carbon copies to the kitchen. If the runner trips, the copies are still on the pad. They may arrive late, or twice, but they arrive.</p></div>
      </div>
      <ul>
        <li><b>Dual write</b>: one request updates two systems (database and message broker) with no shared transaction.</li>
        <li><b>Outbox table</b>: a table in the same database where you insert "event to send" rows in the same transaction as the business change.</li>
        <li><b>Relay</b>: a separate process that reads new outbox rows and publishes them. It either <b>polls</b> (runs a query on a timer) or <b>tails the log</b> (reads the database's write-ahead log, its record of every change).</li>
        <li><b>At-least-once delivery</b>: every event arrives, but some may arrive more than once. Consumers must be <b>idempotent</b>: doing the same event twice has the same effect as once.</li>
      </ul>

      <div class="callout c-key"><span class="tag">Key idea</span>
        <p>You cannot make two systems commit together. So <b>commit to only one</b>, the database, and let a relay copy the result to the broker later. You trade "instant" for <b>"eventually, guaranteed"</b>.</p></div>

      <div class="tbl"><table>
        <thead><tr><th>Approach</th><th>On crash between steps</th><th>On broker outage</th><th>Extra cost</th></tr></thead>
        <tbody>
          <tr><td><b>Save, then publish</b></td><td class="t-bad">Order saved, event lost</td><td class="t-bad">Events lost (or checkout blocked)</td><td>None, until it breaks</td></tr>
          <tr><td><b>Publish, then save</b></td><td class="t-bad">Event sent for an order that does not exist</td><td class="t-meh">Checkout fails</td><td>None, until it breaks</td></tr>
          <tr><td><b>Outbox + polling relay</b></td><td class="t-good">Nothing lost; maybe a duplicate</td><td class="t-good">Rows wait, then drain</td><td>Constant queries; delay up to one poll interval</td></tr>
          <tr><td><b>Outbox + log tailing</b></td><td class="t-good">Nothing lost; maybe a duplicate</td><td class="t-good">Log position waits, then drains</td><td>A connector to run; log space held until read</td></tr>
          <tr><td><b>Distributed transaction</b><br><small>two-phase commit</small></td><td class="t-good">Consistent</td><td class="t-meh">Everything blocks</td><td>Many brokers do not support it; slow and fragile</td></tr>
        </tbody>
      </table></div>

      <div class="callout c-gotcha"><span class="tag">Gotchas</span>
        <ul>
          <li><b>Duplicates are normal.</b> If the relay publishes and then crashes before marking the row as sent, it sends it again. Give each event an ID and drop repeats at the consumer.</li>
          <li><b>Order is per key, not global.</b> Fever notes that records keep order only inside one partition. Events that must stay in order (created, paid, cancelled) need the same key.</li>
          <li><b>The outbox grows.</b> Sent rows must be deleted or the table becomes the bottleneck. Log-based relays have the mirror problem: the database keeps old log until the relay reads it. Fever warns that rebuilding a lost replication slot "can take hours to days".</li>
          <li><b>Polling has a floor.</b> A relay that reads 100 rows every second can never send more than 100 events per second, however fast the broker is.</li>
        </ul></div>
    </section>

    <section id="lab">
      <div class="intro">
        <div class="eyebrow">Interactive lab</div>
        <h2>The concert on-sale</h2>
        <p><b>Try this:</b> keep "orders out of sync" at zero while servers crash and the broker goes down, without letting events pile up or arrive twice.</p>
        <p class="hint">A ticket shop sells seats. Every saved order must produce one "order placed" event, so the ticket service can issue the ticket. Both lanes get the same orders. The left lane does a dual write. The right lane uses an outbox and a relay.</p>
      </div>
      <div class="bench">
        <div class="controls">
          <div class="btns">
            <button type="button" :class="['lbtn', outage ? '' : 'primary']" :disabled="outage" @click="startOutage">{{ outage ? 'Broker down… (' + outageLeft + ' s)' : 'Take the broker down (10 s)' }}</button>
          </div>
          <div class="ctl"><label for="ob-rate">Orders per second <output>{{ cfg.rate }}</output></label><input id="ob-rate" v-model.number="cfg.rate" type="range" min="10" max="200" step="10"><small>Same orders in both lanes.</small></div>
          <div class="ctl"><label for="ob-crash">Crash chance at a bad moment <output>{{ cfg.crash }}%</output></label><input id="ob-crash" v-model.number="cfg.crash" type="range" min="0" max="10" step="0.5"><small>Chance a process dies between its two steps.</small></div>
          <div class="ctl"><span class="lbl">Left lane: dual-write order</span>
            <div class="seg" role="group" aria-label="Dual write order">
              <button type="button" :aria-pressed="cfg.order === 'db'" @click="cfg.order = 'db'">Save, then publish</button>
              <button type="button" :aria-pressed="cfg.order === 'pub'" @click="cfg.order = 'pub'">Publish, then save</button>
            </div></div>
          <div class="ctl"><span class="lbl">Right lane: how the relay reads</span>
            <div class="seg" role="group" aria-label="Relay mode">
              <button type="button" :aria-pressed="cfg.relay === 'poll'" @click="cfg.relay = 'poll'">Polling</button>
              <button type="button" :aria-pressed="cfg.relay === 'log'" @click="cfg.relay = 'log'">Log tailing</button>
            </div><small>Polling reads up to {{ BATCH }} rows per query. Log tailing reads changes as they commit.</small></div>
          <div v-if="cfg.relay === 'poll'" class="ctl"><label for="ob-poll">Poll interval <output>{{ (cfg.poll / 1000).toFixed(1) }} s</output></label><input id="ob-poll" v-model.number="cfg.poll" type="range" min="100" max="2000" step="100"><small>Max relay speed: {{ Math.round(BATCH * 1000 / cfg.poll) }} events/s.</small></div>
          <div class="ctl"><span class="lbl">Ticket service drops repeat event IDs</span>
            <div class="seg" role="group" aria-label="Consumer deduplication">
              <button type="button" :aria-pressed="cfg.dedupe" @click="cfg.dedupe = true">On</button>
              <button type="button" :aria-pressed="!cfg.dedupe" @click="cfg.dedupe = false">Off</button>
            </div></div>
          <div class="btns">
            <button type="button" class="lbtn" :aria-pressed="!running" @click="running = !running">{{ running ? 'Pause' : 'Play' }}</button>
            <button type="button" class="lbtn" @click="resetAll">Reset</button>
          </div>
        </div>
        <div class="scope">
          <div class="scope-head">
            <div class="legend">
              <span><i class="dot" style="background:var(--c-1)"></i>order write</span>
              <span><i class="dot" style="background:var(--c-3)"></i>event</span>
              <span><i class="dot" style="background:var(--spark)"></i>duplicate</span>
              <span><b class="x">×</b>lost or phantom</span>
            </div>
            <span class="clock">t = {{ simSec.toFixed(0) }} s<template v-if="outage"> · <b class="t-bad">broker down</b></template></span>
          </div>
          <div class="ob-lanes">
            <div v-for="(l, i) in LANES" :key="l.id" class="ob-lane">
              <div class="ob-lane-head"><h3><i class="sq" :style="{ background: 'var(' + l.color + ')' }"></i>{{ laneName(i) }}</h3><span :class="['pill', views[i]!.pill.cls]">{{ views[i]!.pill.text }}</span></div>
              <canvas :ref="el => setCv(el, i)" role="img" :aria-label="laneName(i) + '. ' + views[i]!.aria"></canvas>
              <p class="ob-line">Path: <b>{{ i === 0 ? (cfg.order === 'db' ? 'Checkout → Database, then Checkout → Broker → Tickets' : 'Checkout → Broker → Tickets, then Checkout → Database') : 'Checkout → Database (order + outbox row) → Relay → Broker → Tickets' }}</b></p>
              <div class="stats">
                <div class="stat"><span class="v">{{ views[i]!.saved }}</span><span class="k">Orders saved</span></div>
                <div class="stat"><span class="v">{{ views[i]!.delivered }}</span><span class="k">Tickets issued</span></div>
                <div :class="['stat', { alert: views[i]!.syncBad, warn: views[i]!.syncWarn }]"><span class="v">{{ views[i]!.sync }}</span><span class="k">{{ i === 0 ? 'Out of sync (lost + phantom)' : 'Waiting in outbox' }}</span></div>
                <div :class="['stat', { alert: views[i]!.dupBad }]"><span class="v">{{ views[i]!.dup }}</span><span class="k">{{ cfg.dedupe ? 'Repeats dropped' : 'Tickets issued twice' }}</span></div>
              </div>
              <p class="ob-line">{{ views[i]!.extra }}</p>
            </div>
          </div>
          <div class="chart">
            <h3>Orders the ticket service does not know about, last 60 s</h3>
            <div class="legend">
              <span v-for="(l, i) in LANES" :key="l.id"><svg width="26" height="8" aria-hidden="true"><line x1="0" y1="4" x2="26" y2="4" :stroke="'var(' + l.color + ')'" stroke-width="3" :stroke-dasharray="DASH[i]" /></svg>{{ i === 0 ? 'Dual write: lost for good' : 'Outbox: waiting, will be sent' }}</span>
              <span><i class="sq band"></i>broker down</span>
            </div>
            <canvas ref="cvChart" role="img" aria-label="Line chart over time: orders not yet known downstream. The dual-write line only grows; the outbox line rises during an outage and falls back to zero."></canvas>
          </div>
          <div class="try">
            <h3>Try this</h3>
            <ol>
              <li>Set the crash chance to <b>2%</b>. The left lane's "out of sync" count climbs: orders saved, tickets never issued. The right lane stays at <b>0 lost</b>. A crash there either rolls back the whole order or leaves the row in the outbox.</li>
              <li>Press <b>Take the broker down</b>. The left lane loses every event for 10 seconds. The right lane's outbox fills up, then drains to zero when the broker is back. Switch the left lane to <b>Publish, then save</b>: now checkouts fail during the outage, and crashes create phantom tickets for orders that were never saved.</li>
              <li>In the right lane, a crash after publishing re-sends an event. Turn dedupe <b>Off</b> and watch "issued twice" grow. Then set <b>Polling</b> at <b>2.0 s</b> with <b>150 orders/s</b>: the relay can only send 50 per second, so the outbox grows without end. Switch to <b>Log tailing</b> and it catches up.</li>
            </ol>
          </div>
        </div>
      </div>
    </section>

    <section id="solve">
      <div class="eyebrow">Solve it</div>
      <h2>The mobile wallet top-up</h2>
      <div class="scenario">
        <p><b>Scenario.</b> A mobile wallet runs in several countries, each with its own currency. When a user tops up, the wallet service saves the balance change. Three other services must react: the <b>notification</b> service sends a push message, the <b>ledger</b> records the entry, and the <b>fraud</b> service scores it.</p>
        <p>Today the wallet service saves to its database, then publishes a "wallet credited" event. Last month, during a broker restart at 18:00 UTC (evening peak in one region), some top-ups never reached the ledger. Support found them days later. Users on slow mobile networks also tap "retry", so the same top-up request can arrive twice.</p>
        <p><b>Design it so no top-up is ever missing from the ledger, no top-up is ever counted twice, and the wallet still answers fast.</b></p>
      </div>
      <details><summary>Hint 1: which write is the source of truth?</summary><div class="dbody"><p>Only one system can commit first. Which one should it be, and how does the other one learn about it?</p></div></details>
      <details><summary>Hint 2: two kinds of duplicates</summary><div class="dbody"><p>A user retry and a relay re-send are different problems. One happens before the database, the other after. You need a guard for each.</p></div></details>
      <details><summary>Hint 3: order and cleanup</summary><div class="dbody"><p>A credit followed by a debit must not be applied the other way round. And the outbox must not grow forever. What key and what cleanup rule do you pick?</p></div></details>
      <details class="answer"><summary>Reveal the model answer</summary><div class="dbody">
        <ul>
          <li><b>One transaction</b>: in the wallet database, update the balance <i>and</i> insert an outbox row (event ID, wallet ID, amount, currency, created time) in the same transaction. If it commits, the event exists. If it fails, neither exists.</li>
          <li><b>Relay</b>: a log-tailing relay (or a polling relay with a short interval) publishes outbox rows to the message broker. During a broker restart, rows simply wait and drain afterwards. Alert on <b>outbox age</b> (oldest unsent row), not just row count.</li>
          <li><b>User retries</b>: the app sends an idempotency key with each top-up. The wallet stores it with a unique constraint, so a second tap returns the first result instead of a second credit.</li>
          <li><b>Relay re-sends</b>: every event carries its event ID. The ledger, fraud and notification services keep a table of processed IDs (unique constraint, written in the same transaction as their own change) and skip repeats.</li>
          <li><b>Order</b>: partition the topic by wallet ID, so all events for one wallet stay in order. Different wallets can be processed in parallel.</li>
          <li><b>Cleanup and residency</b>: delete sent outbox rows after a short retention (for example, a few days) with a background job. Run one outbox and relay per region, so a user's events stay in the region where their data must live.</li>
          <li><b>Proof</b>: in a test, kill the relay and restart the broker under load. Then reconcile: count of balance changes equals count of ledger entries, with zero duplicates.</li>
        </ul></div></details>
    </section>

    <section>
      <div class="eyebrow">In practice</div>
      <h2>Where this lives in real systems</h2>
      <div class="prac">
        <div class="prow"><b>Database</b><p>Add an outbox table next to your business tables. Write to it in the same transaction. Some databases can also write a message straight into their change log, which skips the table and its cleanup.</p></div>
        <div class="prow"><b>Relay</b><p>Either a small polling worker or a change-data-capture connector that reads the database log. Open-source CDC tools ship an "outbox router" that turns outbox rows into broker messages by key.</p></div>
        <div class="prow"><b>Message broker</b><p>Partition by the entity ID (order, wallet, user) to keep per-entity order. Expect at-least-once delivery.</p></div>
        <div class="prow"><b>Consumers</b><p>Store processed event IDs with a unique constraint, in the same transaction as the consumer's own change. This is the "inbox" mirror of the outbox.</p></div>
        <div class="prow"><b>Monitoring</b><p>Track the age of the oldest unsent row, relay lag, and how much database log the relay is holding back. These tell you the relay is stuck long before users do.</p></div>
      </div>
    </section>

    <section>
      <div class="eyebrow">Recap</div>
      <div class="recap">
        <h2>Remember this</h2>
        <ul>
          <li>"Save, then publish" is a dual write. <b>A crash between the two steps loses the event silently.</b></li>
          <li>Write the event to an outbox table in the same transaction. Commit to one system only.</li>
          <li>A relay copies outbox rows to the broker. Polling is simple but has a speed ceiling; log tailing is faster but holds database log.</li>
          <li>Outbox gives at-least-once delivery. Consumers must drop repeat event IDs.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">Sources</div>
      <h2>Read the originals</h2>
      <ol class="sources">
        <li><a href="https://medium.com/brexeng/change-data-capture-at-brex-c71263616dd7" target="_blank" rel="noopener">Change Data Capture at Brex</a>: Brex Tech Blog, Jun Zhao, 2023-02-01 (over 100 microservices, dual writes and periodic fetching, 15-minute and hourly syncs, Transactional Event Publishing with an outbox table)</li>
        <li><a href="https://chairnerd.seatgeek.com/transactional-outbox-pattern" target="_blank" rel="noopener">The Transactional Outbox Pattern: Transforming Real-Time Data Distribution at SeatGeek</a>: SeatGeek, Sab Natarajan and Bosco Han, 2025-02-07 (dual-write problem, ticket on-sales, writing events to the database log instead of an outbox table)</li>
        <li><a href="https://medium.com/fever-engineering/enhancing-inter-service-communication-the-transactional-outbox-pattern-solution-part-2-5ef97402592b" target="_blank" rel="noopener">Enhancing Inter-Service Communication: The Transactional Outbox Pattern Solution, Part 2</a>: Fever Engineering (limits of a polled outbox, 20 partitions for about 100 event types, per-partition order, avoiding double publication)</li>
      </ol>
    </section>
  </div>
</template>

<script setup lang="ts">
// Outbox lab: a discrete-event model of a checkout service.
// Lane 0 does a dual write (database + broker, no shared transaction).
// Lane 1 writes the order and an outbox row in one transaction; a relay publishes the rows.
type Order = 'db' | 'pub'
type Relay = 'poll' | 'log'
const LANES = [
  { id: 'dual', color: '--c-2' },
  { id: 'outbox', color: '--c-3' },
]
const DASH = ['6 3', '']
const BATCH = 100, LOG_LAG = 30, LOG_MAX = 1000, HIST = 60, OUTAGE_S = 10
const HOP = { app: 140, pub: 160, out: 160 }
const cfg = reactive({ rate: 60, crash: 0, order: 'db' as Order, relay: 'poll' as Relay, poll: 500, dedupe: true })
const running = ref(true)
const simSec = ref(0)
const outage = ref(false)
const outageLeft = ref(0)

function laneName(i: number) { return i === 0 ? (cfg.order === 'db' ? 'Dual write: save, then publish' : 'Dual write: publish, then save') : (cfg.relay === 'poll' ? 'Outbox + polling relay' : 'Outbox + log tailing') }

interface View { saved: string, delivered: string, sync: string, dup: string, extra: string, aria: string, syncBad: boolean, syncWarn: boolean, dupBad: boolean, pill: { text: string, cls: string } }
const blankView = (): View => ({ saved: '0', delivered: '0', sync: '0', dup: '0', extra: '–', aria: '', syncBad: false, syncWarn: false, dupBad: false, pill: { text: 'in sync', cls: 'ok' } })
const views = reactive<View[]>(LANES.map(blankView))

function mulberry(s: number) {
  return () => { s = (s + 0x6D2B79F5) | 0; let t = Math.imul(s ^ (s >>> 15), 1 | s); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296 }
}
let rnd = mulberry(7)
const num = (x: number) => Math.round(x).toLocaleString('en')
const fmtMs = (ms: number) => (ms < 1000 ? Math.round(ms) + ' ms' : (ms / 1000).toFixed(1) + ' s')
const crashed = () => rnd() * 100 < cfg.crash

// ---- event queue (sorted by time) ----
interface Ev { at: number, fn: () => void }
let queue: Ev[] = []
let t = 0
function at(time: number, fn: () => void) {
  let lo = 0, hi = queue.length
  while (lo < hi) { const m = (lo + hi) >> 1; if (queue[m]!.at <= time) lo = m + 1; else hi = m }
  queue.splice(lo, 0, { at: time, fn })
}

// ---- visual tokens ----
type Node = 'app' | 'db' | 'relay' | 'broker' | 'tickets'
interface Token { from: Node, to: Node, t0: number, dur: number, kind: 'write' | 'event' | 'dup' }
interface Mark { node: Node, t0: number }

class Lane {
  idx: number
  saved = 0; delivered = 0; lost = 0; phantom = 0; failed = 0; dupes = 0; queries = 0
  seen = new Set<number>()
  outbox: { id: number, at: number, busy: boolean }[] = []
  delays: number[] = []
  tokens: Token[] = []
  marks: Mark[] = []
  hist: number[] = []
  qps = 0
  cv: HTMLCanvasElement | null = null
  constructor(idx: number) { this.idx = idx }
  hop(from: Node, to: Node, dur: number, kind: Token['kind'], then: () => void) {
    if (this.tokens.length < 500) this.tokens.push({ from, to, t0: t, dur, kind })
    at(t + dur, then)
  }
  mark(node: Node) { this.marks.push({ node, t0: t }); if (this.marks.length > 60) this.marks.shift() }
  deliver(id: number, start: number, dup: boolean) {
    this.hop('broker', 'tickets', HOP.out, dup ? 'dup' : 'event', () => {
      if (this.seen.has(id)) { this.dupes++; if (!cfg.dedupe) this.delivered++; return }
      this.seen.add(id); this.delivered++
      this.delays.push(t - start); if (this.delays.length > 300) this.delays.shift()
    })
  }
  outOfSync() { return this.idx === 0 ? this.lost + this.phantom : this.outbox.length }
  p95() { if (!this.delays.length) return 0; const s = [...this.delays].sort((a, b) => a - b); return s[Math.floor(s.length * 0.95)]! }
  // Lane 0: dual write
  dualOrder(id: number) {
    const start = t
    if (cfg.order === 'db') {
      this.hop('app', 'db', HOP.app, 'write', () => {
        this.saved++
        if (crashed()) { this.lost++; this.mark('app'); return }
        this.hop('app', 'broker', HOP.pub, 'event', () => {
          if (outage.value) { this.lost++; this.mark('broker'); return }
          this.deliver(id, start, false)
        })
      })
    } else {
      this.hop('app', 'broker', HOP.pub, 'event', () => {
        if (outage.value) { this.failed++; return }
        this.deliver(id, start, false)
        this.hop('app', 'db', HOP.app, 'write', () => {
          if (crashed()) { this.phantom++; this.mark('db'); return }
          this.saved++
        })
      })
    }
  }
  // Lane 1: outbox
  outboxOrder(id: number) {
    this.hop('app', 'db', HOP.app, 'write', () => {
      if (crashed()) { this.failed++; return } // whole transaction rolls back: consistent
      this.saved++
      this.outbox.push({ id, at: t, busy: false })
    })
  }
  publish(rows: { id: number, at: number, busy: boolean }[]) {
    rows.forEach((row, k) => {
      row.busy = true
      const dup = this.seen.has(row.id)
      const off = (k % 10) * 6
      if (this.tokens.length < 500) this.tokens.push({ from: 'db', to: 'relay', t0: t, dur: 80 + off, kind: dup ? 'dup' : 'event' })
      at(t + 80 + off, () => {
        this.hop('relay', 'broker', 90, dup ? 'dup' : 'event', () => {
          if (outage.value) { row.busy = false; return }
          this.deliver(row.id, row.at, dup)
          if (crashed()) { row.busy = false; this.mark('relay'); return } // published, crashed before marking sent
          const i = this.outbox.indexOf(row); if (i >= 0) this.outbox.splice(i, 1)
        })
      })
    })
  }
  poll() {
    this.queries++
    if (outage.value) return
    const rows = this.outbox.filter(r => !r.busy).slice(0, BATCH)
    this.publish(rows)
  }
  tail(dt: number) {
    if (outage.value) return
    const budget = Math.max(1, Math.round(LOG_MAX * dt / 1000))
    const rows = this.outbox.filter(r => !r.busy && r.at <= t - LOG_LAG).slice(0, budget)
    this.publish(rows)
  }
  view(): View {
    const p95 = this.p95()
    if (this.idx === 0) {
      const bad = this.lost + this.phantom
      const extra = `Lost: ${num(this.lost)} · Phantom tickets: ${num(this.phantom)} · Failed checkouts: ${num(this.failed)} · P95 delay: ${this.delays.length ? fmtMs(p95) : "–"}`
      const pill = bad > 0 ? { text: 'out of sync', cls: 'bad' } : { text: 'in sync (for now)', cls: 'ok' }
      return { saved: num(this.saved), delivered: num(this.delivered), sync: num(bad), dup: num(this.dupes), extra, syncBad: bad > 0, syncWarn: false, dupBad: !cfg.dedupe && this.dupes > 0, pill, aria: `${num(bad)} orders out of sync.` }
    }
    const wait = this.outbox.length
    const oldest = wait ? t - Math.min(...this.outbox.map(r => r.at)) : 0
    const extra = `Lost: 0 · Rolled back cleanly: ${num(this.failed)} · Oldest waiting: ${fmtMs(oldest)} · P95 delay: ${this.delays.length ? fmtMs(p95) : "–"} · Relay queries: ${num(this.qps)}/s`
    const dupBad = !cfg.dedupe && this.dupes > 0
    const pill = dupBad ? { text: 'duplicates applied', cls: 'bad' } : wait > 300 || oldest > 3000 ? { text: 'backlog', cls: 'warn' } : { text: 'in sync', cls: 'ok' }
    return { saved: num(this.saved), delivered: num(this.delivered), sync: num(wait), dup: num(this.dupes), extra, syncBad: false, syncWarn: wait > 300 || oldest > 3000, dupBad, pill, aria: `${num(wait)} events waiting in the outbox. Oldest ${fmtMs(oldest)}.` }
  }
}

let lanes: Lane[] = []
let nextId = 1, arrivalAcc = 0, nextPoll = 0, nextHist = 1000, outageEnd = 0, epoch = 0, qWin: number[] = []
const outageHist: boolean[] = []
function newLanes() {
  const old = lanes
  lanes = LANES.map((_, i) => new Lane(i))
  lanes.forEach((l, i) => { l.cv = old[i]?.cv ?? null })
}
function step(dt: number) {
  const end = t + dt
  // arrivals spread across the frame
  arrivalAcc += cfg.rate * dt / 1000
  const n = Math.floor(arrivalAcc); arrivalAcc -= n
  for (let k = 0; k < n; k++) {
    const id = nextId++, when = t + (dt * (k + rnd())) / Math.max(1, n)
    at(when, () => { lanes[0]!.dualOrder(id); lanes[1]!.outboxOrder(id) })
  }
  if (cfg.relay === 'poll') {
    if (nextPoll < t) nextPoll = t
    while (nextPoll <= end) { at(nextPoll, () => lanes[1]!.poll()); nextPoll += cfg.poll }
  }
  while (queue.length && queue[0]!.at <= end) { const e = queue.shift()!; t = Math.max(t, e.at); e.fn() }
  t = end
  if (cfg.relay === 'log') lanes[1]!.tail(dt)
  if (outage.value) { outageLeft.value = Math.max(0, Math.ceil((outageEnd - t) / 1000)); if (t >= outageEnd) outage.value = false }
  for (const l of lanes) { l.tokens = l.tokens.filter(k => t - k.t0 < k.dur); l.marks = l.marks.filter(m => t - m.t0 < 1500) }
  while (t >= nextHist) {
    for (const l of lanes) { l.hist.push(l.outOfSync()); if (l.hist.length > HIST) l.hist.shift() }
    qWin.push(lanes[1]!.queries); if (qWin.length > 6) qWin.shift()
    lanes[1]!.qps = qWin.length > 1 ? (qWin[qWin.length - 1]! - qWin[0]!) / (qWin.length - 1) : 0
    outageHist.push(outage.value); if (outageHist.length > HIST) outageHist.shift()
    nextHist += 1000
  }
}
function startOutage() { outage.value = true; outageEnd = t + OUTAGE_S * 1000; outageLeft.value = OUTAGE_S }
function resetAll() {
  epoch++; rnd = mulberry(7 + epoch); t = 0; queue = []; nextId = 1; arrivalAcc = 0; nextPoll = 0; nextHist = 1000; qWin = []
  outage.value = false; outageHist.length = 0; simSec.value = 0
  newLanes(); LANES.forEach((_, i) => { views[i] = blankView() })
}
newLanes()

const cvs: (HTMLCanvasElement | null)[] = []
function setCv(el: unknown, i: number) { cvs[i] = (el as HTMLCanvasElement) || null; if (lanes[i]) lanes[i]!.cv = cvs[i]! }
const cvChart = ref<HTMLCanvasElement>()

interface Cols { ink: string, muted: string, line: string, surface: string, sunk: string, bad: string, ok: string, spark: string, write: string, event: string, lane: string[], fm: string }
const fallback: Cols = { ink: '#111', muted: '#666', line: '#ccc', surface: '#fff', sunk: '#f3f3f3', bad: '#c33', ok: '#15803d', spark: '#d97706', write: '#4f46e5', event: '#15803d', lane: ['#d97706', '#15803d'], fm: 'monospace' }
let cols: Cols = fallback
function readColors() {
  const cs = getComputedStyle(document.documentElement), g = (n: string) => cs.getPropertyValue(n).trim()
  cols = { ink: g('--ink') || fallback.ink, muted: g('--muted') || fallback.muted, line: g('--line') || fallback.line, surface: g('--surface') || fallback.surface, sunk: g('--sunk') || fallback.sunk, bad: g('--bad') || fallback.bad, ok: g('--ok') || fallback.ok, spark: g('--spark') || fallback.spark, write: g('--c-1') || fallback.write, event: g('--c-3') || fallback.event, lane: LANES.map((l, i) => g(l.color) || fallback.lane[i]!), fm: g('--f-mono') || fallback.fm }
}
function fit(cv: HTMLCanvasElement) {
  const dpr = window.devicePixelRatio || 1, w = cv.clientWidth, h = cv.clientHeight
  if (!w || !h) return null
  if (cv.width !== Math.round(w * dpr) || cv.height !== Math.round(h * dpr)) { cv.width = Math.round(w * dpr); cv.height = Math.round(h * dpr) }
  const ctx = cv.getContext('2d')!
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0); ctx.clearRect(0, 0, w, h)
  return { ctx, w, h }
}
// Node positions as fractions of the canvas.
function layout(i: number, narrow: boolean): Partial<Record<Node, [number, number]>> {
  if (i === 0) return narrow ? { app: [0.12, 0.5], db: [0.4, 0.78], broker: [0.6, 0.24], tickets: [0.86, 0.24] } : { app: [0.1, 0.5], db: [0.42, 0.78], broker: [0.62, 0.24], tickets: [0.9, 0.24] }
  return narrow ? { app: [0.12, 0.24], db: [0.32, 0.7], relay: [0.52, 0.24], broker: [0.7, 0.7], tickets: [0.87, 0.24] } : { app: [0.09, 0.5], db: [0.3, 0.5], relay: [0.5, 0.5], broker: [0.7, 0.5], tickets: [0.91, 0.5] }
}
const LABEL: Record<Node, [string, string]> = { app: ['Checkout', 'App'], db: ['Database', 'DB'], relay: ['Relay', 'Relay'], broker: ['Broker', 'Broker'], tickets: ['Tickets', 'Tickets'] }
function rr(ctx: CanvasRenderingContext2D, x: number, y: number, w: number, h: number, r: number) {
  ctx.beginPath(); ctx.moveTo(x + r, y); ctx.arcTo(x + w, y, x + w, y + h, r); ctx.arcTo(x + w, y + h, x, y + h, r); ctx.arcTo(x, y + h, x, y, r); ctx.arcTo(x, y, x + w, y, r); ctx.closePath()
}
function drawLane(l: Lane) {
  if (!l.cv) return
  const f = fit(l.cv); if (!f) return
  const { ctx, w, h } = f, c = cols
  const narrow = w < 560, L = layout(l.idx, narrow), bh = 36
  ctx.font = `14px ${c.fm}`; ctx.textAlign = 'center'; ctx.textBaseline = 'middle'
  const label = (n: Node) => (n === 'broker' && outage.value ? 'DOWN' : LABEL[n][narrow ? 1 : 0])
  const bwOf = (n: Node) => Math.max(48, ctx.measureText(label(n)).width + 16)
  const P = (n: Node) => { const p = L[n]!; return [p[0] * w, p[1] * h] as const }
  // links
  ctx.strokeStyle = c.line; ctx.lineWidth = 2
  const links: [Node, Node][] = l.idx === 0 ? [['app', 'db'], ['app', 'broker'], ['broker', 'tickets']] : [['app', 'db'], ['db', 'relay'], ['relay', 'broker'], ['broker', 'tickets']]
  for (const [a, b] of links) { const [x1, y1] = P(a), [x2, y2] = P(b); ctx.beginPath(); ctx.moveTo(x1, y1); ctx.lineTo(x2, y2); ctx.stroke() }
  // tokens (under the boxes, so labels stay readable)
  for (const k of l.tokens) {
    const p = Math.min(1, (t - k.t0) / k.dur)
    const [x1, y1] = P(k.from), [x2, y2] = P(k.to)
    ctx.fillStyle = k.kind === 'write' ? c.write : k.kind === 'dup' ? c.spark : c.event
    ctx.beginPath(); ctx.arc(x1 + (x2 - x1) * p, y1 + (y2 - y1) * p, 4, 0, Math.PI * 2); ctx.fill()
  }
  // nodes
  for (const n of Object.keys(L) as Node[]) {
    const [x, y] = P(n), bw = bwOf(n)
    const down = n === 'broker' && outage.value
    rr(ctx, x - bw / 2, y - bh / 2, bw, bh, 8)
    ctx.fillStyle = c.surface; ctx.fill()
    ctx.strokeStyle = down ? c.bad : c.ink; ctx.lineWidth = down ? 2.5 : 1.5
    if (down) ctx.setLineDash([5, 3])
    ctx.stroke(); ctx.setLineDash([])
    ctx.fillStyle = down ? c.bad : c.ink
    ctx.fillText(label(n), x, y)
    if (n === 'db' && l.idx === 1) {
      const fill = Math.min(1, l.outbox.length / 500)
      ctx.fillStyle = c.muted; ctx.fillText('outbox ' + num(l.outbox.length), x, y + bh / 2 + 13)
      ctx.fillStyle = l.outbox.length > 300 ? c.spark : c.event
      ctx.fillRect(x - bw / 2, y - bh / 2 - 7, bw * fill, 4)
    }
  }
  // crash / loss marks
  const markX = Object.fromEntries((Object.keys(L) as Node[]).map(n => [n, bwOf(n) / 2])) as Record<Node, number>
  ctx.font = `bold 22px ${c.fm}`
  for (const m of l.marks) {
    const [x, y] = P(m.node), a = 1 - (t - m.t0) / 1500
    ctx.globalAlpha = Math.max(0, a); ctx.fillStyle = l.idx === 0 ? c.bad : c.spark
    ctx.fillText('×', x + (markX[m.node] ?? 24) - 2, y - bh / 2 - 4 - (1 - a) * 12)
  }
  ctx.globalAlpha = 1
}
function drawChart() {
  const cv = cvChart.value; if (!cv) return
  const f = fit(cv); if (!f) return
  const { ctx, w, h } = f, c = cols
  const left = 54, right = 12, top = 10, bottom = 10, pw = w - left - right, ph = h - top - bottom
  const peak = Math.max(10, ...lanes.flatMap(l => l.hist))
  const mag = Math.pow(10, Math.floor(Math.log10(peak)))
  const stepG = peak / mag > 5 ? mag * 2 : peak / mag > 2 ? mag : mag / 2
  const max = Math.ceil(peak / stepG) * stepG
  const y = (v: number) => top + ph - (Math.min(max, v) / max) * ph
  const xAt = (j: number, n: number) => left + pw * ((j + HIST - n) / (HIST - 1))
  ctx.fillStyle = c.bad; ctx.globalAlpha = 0.12
  outageHist.forEach((o, j) => { if (o) { const x0 = Math.max(left, xAt(j - 0.5, outageHist.length)), x1 = Math.min(w - right, xAt(j + 0.5, outageHist.length)); ctx.fillRect(x0, top, x1 - x0, ph) } })
  ctx.globalAlpha = 1
  ctx.font = `14px ${c.fm}`; ctx.textAlign = 'right'; ctx.textBaseline = 'alphabetic'; ctx.lineWidth = 1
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
.legend i.sq, .ob-lane-head i.sq { width: 14px; height: 14px; border-radius: 3px; display: inline-block; margin-right: 6px; }
.legend i.dot { width: 10px; height: 10px; border-radius: 50%; display: inline-block; margin-right: 6px; }
.legend b.x { color: var(--bad); font-family: var(--f-mono); font-size: 1.1rem; margin-right: 6px; line-height: 1; }
.legend i.band { background: color-mix(in srgb, var(--bad) 18%, transparent); border: 1px solid var(--line); }
.legend svg { margin-right: 6px; }
.ob-lanes { display: grid; grid-template-columns: 1fr; gap: 14px; }
@container (min-width: 1000px) { .ob-lanes { grid-template-columns: 1fr 1fr; } }
.ob-lane { border: 1px solid var(--line); border-radius: var(--r-md); padding: 14px; display: flex; flex-direction: column; gap: 10px; min-width: 0; background: var(--bg); }
.ob-lane-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
.ob-lane-head h3 { font-size: 1.05rem; display: inline-flex; align-items: center; }
.ob-lane canvas { height: 170px; }
.ob-line { font-size: .9rem; color: var(--muted); }
.ob-line b { color: var(--ink); font-weight: 500; }
.stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; }
@media (max-width: 520px) { .stats { grid-template-columns: repeat(2, 1fr); } }
.stat { background: var(--surface); border: 1px solid var(--line); border-radius: var(--r-sm); padding: 8px 10px; display: flex; flex-direction: column; min-width: 0; }
.stat .v { font-family: var(--f-mono); font-size: 1.15rem; font-weight: 500; font-variant-numeric: tabular-nums; white-space: nowrap; }
.stat .k { font-size: .875rem; color: var(--muted); line-height: 1.25; }
.stat.alert { border-color: var(--bad); }
.stat.alert .v { color: var(--bad); }
.stat.warn { border-color: var(--spark); }
.stat.warn .v { color: var(--spark); }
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
