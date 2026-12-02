<!-- sdl:title: Hot Keys -->
<!-- sdl:topic: Partitioning -->
<template>
  <div class="labdoc">
    <header class="hero">
      <div class="eyebrow">System Design Lab · 2026-12-02 · Partitioning</div>
      <h1>Hot keys: when one row melts a shard</h1>
      <p class="hook">Your database cluster is only half busy. One shard is at 155% and dropping requests. What would you do?</p>
      <div class="tldr">
        <b class="tag">TL;DR</b>
        <p>Sharding spreads <b>keys</b> across machines. It does not spread <b>traffic</b>. If millions of people want the same key at once, every one of those requests lands on the one shard that owns it.</p>
        <p>Adding shards will not help. You have to <b>split the key</b>, <b>merge identical reads</b> (request coalescing), or <b>cache it close to the reader</b>. Each fix has a price: more writes, routing rules, or stale data.</p>
      </div>
    </header>

    <section>
      <div class="eyebrow">The real-world problem</div>
      <h2>Discord: one busy channel slowed the whole database</h2>
      <p>Discord stores trillions of chat messages. In 2023-03, engineer Bo Ingram described how they kept that working. One recurring enemy was the <b>hot partition</b>: one slice of data that gets far more traffic than the rest.</p>
      <div class="story">
        <div class="beat"><span class="lbl">The setup</span><p>Messages are split by <b>channel plus a fixed time window</b> (a "bucket"). Each slice is copied to three database nodes. A server with hundreds of thousands of people sends <b>orders of magnitude more messages</b> than a small group of friends.</p></div>
        <div class="beat"><span class="lbl">What broke</span><p>"Lots of concurrent reads as users interact with servers can hotspot a partition." Reads and writes needed agreement from several copies, so <b>every query on the nodes that held the hot slice got slower</b>. The post says this "frequently affected latency across our entire database cluster." Unbounded concurrency led to "cascading latency."</p></div>
        <div class="beat"><span class="lbl">What they changed</span><p>They put small <b>data services</b> between the app and the database: one endpoint per query and no business logic. These services do <b>request coalescing</b>: "If multiple users are requesting the same row at the same time, we'll only query the database once." Requests are routed by <b>consistent hashing on the channel ID</b>, so all reads for one channel reach the same instance and can be merged.</p></div>
        <div class="beat"><span class="lbl">What improved</span><p>Together with a database migration finished in 2022-05, they went from <b>177 nodes to 72</b>. P99 latency for loading old messages went from <b>40–125 ms to 15 ms</b>. P99 for inserts went from <b>5–70 ms to a steady 5 ms</b>. (These numbers cover the whole project, not coalescing alone.)</p></div>
      </div>
      <div class="callout c-num"><span class="tag">Real numbers: the ceiling of one partition</span>
        <ul>
          <li>In Amazon DynamoDB (a managed key-value database), each physical partition supports <b>3,000 read units and 1,000 write units per second</b>. One key always lives on one partition, so one key cannot go faster than that.</li>
          <li>The same docs suggest <b>write sharding</b>: add a suffix from <b>1 to 200</b> to a busy key, like <code>2014-07-09.1</code> to <code>2014-07-09.200</code>. The price: to read one day, you must query <b>all 200 keys and merge</b> the results.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">The concept</div>
      <h2>Eight checkout counters, one famous product</h2>
      <p>A shop has 8 checkout counters. Customers go to a counter by the first letter of their surname, so the queues stay about equal. Then a famous singer comes to sign albums at counter 4.</p>
      <div class="analogy">
        <div class="tile"><span class="t">The problem</span><p>Counter 4 has a queue out of the door. The other 7 are half empty. Regular customers who happen to belong at counter 4 also wait for an hour.</p></div>
        <div class="tile"><span class="t">Add counters?</span><p>Opening 8 more counters does nothing. The singer is still at one counter.</p></div>
        <div class="tile"><span class="t">Real fixes</span><p>Seat the singer at 4 counters (split). Sign one poster for each group in line (coalesce). Hand out pre-signed photos at the door (cache).</p></div>
      </div>
      <ul>
        <li><b>Shard / partition</b>: one slice of the data, owned by one machine (plus its copies).</li>
        <li><b>Hot key</b>: a single key that gets a big share of all requests, like a celebrity profile or a live match.</li>
        <li><b>Noisy neighbour</b>: unrelated keys on the same shard that suffer because of the hot key.</li>
        <li><b>Request coalescing</b>: when many identical reads arrive together, send one to the database and share the answer.</li>
        <li><b>TTL (time to live)</b>: how long a cached copy is used before it is fetched again.</li>
      </ul>

      <div class="callout c-key"><span class="tag">Key idea</span>
        <p>Hashing spreads <b>keys</b> evenly, not <b>requests</b>. Real traffic is skewed: a few keys get most of it. The limit on one key is the limit of <b>one shard</b>, whatever the size of your cluster.</p></div>

      <div class="tbl"><table>
        <thead><tr><th>Fix</th><th>Good for</th><th>What it costs</th><th>How it fails</th></tr></thead>
        <tbody>
          <tr><td><b>More shards</b></td><td>Many keys growing evenly</td><td>More machines</td><td class="t-bad">Does nothing for one hot key</td></tr>
          <tr><td><b>Split the key</b><br><small>key#1 … key#N on different shards</small></td><td>Hot reads <i>and</i> hot writes</td><td>Writes go to N copies, or reads must merge N parts</td><td class="t-meh">N too small for a spike; copies drift apart</td></tr>
          <tr><td><b>Request coalescing</b></td><td>Many identical reads at the same moment</td><td>Requests for one key must reach the same instance</td><td class="t-meh">Random routing spreads them and kills the merge</td></tr>
          <tr><td><b>Local cache with TTL</b></td><td>Read-heavy keys that can be a little old</td><td>Data up to one TTL stale</td><td class="t-meh">Every cache expires at once (see cache stampedes)</td></tr>
          <tr><td><b>Per-key rate limit</b></td><td>Abuse or runaway clients</td><td>Some users get an error</td><td class="t-good">Fails visibly; protects the neighbours</td></tr>
        </tbody>
      </table></div>

      <div class="callout c-gotcha"><span class="tag">Gotchas</span>
        <ul>
          <li><b>Averages hide it.</b> A cluster at 50% can have one shard at 150%. Watch the <b>busiest shard</b>, not the mean.</li>
          <li><b>Hot keys move.</b> Today it is one match; tomorrow a viral post. Detect them live (sample requests and count the top keys) instead of hard-coding a list.</li>
          <li><b>Writes are harder than reads.</b> Caching and coalescing only help reads. A hot counter, like stock left in a flash sale, needs splitting into sub-counters.</li>
          <li><b>Copies are not free.</b> Splitting into 200 parts means 200 queries to read the whole thing back.</li>
        </ul></div>
    </section>

    <section id="lab">
      <div class="intro">
        <div class="eyebrow">Interactive lab</div>
        <h2>The final-match chat</h2>
        <p><b>Try this:</b> keep every shard under its capacity line while a huge crowd opens the same match chat, without serving data that is too old.</p>
        <p class="hint">A chat app keeps messages in a sharded database. Each shard handles 1,000 reads per second and drops requests that wait more than 0.5 s. One key, the final-match chat, gets a share of all reads. Both lanes get the same traffic. The left lane sends every read for that key to its one shard. The right lane uses the fix you pick.</p>
      </div>
      <div class="bench">
        <div class="controls">
          <div class="btns">
            <button type="button" :class="['lbtn', spike ? '' : 'primary']" :disabled="spike" @click="startSpike">{{ spike ? 'Big moment… (' + spikeLeft + ' s)' : 'Goal! Everyone opens it' }}</button>
          </div>
          <div class="ctl"><label for="hk-traffic">Total reads <output>{{ cfg.traffic.toLocaleString('en') }}/s</output></label><input id="hk-traffic" v-model.number="cfg.traffic" type="range" min="2000" max="7000" step="250"><small>Spread over all keys.</small></div>
          <div class="ctl"><label for="hk-hot">Share for the hot key <output>{{ cfg.hot }}%</output></label><input id="hk-hot" v-model.number="cfg.hot" type="range" min="0" max="60" step="5"><small>The "Goal!" button triples it for 8 s.</small></div>
          <div class="ctl"><span class="lbl">Shards</span>
            <div class="seg" role="group" aria-label="Number of shards">
              <button v-for="n in [8, 16]" :key="n" type="button" :aria-pressed="cfg.shards === n" @click="setShards(n)">{{ n }}</button>
            </div><small>Same for both lanes.</small></div>
          <div class="ctl"><span class="lbl">Fix in the right lane</span>
            <div class="seg" role="group" aria-label="Fix">
              <button type="button" :aria-pressed="cfg.fix === 'split'" @click="cfg.fix = 'split'">Split</button>
              <button type="button" :aria-pressed="cfg.fix === 'coalesce'" @click="cfg.fix = 'coalesce'">Coalesce</button>
              <button type="button" :aria-pressed="cfg.fix === 'cache'" @click="cfg.fix = 'cache'">Cache</button>
            </div></div>
          <div v-if="cfg.fix === 'split'" class="ctl"><span class="lbl">Copies of the key</span>
            <div class="seg" role="group" aria-label="Copies of the hot key">
              <button v-for="n in [2, 4, 8]" :key="n" type="button" :aria-pressed="cfg.copies === n" @click="cfg.copies = n">{{ n }}</button>
            </div><small>Each read picks one copy. Each new message is written to all copies.</small></div>
          <div v-if="cfg.fix === 'coalesce'" class="ctl"><span class="lbl">How reads reach the 16 service instances</span>
            <div class="seg" role="group" aria-label="Routing">
              <button type="button" :aria-pressed="cfg.route === 'key'" @click="cfg.route = 'key'">By key</button>
              <button type="button" :aria-pressed="cfg.route === 'any'" @click="cfg.route = 'any'">Any instance</button>
            </div><small>Each instance sends at most one query per key every 10 ms and shares the answer.</small></div>
          <div v-if="cfg.fix === 'cache'" class="ctl"><label for="hk-ttl">Cache TTL <output>{{ cfg.ttl }} s</output></label><input id="hk-ttl" v-model.number="cfg.ttl" type="range" min="0.1" max="5" step="0.1"><small>20 app servers each keep their own copy and refresh it once per TTL.</small></div>
          <div class="btns">
            <button type="button" class="lbtn" :aria-pressed="!running" @click="running = !running">{{ running ? 'Pause' : 'Play' }}</button>
            <button type="button" class="lbtn" @click="resetAll">Reset</button>
          </div>
        </div>
        <div class="scope">
          <div class="scope-head">
            <div class="legend">
              <span><i class="sq" style="background:var(--c-1)"></i>other keys</span>
              <span><i class="sq" style="background:var(--c-6)"></i>hot key</span>
              <span><i class="sq striped"></i>over capacity (dropped)</span>
              <span><svg width="26" height="8" aria-hidden="true"><line x1="0" y1="4" x2="26" y2="4" stroke="var(--ink)" stroke-width="2" stroke-dasharray="5 3" /></svg>capacity, 1,000/s</span>
            </div>
            <span class="clock">t = {{ simSec.toFixed(0) }} s<template v-if="spike"> · <b class="t-bad">big moment</b></template></span>
          </div>
          <div class="hk-lanes">
            <div v-for="(l, i) in LANES" :key="l.id" class="hk-lane">
              <div class="hk-lane-head"><h3><i class="sq" :style="{ background: 'var(' + l.color + ')' }"></i>{{ i === 0 ? l.name : FIXNAME[cfg.fix] }}</h3><span :class="['pill', views[i]!.pill.cls]">{{ views[i]!.pill.text }}</span></div>
              <canvas :ref="el => setCv(el, i)" role="img" :aria-label="'Load per shard for ' + l.name + '. ' + views[i]!.aria"></canvas>
              <p class="hk-line">Busiest shard: <b>{{ views[i]!.hotName }}</b> · Cluster average: <b>{{ views[i]!.avg }}</b> · Hot-key reads reaching the database: <b>{{ views[i]!.dbHot }}</b>/s</p>
              <div class="stats">
                <div :class="['stat', { alert: views[i]!.maxBad }]"><span class="v">{{ views[i]!.max }}</span><span class="k">Busiest shard load</span></div>
                <div :class="['stat', { alert: views[i]!.failBad }]"><span class="v">{{ views[i]!.fail }}</span><span class="k">Reads dropped</span></div>
                <div :class="['stat', { alert: views[i]!.otherBad }]"><span class="v">{{ views[i]!.other }}</span><span class="k">Other chats' reads dropped</span></div>
                <div :class="['stat', { alert: views[i]!.p99Bad }]"><span class="v">{{ views[i]!.p99 }}</span><span class="k">P99 read time</span></div>
              </div>
              <p class="hk-line">Price paid: <b>{{ views[i]!.cost }}</b></p>
            </div>
          </div>
          <div class="chart">
            <h3>Busiest shard load, last 60 s</h3>
            <div class="legend">
              <span v-for="(l, i) in LANES" :key="l.id"><svg width="26" height="8" aria-hidden="true"><line x1="0" y1="4" x2="26" y2="4" :stroke="'var(' + l.color + ')'" stroke-width="3" :stroke-dasharray="DASH[i]" /></svg>{{ i === 0 ? l.name : FIXNAME[cfg.fix] }}</span>
              <span><i class="sq band"></i>big moment</span>
            </div>
            <canvas ref="cvChart" role="img" aria-label="Line chart of the busiest shard's load, as a percentage of capacity, for both lanes over time"></canvas>
          </div>
          <div class="try">
            <h3>Try this</h3>
            <ol>
              <li>With the hot key at <b>30%</b>, the left lane's cluster average is only about 50%, but shard S4 is at about <b>155%</b>. It drops reads, and other chats on S4 fail too. Now switch to <b>16 shards</b>. The average halves, but S4 stays above capacity. More shards do not fix a hot key.</li>
              <li>Pick <b>Split</b> with <b>4 copies</b>: the right lane is calm. Press <b>Goal!</b>: 4 copies are not enough for triple traffic. Try <b>8</b>. Look at the price: every new message is now written 8 times.</li>
              <li>Pick <b>Coalesce</b> and press <b>Goal!</b>. With routing <b>By key</b>, only about 100 hot reads per second reach the database. Switch to <b>Any instance</b>: 16 instances each send their own query and the shard overloads again. Discord routes by channel ID for this reason. Finally try <b>Cache</b> with a 0.1 s TTL and then 5 s: both are calm, but users may see messages that are seconds old.</li>
            </ol>
          </div>
        </div>
      </div>
    </section>

    <section id="solve">
      <div class="eyebrow">Solve it</div>
      <h2>The flash sale that starts at noon</h2>
      <div class="scenario">
        <p><b>Scenario.</b> An online marketplace runs a flash sale: 10,000 units of one phone at a big discount. The sale starts at 12:00 local time in one region, which is 04:00 UTC. That region's users are mostly on mobile networks, some of them slow.</p>
        <p>Two keys get hot. The <b>product page</b> is read by millions of people who refresh again and again. The <b>stock counter</b> is written once per order. Both keys sit on a single shard. In a test run that shard hit 100% in seconds, and orders for <i>other</i> products on the same shard started failing.</p>
        <p><b>Design it so the sale survives the first minute, nobody gets sold a phone that does not exist, and other products keep working.</b></p>
      </div>
      <details><summary>Hint 1: reads and writes need different fixes</summary><div class="dbody"><p>The page can be a little old. The stock count cannot go below zero. Which tools from the table fit each one?</p></div></details>
      <details><summary>Hint 2: split the counter, not the truth</summary><div class="dbody"><p>What if the 10,000 units were cut into smaller piles, each with its own counter on a different shard?</p></div></details>
      <details><summary>Hint 3: you know it is coming</summary><div class="dbody"><p>This hot key has a start time. What can you prepare before 04:00 UTC, and how will you spot the hot keys you did not plan for?</p></div></details>
      <details class="answer"><summary>Reveal the model answer</summary><div class="dbody">
        <ul>
          <li><b>Product page (hot reads)</b>: serve it from a CDN and edge cache with a short TTL, plus a local cache in each app server. Show the stock as a rough band ("few left") so it can be a few seconds old. Put request coalescing in front of the database, with requests routed by product ID, so a cache miss turns into one query, not thousands.</li>
          <li><b>Stock counter (hot writes)</b>: split the 10,000 units into, say, 50 sub-counters of 200 units, each on a different shard. An order picks a random sub-counter and does an atomic "subtract 1 only if above 0". If that pile is empty, it tries another. It never oversells, and write load is spread 50 ways.</li>
          <li><b>Queue the buyers</b>: put a waiting room or queue in front of checkout, so the order rate matches what the counters can take. Tell mobile users their place in line instead of letting them retry.</li>
          <li><b>Protect the neighbours</b>: move the sale's keys to their own shards before the sale starts, and add a per-key rate limit so one key cannot take over a shared shard.</li>
          <li><b>Prepare and detect</b>: warm the caches and split the counter before 04:00 UTC. Sample live traffic and count the top keys every few seconds, so a surprise hot key (a viral accessory) is found and split or cached automatically.</li>
          <li><b>Proof</b>: run a load test with skewed traffic, not even traffic. Watch the busiest shard, not the average, plus failure rate for other products.</li>
        </ul></div></details>
    </section>

    <section>
      <div class="eyebrow">In practice</div>
      <h2>Where this lives in real systems</h2>
      <div class="prac">
        <div class="prow"><b>Key design</b><p>Pick partition keys with many distinct values. For keys you know will be hot, add a suffix (random, or calculated from an ID so single items can still be found) and merge on read.</p></div>
        <div class="prow"><b>Data access layer</b><p>A thin service in front of the database can merge identical concurrent reads. It only works if requests for one key are routed to the same instance, for example with consistent hashing.</p></div>
        <div class="prow"><b>Caches</b><p>A small in-process cache with a short TTL absorbs the hottest keys before they reach a shared cache or database. Add jitter to the TTL so copies do not all expire together.</p></div>
        <div class="prow"><b>Managed databases</b><p>Some managed databases split a busy partition automatically when they see heat. It helps with a hot range of keys, but one single key still lives on one partition.</p></div>
        <div class="prow"><b>Monitoring</b><p>Alert on the busiest shard and on the top keys by request count. A per-shard view finds in seconds what an average hides for hours.</p></div>
      </div>
    </section>

    <section>
      <div class="eyebrow">Recap</div>
      <div class="recap">
        <h2>Remember this</h2>
        <ul>
          <li>Sharding spreads keys, not traffic. <b>One key can never be faster than one shard.</b></li>
          <li>A hot key also hurts its neighbours: every other key on that shard gets slow.</li>
          <li>Split keys for hot writes; coalesce and cache for hot reads. Each has a price: write fan-out, routing rules, staleness.</li>
          <li>Watch the busiest shard and the top keys, not the cluster average.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">Sources</div>
      <h2>Read the originals</h2>
      <ol class="sources">
        <li><a href="https://discord.com/blog/how-discord-stores-trillions-of-messages" target="_blank" rel="noopener">How Discord Stores Trillions of Messages</a>: Discord Engineering, Bo Ingram, 2023-03-06 (partitioning by channel and time bucket, hot partitions, data services with request coalescing and consistent-hash routing, 177 to 72 nodes, P99 latencies)</li>
        <li><a href="https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-sharding.html" target="_blank" rel="noopener">Using write sharding to distribute workloads evenly</a>: Amazon DynamoDB Developer Guide (random and calculated suffixes 1–200, query every suffix and merge)</li>
        <li><a href="https://aws.amazon.com/blogs/database/part-1-scaling-dynamodb-how-partitions-hot-keys-and-split-for-heat-impact-performance/" target="_blank" rel="noopener">Scaling DynamoDB: How partitions, hot keys, and split for heat impact performance (Part 1)</a>: AWS Database Blog, Jason Hunter and Vivek Natarajan, 2023-01-30 (3,000 read units and 1,000 write units per second per partition)</li>
      </ol>
    </section>
  </div>
</template>

<script setup lang="ts">
// Hot key lab: a fluid model of a sharded database. Each shard serves CAP reads/s and keeps
// a queue of at most TIMEOUT worth of work; anything beyond that is dropped.
// Lane 0 sends every read for the hot key to one shard. Lane 1 applies the chosen fix.
type Fix = 'split' | 'coalesce' | 'cache'
const LANES = [
  { id: 'naive', name: 'One key, one shard', color: '--c-2' },
  { id: 'fix', name: 'With a fix', color: '--c-3' },
]
const FIXNAME: Record<Fix, string> = { split: 'Split into copies', coalesce: 'Request coalescing', cache: 'Local cache' }
const DASH = ['6 3', '']
const CAP = 1000, TIMEOUT = 0.5, BASE = 4, APP = 20, SVC = 16, WINDOW = 10, HOT = 3, HIST = 60, SPIKE_S = 8, SPIKE_X = 3
const cfg = reactive({ traffic: 4000, hot: 30, shards: 8, fix: 'split' as Fix, copies: 4, route: 'key' as 'key' | 'any', ttl: 1 })
const running = ref(true)
const simSec = ref(0)
const spike = ref(false)
const spikeLeft = ref(0)

interface View { max: string, fail: string, other: string, p99: string, avg: string, dbHot: string, hotName: string, cost: string, aria: string, maxBad: boolean, failBad: boolean, otherBad: boolean, p99Bad: boolean, pill: { text: string, cls: string } }
const blankView = (): View => ({ max: '–', fail: '0%', other: '0%', p99: '–', avg: '–', dbHot: '0', hotName: '–', cost: '–', aria: '', maxBad: false, failBad: false, otherBad: false, p99Bad: false, pill: { text: 'healthy', cls: 'ok' } })
const views = reactive<View[]>(LANES.map(blankView))

function mulberry(s: number) {
  return () => { s = (s + 0x6D2B79F5) | 0; let t = Math.imul(s ^ (s >>> 15), 1 | s); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296 }
}
let rnd = mulberry(11)
const pct = (x: number) => (x > 0 && x < 10 ? x.toFixed(1) : x.toFixed(0)) + '%'
const fmtMs = (ms: number) => (ms < 1000 ? Math.round(ms) + ' ms' : (ms / 1000).toFixed(1) + ' s')
const num = (x: number) => Math.round(x).toLocaleString('en')

// Rates the current settings produce, in reads per second.
function rates() {
  const hotUser = cfg.traffic * cfg.hot / 100 * (spike.value ? SPIKE_X : 1)
  const rest = cfg.traffic * (1 - cfg.hot / 100)
  return { hotUser, rest }
}
// Where hot-key reads land on the database, per shard, for one lane. Also how many are served without the database.
function hotPlacement(fixLane: boolean, n: number, hotUser: number) {
  const db = new Array(n).fill(0) as number[]
  let viaDb = hotUser, cacheHits = 0
  if (!fixLane) db[HOT % n] = hotUser
  else if (cfg.fix === 'split') {
    const k = Math.min(cfg.copies, n)
    for (let i = 0; i < k; i++) db[(HOT + i) % n] += hotUser / k
  } else if (cfg.fix === 'coalesce') {
    const inst = cfg.route === 'key' ? 1 : SVC
    viaDb = Math.min(hotUser, inst * 1000 / WINDOW)
    db[HOT % n] = viaDb
  } else {
    viaDb = Math.min(hotUser, APP / cfg.ttl)
    db[HOT % n] = viaDb
    cacheHits = hotUser - viaDb
  }
  return { db, viaDb, cacheHits }
}

class Lane {
  fixLane: boolean
  q: number[] = []
  noise: number[] = []
  m = { max: 0, avg: 0, fail: 0, other: 0, p99: 0, db: 0 }
  hist: number[] = []
  cv: HTMLCanvasElement | null = null
  load: { rest: number, hot: number }[] = []
  constructor(fixLane: boolean) { this.fixLane = fixLane; this.resize() }
  resize() {
    const n = cfg.shards
    this.q = new Array(n).fill(0); this.noise = new Array(n).fill(1)
    this.load = Array.from({ length: n }, () => ({ rest: 0, hot: 0 }))
  }
  step(dt: number) {
    const n = cfg.shards, s = dt / 1000
    if (this.q.length !== n) this.resize()
    const { hotUser, rest } = rates()
    const place = hotPlacement(this.fixLane, n, hotUser)
    const f: number[] = [], lat: number[] = []
    let maxU = 0, sumIn = 0, failRest = 0
    for (let i = 0; i < n; i++) {
      this.noise[i] = Math.min(1.12, Math.max(0.88, this.noise[i]! + (rnd() - 0.5) * 0.04))
      const r = (rest / n) * this.noise[i]!, h = place.db[i]!
      const inn = r + h
      this.load[i] = { rest: r, hot: h }
      let q = this.q[i]! + (inn - CAP) * s
      if (q < 0) q = 0
      const qmax = CAP * TIMEOUT
      const drop = Math.max(0, q - qmax)
      this.q[i] = Math.min(q, qmax)
      const fi = inn > 0 ? Math.min(1, drop / s / inn) : 0
      const u = inn / CAP
      f.push(fi)
      lat.push(BASE / (1 - Math.min(u, 0.9)) + (this.q[i]! / CAP) * 1000)
      maxU = Math.max(maxU, u); sumIn += inn
      failRest += r * fi
    }
    // Who gets what: weights of (latency, traffic) pairs for a P99.
    const pairs: [number, number][] = []
    let failHot = 0
    for (let i = 0; i < n; i++) {
      const r = this.load[i]!.rest
      pairs.push([lat[i]!, r * (1 - f[i]!)]); pairs.push([TIMEOUT * 1000, r * f[i]!])
    }
    // Hot-key user requests: each follows the fate of the database read that serves it.
    const hotShards = place.db.map((v, i) => [v, i] as const).filter(([v]) => v > 0)
    const servedByDb = hotUser - place.cacheHits
    for (const [v, i] of hotShards) {
      const share = place.viaDb > 0 ? (v / place.viaDb) * servedByDb : 0
      pairs.push([lat[i]!, share * (1 - f[i]!)]); pairs.push([TIMEOUT * 1000, share * f[i]!])
      failHot += share * f[i]!
    }
    if (place.cacheHits > 0) pairs.push([1, place.cacheHits])
    pairs.sort((a, b) => a[0] - b[0])
    const tot = pairs.reduce((a, p) => a + p[1], 0)
    let acc = 0, p99 = 0
    for (const [l, w] of pairs) { acc += w; if (acc >= tot * 0.99) { p99 = l; break } }
    const total = hotUser + rest
    const now = {
      max: maxU * 100, avg: (sumIn / (n * CAP)) * 100, fail: total ? ((failRest + failHot) / total) * 100 : 0,
      other: rest ? (failRest / rest) * 100 : 0, p99, db: place.viaDb,
    }
    const a = 1 - Math.exp(-dt / 700)
    for (const k of Object.keys(now) as (keyof typeof now)[]) this.m[k] += (now[k] - this.m[k]) * a
  }
  view(): View {
    const m = this.m, n = cfg.shards
    let hi = 0
    this.load.forEach((l, i) => { if (l.rest + l.hot > this.load[hi]!.rest + this.load[hi]!.hot) hi = i })
    let cost = 'nothing extra, and nothing protects the hot shard'
    if (this.fixLane) {
      if (cfg.fix === 'split') cost = `each new message is written ${Math.min(cfg.copies, n)} times`
      else if (cfg.fix === 'coalesce') cost = cfg.route === 'key' ? 'reads for one key must go to one instance' : 'random routing: little to merge'
      else cost = `messages can be up to ${cfg.ttl.toFixed(1)} s old`
    }
    const pill = m.fail > 2 ? { text: 'dropping reads', cls: 'bad' } : m.max > 85 ? { text: 'running hot', cls: 'warn' } : { text: 'healthy', cls: 'ok' }
    return {
      max: pct(m.max), avg: pct(m.avg), fail: pct(m.fail), other: pct(m.other), p99: fmtMs(m.p99), dbHot: num(m.db), hotName: 'S' + (hi + 1),
      cost, maxBad: m.max > 100, failBad: m.fail > 1, otherBad: m.other > 1, p99Bad: m.p99 > 200, pill,
      aria: `Busiest shard S${hi + 1} at ${pct(m.max)} of capacity. ${pct(m.fail)} of reads dropped.`,
    }
  }
}

let lanes: Lane[] = []
let t = 0, nextHist = 1000, spikeEnd = 0, epoch = 0
const spikeHist: boolean[] = []
function newLanes() {
  const old = lanes
  lanes = LANES.map((_, i) => new Lane(i === 1))
  lanes.forEach((l, i) => { l.cv = old[i]?.cv ?? null })
}
function step(dt: number) {
  t += dt
  if (spike.value) { spikeLeft.value = Math.max(0, Math.ceil((spikeEnd - t) / 1000)); if (t >= spikeEnd) spike.value = false }
  for (const l of lanes) l.step(dt)
  while (t >= nextHist) {
    for (const l of lanes) { l.hist.push(l.m.max); if (l.hist.length > HIST) l.hist.shift() }
    spikeHist.push(spike.value); if (spikeHist.length > HIST) spikeHist.shift()
    nextHist += 1000
  }
}
function startSpike() { spike.value = true; spikeEnd = t + SPIKE_S * 1000; spikeLeft.value = SPIKE_S }
function setShards(n: number) { cfg.shards = n; for (const l of lanes) l.resize() }
function resetAll() {
  epoch++; rnd = mulberry(11 + epoch); t = 0; nextHist = 1000; spike.value = false; spikeHist.length = 0
  newLanes(); LANES.forEach((_, i) => { views[i] = blankView() })
}
newLanes()

const cvs: (HTMLCanvasElement | null)[] = []
function setCv(el: unknown, i: number) { cvs[i] = (el as HTMLCanvasElement) || null; if (lanes[i]) lanes[i]!.cv = cvs[i]! }
const cvChart = ref<HTMLCanvasElement>()

interface Cols { ink: string, muted: string, line: string, surface: string, bad: string, other: string, hot: string, lane: string[], fm: string }
const fallback: Cols = { ink: '#111', muted: '#666', line: '#ccc', surface: '#fff', bad: '#c33', other: '#4f46e5', hot: '#be3a8f', lane: ['#d97706', '#15803d'], fm: 'monospace' }
let cols: Cols = fallback
function readColors() {
  const cs = getComputedStyle(document.documentElement), g = (n: string) => cs.getPropertyValue(n).trim()
  cols = { ink: g('--ink') || fallback.ink, muted: g('--muted') || fallback.muted, line: g('--line') || fallback.line, surface: g('--surface') || fallback.surface, bad: g('--bad') || fallback.bad, other: g('--c-1') || fallback.other, hot: g('--c-6') || fallback.hot, lane: LANES.map((l, i) => g(l.color) || fallback.lane[i]!), fm: g('--f-mono') || fallback.fm }
}
function fit(cv: HTMLCanvasElement) {
  const dpr = window.devicePixelRatio || 1, w = cv.clientWidth, h = cv.clientHeight
  if (!w || !h) return null
  if (cv.width !== Math.round(w * dpr) || cv.height !== Math.round(h * dpr)) { cv.width = Math.round(w * dpr); cv.height = Math.round(h * dpr) }
  const ctx = cv.getContext('2d')!
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0); ctx.clearRect(0, 0, w, h)
  return { ctx, w, h }
}
function hatch(ctx: CanvasRenderingContext2D, x: number, y: number, w: number, h: number) {
  ctx.save(); ctx.beginPath(); ctx.rect(x, y, w, h); ctx.clip()
  ctx.fillStyle = cols.bad; ctx.fillRect(x, y, w, h)
  ctx.strokeStyle = cols.surface; ctx.lineWidth = 2.5
  for (let d = -h; d < w + h; d += 8) { ctx.beginPath(); ctx.moveTo(x + d, y + h); ctx.lineTo(x + d + h, y); ctx.stroke() }
  ctx.restore()
}
function drawLane(l: Lane) {
  if (!l.cv) return
  const f = fit(l.cv); if (!f) return
  const { ctx, w, h } = f, c = cols, n = l.load.length
  const left = 4, right = 4, top = 8, bottom = 24, pw = w - left - right, ph = h - top - bottom
  const peak = Math.max(...l.load.map(x => x.rest + x.hot)) / CAP
  const maxU = Math.max(1.6, Math.ceil(peak * 2) / 2 + 0.25)
  const y = (u: number) => top + ph - (Math.min(u, maxU) / maxU) * ph
  const slot = pw / n, bw = Math.max(4, slot * 0.7)
  ctx.font = `14px ${c.fm}`; ctx.textAlign = 'center'
  l.load.forEach((ld, i) => {
    const x = left + i * slot + (slot - bw) / 2
    const ur = ld.rest / CAP, uh = ld.hot / CAP
    ctx.fillStyle = c.other; ctx.fillRect(x, y(ur), bw, y(0) - y(ur))
    if (uh > 0) { ctx.fillStyle = c.hot; ctx.fillRect(x, y(ur + uh), bw, y(ur) - y(ur + uh)) }
    if (ur + uh > 1) hatch(ctx, x, y(ur + uh), bw, y(1) - y(ur + uh))
    if (slot >= 26 || i % 2 === 0) { ctx.fillStyle = c.muted; ctx.fillText('S' + (i + 1), x + bw / 2, h - 6) }
  })
  ctx.strokeStyle = c.ink; ctx.lineWidth = 2; ctx.setLineDash([5, 3])
  ctx.beginPath(); ctx.moveTo(left, y(1)); ctx.lineTo(w - right, y(1)); ctx.stroke(); ctx.setLineDash([])
}
function drawChart() {
  const cv = cvChart.value; if (!cv) return
  const f = fit(cv); if (!f) return
  const { ctx, w, h } = f, c = cols
  const left = 54, right = 12, top = 10, bottom = 10, pw = w - left - right, ph = h - top - bottom
  const peak = Math.max(120, ...lanes.flatMap(l => l.hist))
  const max = Math.ceil(peak / 50) * 50
  const y = (v: number) => top + ph - (Math.min(max, v) / max) * ph
  const xAt = (j: number, n: number) => left + pw * ((j + HIST - n) / (HIST - 1))
  ctx.fillStyle = c.bad; ctx.globalAlpha = 0.12
  spikeHist.forEach((o, j) => { if (o) { const x0 = Math.max(left, xAt(j - 0.5, spikeHist.length)), x1 = Math.min(w - right, xAt(j + 0.5, spikeHist.length)); ctx.fillRect(x0, top, x1 - x0, ph) } })
  ctx.globalAlpha = 1
  ctx.font = `14px ${c.fm}`; ctx.textAlign = 'right'; ctx.lineWidth = 1
  const stepG = max > 300 ? 100 : 50
  for (let g = 0; g <= max; g += stepG) {
    const gy = y(g); ctx.strokeStyle = c.line; ctx.beginPath(); ctx.moveTo(left, gy); ctx.lineTo(w - right, gy); ctx.stroke()
    ctx.fillStyle = c.muted; ctx.fillText(g + '%', left - 6, gy + 5)
  }
  ctx.strokeStyle = c.ink; ctx.setLineDash([5, 3]); ctx.lineWidth = 1.5
  ctx.beginPath(); ctx.moveTo(left, y(100)); ctx.lineTo(w - right, y(100)); ctx.stroke(); ctx.setLineDash([])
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
        if (uiAcc >= 300) { uiAcc = 0; lanes.forEach((l, i) => { views[i] = l.view() }); simSec.value = t / 1000 }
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
.legend i.sq, .hk-lane-head i.sq { width: 14px; height: 14px; border-radius: 3px; display: inline-block; margin-right: 6px; }
.legend i.striped { background: repeating-linear-gradient(135deg, var(--bad) 0 4px, var(--surface) 4px 6px); }
.legend i.band { background: color-mix(in srgb, var(--bad) 18%, transparent); border: 1px solid var(--line); }
.legend svg { margin-right: 6px; }
.hk-lanes { display: grid; grid-template-columns: 1fr; gap: 14px; }
@container (min-width: 1000px) { .hk-lanes { grid-template-columns: 1fr 1fr; } }
.hk-lane { border: 1px solid var(--line); border-radius: var(--r-md); padding: 14px; display: flex; flex-direction: column; gap: 10px; min-width: 0; background: var(--bg); }
.hk-lane-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
.hk-lane-head h3 { font-size: 1.05rem; display: inline-flex; align-items: center; }
.hk-lane canvas { height: 170px; }
.hk-line { font-size: .9rem; color: var(--muted); }
.hk-line b { color: var(--ink); font-family: var(--f-mono); font-weight: 500; }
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
