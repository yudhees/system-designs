<!-- sdl:title: Power of Two Choices -->
<!-- sdl:topic: Load Balancing -->
<template>
  <div class="labdoc">
    <header class="hero">
      <div class="eyebrow">System Design Lab · 2026-11-29 · Load Balancing</div>
      <h1>Pick two servers, keep the better one</h1>
      <p class="hook">Uber's servers each got almost the same number of requests, within 0.1% of each other. Their CPU use still "varied greatly". Even traffic did not mean even work.</p>
      <div class="tldr">
        <b class="tag">TL;DR</b>
        <p>Sending every server the same number of requests is not the same as giving them the same amount of work. Servers run at different speeds, requests take different times, and a load balancer's view of the servers is always a little out of date.</p>
        <p>The <b>power of two choices</b>: pick <b>two servers at random</b> and send the request to the less busy one. It is almost as good as checking every server, it costs almost nothing, and it does not cause a stampede when the load data is old.</p>
      </div>
    </header>

    <section>
      <div class="eyebrow">The real-world problem</div>
      <h2>Uber: equal requests, unequal CPU</h2>
      <p>Uber runs over 4,000 microservices (small services that call each other over the network). Calls between them go through a proxy that picks a backend server for each request.</p>
      <div class="story">
        <div class="beat"><span class="lbl">What happened</span><p>The proxy used <b>least-pending</b>: send each request to the server with the fewest requests still waiting for a reply. Request counts were nearly equal, with a difference <b>below 0.1%</b> for most services.</p></div>
        <div class="beat"><span class="lbl">What broke</span><p>CPU use per server "varied greatly". Hardware models in the fleet differed, with <b>up to 2× different weights</b> between hosts. Even "theoretically identical hardware" performed differently. Noisy neighbours (other jobs on the same machine) explained <b>less than 20%</b> of the gap.</p></div>
        <div class="beat"><span class="lbl">What they changed</span><p>Backends now report how many requests they are processing in a <b>response header</b>, about <b>8 bytes per request</b>. Clients pick between servers with <b>power of two random choices</b> using that number. They also fixed hardware settings and added weights per host type.</p></div>
        <div class="beat"><span class="lbl">What improved</span><p>After <b>over 300 simulations</b> and a rollout to their top 100 services, <b>P99 CPU use fell by 12% on average</b>, and by <b>over 30%</b> for some services.</p></div>
      </div>
      <div class="callout c-num"><span class="tag">Real numbers from other teams</span>
        <ul>
          <li><b>Dropbox (2019-09-18)</b>: their proxy already used "random N choices" with N = 2, which "showed benefits compared with round-robin and least-connections". They added a utilization score that each server sends back in a response header.</li>
          <li><b>HAProxy load test (2019-02-15)</b>: with moderate CPU contention, power of two had <b>peak connection counts about 30% lower</b> than round robin and random, with the same throughput. Afterwards HAProxy changed its random algorithm's default from one draw to <b>two</b>.</li>
          <li><b>The theory</b>: Mitzenmacher showed that going from 1 random choice to <b>2 choices gives an exponential improvement</b> in waiting time. Going to 3 is "only a constant factor better" than 2.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">The concept</div>
      <h2>Choosing a supermarket checkout</h2>
      <div class="analogy">
        <div class="tile"><span class="t">Random</span><p>Close your eyes and walk to any checkout. Sometimes you pick the one with eight full carts.</p></div>
        <div class="tile"><span class="t">Round robin</span><p>Shoppers take turns: lane 1, lane 2, lane 3. It ignores the slow cashier and the huge cart.</p></div>
        <div class="tile"><span class="t">Least loaded, old data</span><p>A screen shows queue lengths, updated once a minute. Everyone runs to the "shortest" lane at the same time. Now it is the longest.</p></div>
        <div class="tile"><span class="t">Two choices</span><p>Look at two random lanes and join the shorter one. Shoppers spread out, and nobody needs the whole picture.</p></div>
      </div>
      <ul>
        <li><b>Load</b>: how busy a server is right now, for example requests in flight or CPU use.</li>
        <li><b>Stale data</b>: load numbers that are already old when the balancer uses them. With many balancers and fast traffic, all data is a little stale.</li>
        <li><b>Herding</b>: many balancers see the same "best" server and all send to it at once, so it overloads.</li>
        <li><b>P99 latency</b>: the time that 99% of requests beat. It shows what your slowest users feel.</li>
      </ul>

      <div class="callout c-key"><span class="tag">Key idea</span>
        <p>Two random choices use <b>real load data</b>, unlike random. But each request looks at a different random pair, so they <b>do not all agree on one "best" server</b>. That is why it resists herding.</p></div>

      <div class="tbl"><table>
        <thead><tr><th>Algorithm</th><th>Load data needed</th><th>Mixed hardware</th><th>Stale data</th><th>Work per pick</th></tr></thead>
        <tbody>
          <tr><td><b>Random</b></td><td>None</td><td class="t-bad">Slow servers back up</td><td class="t-good">Not affected</td><td>1 random number</td></tr>
          <tr><td><b>Round robin</b></td><td>None</td><td class="t-bad">Slow servers back up</td><td class="t-good">Not affected</td><td>1 counter</td></tr>
          <tr><td><b>Least loaded</b><br><small>check every server</small></td><td>All servers</td><td class="t-good">Adapts</td><td class="t-bad">Herds onto one server</td><td>Scan all n servers</td></tr>
          <tr><td><b>Power of two choices</b></td><td>2 servers</td><td class="t-good">Adapts</td><td class="t-meh">Mostly robust</td><td>2 lookups</td></tr>
        </tbody>
      </table></div>

      <div class="callout c-gotcha"><span class="tag">Gotchas</span>
        <ul>
          <li><b>Fast failure looks like low load.</b> A broken server that answers every request with an error in 1 ms has an empty queue. Dropbox added an error penalty because such servers could "attract and fail more requests".</li>
          <li><b>Old numbers must fade.</b> Dropbox made each reported utilization decay over time. Otherwise a server that was busy once is avoided forever.</li>
          <li><b>New servers look idle.</b> A server that just started has zero load and no warm caches. Ramp it up slowly instead of sending it a flood.</li>
          <li><b>Count your own in-flight requests.</b> Between reports from the server, each balancer still knows how many requests it has sent there and not yet seen answered.</li>
        </ul></div>
    </section>

    <section id="lab">
      <div class="intro">
        <div class="eyebrow">Interactive lab</div>
        <h2>Four balancers, one request stream</h2>
        <p><b>Try this:</b> find the setting where "pick the least loaded" falls apart, then check whether two random choices survives it.</p>
        <p class="hint">All four lanes get the exact same requests: same arrival times, same sizes. Only the choice of server differs. Each lane has 12 servers and several load-balancer copies. A request takes 100 ms on average on a normal server, and some take much longer.</p>
      </div>
      <div class="bench">
        <div class="controls">
          <div class="ctl"><label for="p2-load">Traffic <output>{{ cfg.load }}%</output></label><input id="p2-load" v-model.number="cfg.load" type="range" min="50" max="97" step="1"><small>Share of total fleet capacity in use.</small></div>
          <div class="ctl"><label for="p2-stale">Age of load data <output>{{ cfg.stale === 0 ? 'live' : cfg.stale + ' ms' }}</output></label><input id="p2-stale" v-model.number="cfg.stale" type="range" min="0" max="2000" step="100"><small>How often the balancers refresh their view of the queues. Between refreshes, each one adds the requests it sent itself. Random and round robin ignore it.</small></div>
          <div class="ctl"><label for="p2-lbs">Load balancers <output>{{ cfg.lbs }}</output></label><input id="p2-lbs" v-model.number="cfg.lbs" type="range" min="1" max="20" step="1"><small>Requests are spread over this many balancer copies. None of them sees what the others just sent.</small></div>
          <div class="ctl"><span class="lbl">Servers</span>
            <div class="seg" role="group" aria-label="Server hardware">
              <button type="button" :aria-pressed="cfg.hw === 'same'" @click="cfg.hw = 'same'">All identical</button>
              <button type="button" :aria-pressed="cfg.hw === 'mixed'" @click="cfg.hw = 'mixed'">4 at half speed</button>
            </div><small>Mixed fleets are normal: old and new machines side by side.</small></div>
          <div class="btns">
            <button type="button" class="lbtn primary" :disabled="rushLeft > 0" @click="rush">{{ rushLeft > 0 ? 'Rush: ' + rushLeft.toFixed(0) + ' s' : 'Evening rush' }}</button>
            <button type="button" class="lbtn" :aria-pressed="!running" @click="running = !running">{{ running ? 'Pause' : 'Play' }}</button>
            <button type="button" class="lbtn" @click="resetAll">Reset</button>
          </div>
          <small class="hint-s">Evening rush: traffic jumps by a quarter for 6 seconds, like the dinner peak in one time zone.</small>
        </div>
        <div class="scope">
          <div class="scope-head">
            <div class="legend">
              <span><i class="sq" style="background:var(--ok)"></i>queue 0–3</span>
              <span><i class="sq" style="background:var(--spark)"></i>4–10</span>
              <span><i class="sq" style="background:var(--bad)"></i>over 10</span>
              <span><i class="dash"></i>last load snapshot</span>
              <span>½× = half-speed server</span>
            </div>
            <span class="clock">t = {{ simSec.toFixed(0) }} s · SLO (latency target) 500 ms</span>
          </div>
          <div class="lanes">
            <div v-for="(a, i) in ALGOS" :key="a.id" class="lane">
              <div class="lane-head"><h3><i class="sq" :style="{ background: 'var(' + a.color + ')' }"></i>{{ a.name }}</h3><span :class="['pill', views[i]!.pill.cls]">{{ views[i]!.pill.text }}</span></div>
              <canvas :ref="el => setCv(el, i)" role="img" :aria-label="'Queue length per server for ' + a.name"></canvas>
              <div class="stats">
                <div :class="['stat', { alert: views[i]!.p99Bad }]"><span class="v">{{ views[i]!.p99 }}</span><span class="k">P99 latency</span></div>
                <div class="stat"><span class="v">{{ views[i]!.mean }}</span><span class="k">Average</span></div>
                <div :class="['stat', { alert: views[i]!.worstBad }]"><span class="v">{{ views[i]!.worst }}</span><span class="k">Longest queue</span></div>
                <div :class="['stat', { alert: views[i]!.sloBad }]"><span class="v">{{ views[i]!.slo }}</span><span class="k">Over 500 ms</span></div>
              </div>
            </div>
          </div>
          <div class="chart">
            <h3>P99 latency over the last 60 s</h3>
            <div class="legend"><span v-for="(a, i) in ALGOS" :key="a.id"><svg width="26" height="8" aria-hidden="true"><line x1="0" y1="4" x2="26" y2="4" :stroke="'var(' + a.color + ')'" stroke-width="3" :stroke-dasharray="DASH[i]" /></svg>{{ a.name }}</span></div>
            <canvas ref="cvChart" role="img" aria-label="Line chart of P99 latency for the four algorithms over time"></canvas>
          </div>
          <div class="try">
            <h3>Try this</h3>
            <ol>
              <li>The lab opens with <b>10 balancers</b> and load data <b>1 s old</b>. Least loaded is the worst lane: every balancer sends to the same "emptiest" servers until the next refresh. Watch tall red bars jump around. That is <b>herding</b>.</li>
              <li>Drag <b>Age of load data</b> to <b>live</b>. Now least loaded wins and two choices is close behind. Random and round robin are about <b>twice as slow at P99</b>. Then go back to 1000 ms and set <b>Load balancers</b> to <b>1</b>: herding is gone. It needs many balancers sharing old data.</li>
              <li>Set 10 balancers and switch to <b>4 at half speed</b>. Round robin and random keep giving the slow servers a full share, and their queues grow without limit. Press <b>Evening rush</b>: two choices keeps the shortest worst queue, because it reads load.</li>
            </ol>
          </div>
        </div>
      </div>
    </section>

    <section id="solve">
      <div class="eyebrow">Solve it</div>
      <h2>Dinner rush on three continents</h2>
      <div class="scenario">
        <p><b>Scenario.</b> A food-delivery app runs its order API in three regions: Asia-Pacific, Europe and South America. Each region has its dinner peak at a different UTC hour. A region has about 200 servers from two hardware generations; the older ones do roughly half the work of the new ones.</p>
        <p>Thirty load-balancer instances per region use round robin today. At peak, old servers hit high CPU while new ones sit half idle. Autoscaling adds fresh servers during the rush, and they get flooded with cold caches. Last month one bad server returned errors very fast and soaked up traffic.</p>
        <p><b>Design the server choice so that P99 latency stays under 300 ms at peak, without overloading old, new or broken servers.</b></p>
      </div>
      <details><summary>Hint 1: what does "busy" mean?</summary><div class="dbody"><p>Request counts are not enough with mixed hardware. Ask the server itself: in-flight requests divided by what it can handle.</p></div></details>
      <details><summary>Hint 2: 30 balancers, one picture</summary><div class="dbody"><p>If all 30 pick "the single best server" from the same data, they herd. Give each request its own small random sample.</p></div></details>
      <details><summary>Hint 3: the three traps</summary><div class="dbody"><p>Old data, servers that fail fast, and servers that just started all look attractive for the wrong reason. Handle each one.</p></div></details>
      <details class="answer"><summary>Reveal the model answer</summary><div class="dbody">
        <ul>
          <li><b>Choice</b>: power of two choices on every balancer. Sample two healthy servers at random and pick the lower score.</li>
          <li><b>Score</b>: a weighted sum of (a) the server's own utilization, sent back in a response header (in-flight requests ÷ its capacity), (b) this balancer's own in-flight count to that server, and (c) a penalty for recent errors.</li>
          <li><b>Freshness</b>: piggyback the utilization on normal responses, so busy servers report often. Fade old readings toward neutral over a few seconds.</li>
          <li><b>Mixed hardware</b>: utilization already reflects capacity, because old servers report a lower limit. Optionally add a static weight per hardware type, as Uber did.</li>
          <li><b>New servers</b>: slow start. Cap a fresh server at a small number of requests until it has reported load, then raise its share over about a minute.</li>
          <li><b>Fast failures</b>: a server returning 5xx errors gets a high score, and outlier detection removes it after repeated errors. Health checks alone are too slow.</li>
          <li><b>Regions</b>: balance inside each region first. Only spill to a neighbouring region when the whole local fleet is overloaded, and respect data-residency rules for orders.</li>
          <li><b>Proof</b>: watch the P99 CPU spread across servers and P99 latency per region at its own local peak, not just request counts.</li>
        </ul></div></details>
    </section>

    <section>
      <div class="eyebrow">In practice</div>
      <h2>Where this lives in real systems</h2>
      <div class="prac">
        <div class="prow"><b>Load balancers and proxies</b><p>Many software load balancers and API gateways offer a "least request" or "random with two draws" mode. Prefer it over round robin for services with uneven request times. Check the default number of choices; two is the usual sweet spot.</p></div>
        <div class="prow"><b>Client-side balancing</b><p>In a service mesh or a client library, every caller is a balancer. That is exactly where herding hurts, so sampling two servers beats a shared "best server" list.</p></div>
        <div class="prow"><b>Server feedback</b><p>Return a small utilization value in a response header. It costs a few bytes and gives balancers fresh data without extra probe traffic.</p></div>
        <div class="prow"><b>Autoscaling and deploys</b><p>Use slow start for new instances. A server with zero load and cold caches is not a good target for a flood.</p></div>
        <div class="prow"><b>Observability</b><p>Plot per-server CPU and latency spread, not only per-server request counts. Equal requests can hide very unequal work.</p></div>
      </div>
    </section>

    <section>
      <div class="eyebrow">Recap</div>
      <div class="recap">
        <h2>Remember this</h2>
        <ul>
          <li>Equal requests per server is not equal work. Hardware and requests differ.</li>
          <li>"Always pick the best server" herds when many balancers share old data.</li>
          <li><b>Pick two at random, keep the less busy one.</b> It is cheap, almost as good as perfect information, and robust to stale data.</li>
          <li>Feed it fresh load from the servers, fade old data, penalize errors and ramp up new servers slowly.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">Sources</div>
      <h2>Read the originals</h2>
      <ol class="sources">
        <li><a href="https://eng.uber.com/blog/load-balancing-handling-heterogeneous-hardware/" target="_blank" rel="noopener">Load Balancing: Handling Heterogeneous Hardware</a>: Uber Engineering, Pawel Krolikowski, Chien-Chih Liao &amp; Ying Jiang</li>
        <li><a href="https://dropbox.tech/infrastructure/enhancing-bandaid-load-balancing-at-dropbox-by-leveraging-real-time-backend-server-load-information" target="_blank" rel="noopener">Enhancing Bandaid load balancing at Dropbox by leveraging real-time backend server load information</a>: Dropbox, 2019-09-18</li>
        <li><a href="https://www.haproxy.com/blog/power-of-two-load-balancing" target="_blank" rel="noopener">Test driving "power of two random choices" load balancing</a>: HAProxy, Willy Tarreau, 2019-02-15</li>
        <li><a href="https://brooker.co.za/blog/2012/01/17/two-random/" target="_blank" rel="noopener">Two random choices and stale data</a>: Marc Brooker, 2012-01-17</li>
        <li><a href="https://www.eecs.harvard.edu/~michaelm/abstracts/tpds2001.html" target="_blank" rel="noopener">The power of two choices in randomized load balancing</a>: Michael Mitzenmacher</li>
      </ol>
    </section>
  </div>
</template>

<script setup lang="ts">
// Power of two choices lab: one shared stream of requests is routed by four algorithms at once.
// Each lane is an exact event simulation of 12 FIFO servers. Arrivals and request sizes are shared,
// so the only difference between lanes is the choice of server.
type Algo = 'random' | 'rr' | 'least' | 'p2c'
const ALGOS: { id: Algo, name: string, color: string }[] = [
  { id: 'random', name: 'Random', color: '--c-2' },
  { id: 'rr', name: 'Round robin', color: '--c-6' },
  { id: 'least', name: 'Least loaded (pick the best)', color: '--c-4' },
  { id: 'p2c', name: 'Power of two choices', color: '--c-3' },
]
const DASH = ['6 3 2 3', '2 3', '8 3', '']
const N = 12, MEAN = 100, SLO = 500, CAP = 80, WIN = 1500, SCALE = 30, HIST = 60
const cfg = reactive({ load: 80, stale: 1000, lbs: 10, hw: 'same' as 'same' | 'mixed' })
const running = ref(true)
const simSec = ref(0)
const rushLeft = ref(0)

interface View { p99: string, mean: string, worst: string, slo: string, p99Bad: boolean, worstBad: boolean, sloBad: boolean, pill: { text: string, cls: string } }
const blankView = (): View => ({ p99: '–', mean: '–', worst: '0', slo: '0%', p99Bad: false, worstBad: false, sloBad: false, pill: { text: 'warming up', cls: 'ok' } })
const views = reactive<View[]>(ALGOS.map(blankView))

function mulberry(s: number) {
  return () => { s = (s + 0x6D2B79F5) | 0; let t = Math.imul(s ^ (s >>> 15), 1 | s); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296 }
}
const speedOf = (i: number) => (cfg.hw === 'mixed' && i % 3 === 1 ? 0.5 : 1)
const fmt = (ms: number) => (!isFinite(ms) ? 'dropped' : ms < 1000 ? Math.round(ms) + ' ms' : (ms / 1000).toFixed(1) + ' s')

interface Job { at: number, size: number, lb: number }
class Lane {
  algo: Algo
  rng: () => number
  q: Job[][] = []
  fin: number[] = []
  snap: number[] = []
  sent: number[][] = []
  snapAt = -1e12
  rrIdx: number[] = []
  lat: number[] = []
  li = 0
  last = -1
  hist: number[] = []
  cv: HTMLCanvasElement | null = null
  constructor(algo: Algo, seed: number) {
    this.algo = algo; this.rng = mulberry(seed)
    this.q = Array.from({ length: N }, () => []); this.fin = Array(N).fill(Infinity); this.snap = Array(N).fill(0)
  }
  record(ms: number) { if (this.lat.length < WIN) this.lat.push(ms); else this.lat[this.li] = ms; this.li = (this.li + 1) % WIN }
  advance(t: number) {
    for (;;) {
      let i = -1, m = Infinity
      for (let k = 0; k < N; k++) if (this.fin[k]! < m) { m = this.fin[k]!; i = k }
      if (i < 0 || m > t) return
      const job = this.q[i]!.shift()!
      this.record(m - job.at)
      const nx = this.q[i]![0]
      this.fin[i] = nx ? m + nx.size / speedOf(i) : Infinity
    }
  }
  pick(view: number[], lb: number): number {
    const r = this.rng
    switch (this.algo) {
      case 'random': return Math.floor(r() * N)
      case 'rr': return (this.rrIdx[lb] = ((this.rrIdx[lb] ?? Math.floor(r() * N)) + 1) % N) // each balancer keeps its own counter
      case 'least': {
        let best = Infinity, picks: number[] = []
        for (let k = 0; k < N; k++) { if (view[k]! < best) { best = view[k]!; picks = [k] } else if (view[k] === best) picks.push(k) }
        // ties go to the lowest index: every balancer that reads the same data agrees, which is the herd
        return picks[0]!
      }
      case 'p2c': {
        const a = Math.floor(r() * N); let b = Math.floor(r() * (N - 1)); if (b >= a) b++
        return view[a]! < view[b]! ? a : view[b]! < view[a]! ? b : (r() < 0.5 ? a : b)
      }
    }
  }
  route(job: Job, t: number) {
    this.advance(t)
    const live = this.q.map(x => x.length)
    let view = live
    if (cfg.stale > 0) {
      // every balancer sees the same periodic snapshot, plus the requests it sent itself since then
      if (t - this.snapAt >= cfg.stale) { this.snap = live; this.snapAt = t; this.sent = [] }
      const mine = (this.sent[job.lb] ??= Array(N).fill(0))
      view = this.snap.map((v, k) => v + mine[k]!)
    } else { this.snap = live; this.snapAt = t }
    const i = this.pick(view, job.lb)
    this.last = i
    if (cfg.stale > 0) this.sent[job.lb]![i]!++
    if (this.q[i]!.length >= CAP) { this.record(Infinity); return }
    this.q[i]!.push(job)
    if (this.q[i]!.length === 1) this.fin[i] = t + job.size / speedOf(i)
  }
  view(): View {
    const s = this.lat.slice().sort((a, b) => a - b)
    const worstN = Math.max(...this.q.map(x => x.length))
    if (s.length < 50) return { ...blankView(), worst: String(worstN) }
    const p99 = s[Math.min(s.length - 1, Math.floor(s.length * 0.99))]!
    let sum = 0, n = 0, over = 0
    for (const v of s) { if (isFinite(v)) { sum += v; n++ } if (v > SLO) over++ }
    const sloPct = (over / s.length) * 100
    const pill = p99 <= SLO ? { text: 'healthy', cls: 'ok' } : p99 <= SLO * 4 ? { text: 'slow tail', cls: 'warn' } : { text: 'overloaded', cls: 'bad' }
    return { p99: fmt(p99), mean: n ? fmt(sum / n) : '–', worst: String(worstN), slo: (sloPct < 10 ? sloPct.toFixed(1) : sloPct.toFixed(0)) + '%', p99Bad: p99 > SLO, worstBad: worstN > 10, sloBad: sloPct > 1, pill }
  }
  p99Raw(): number {
    if (this.lat.length < 50) return NaN
    const s = this.lat.slice().sort((a, b) => a - b)
    return s[Math.min(s.length - 1, Math.floor(s.length * 0.99))]!
  }
}

let lanes: Lane[] = []
let arr = mulberry(42)
let t = 0, nextArr = 0, rushUntil = -1, nextHist = 1000, epoch = 1
function newLanes() {
  const old = lanes
  lanes = ALGOS.map((a, i) => new Lane(a.id, 1000 + i * 17 + epoch))
  lanes.forEach((l, i) => { l.cv = old[i]?.cv ?? null })
}
function rate() {
  let cap = 0
  for (let i = 0; i < N; i++) cap += speedOf(i)
  const boost = t < rushUntil ? 1.25 : 1
  return (cfg.load / 100) * boost * cap / MEAN // requests per ms
}
function step(dt: number) {
  const end = t + dt
  while (nextArr <= end) {
    const job = { at: nextArr, size: -Math.log(1 - arr()) * MEAN, lb: Math.floor(arr() * cfg.lbs) }
    for (const l of lanes) l.route(job, nextArr)
    nextArr += -Math.log(1 - arr()) / rate()
  }
  t = end
  for (const l of lanes) l.advance(t)
  while (t >= nextHist) { for (const l of lanes) { l.hist.push(l.p99Raw()); if (l.hist.length > HIST) l.hist.shift() } nextHist += 1000 }
}
function rush() { rushUntil = t + 6000 }
function resetAll() { epoch++; arr = mulberry(42 + epoch); t = 0; nextArr = 0; rushUntil = -1; nextHist = 1000; newLanes(); ALGOS.forEach((_, i) => { views[i] = blankView() }) }
newLanes()

const cvs: (HTMLCanvasElement | null)[] = []
function setCv(el: unknown, i: number) { cvs[i] = (el as HTMLCanvasElement) || null; if (lanes[i]) lanes[i]!.cv = cvs[i]! }
const cvChart = ref<HTMLCanvasElement>()

interface Cols { ink: string, muted: string, line: string, sunk: string, surface: string, signal: string, ok: string, bad: string, spark: string, lane: string[], fb: string, fm: string }
const fallback: Cols = { ink: '#111', muted: '#666', line: '#ccc', sunk: '#eee', surface: '#fff', signal: '#44f', ok: '#2a7', bad: '#c33', spark: '#c80', lane: ['#d97706', '#be3a8f', '#9333ea', '#15803d'], fb: 'system-ui, sans-serif', fm: 'monospace' }
let cols: Cols = fallback
function readColors() {
  const cs = getComputedStyle(document.documentElement), g = (n: string) => cs.getPropertyValue(n).trim()
  cols = { ink: g('--ink'), muted: g('--muted'), line: g('--line'), sunk: g('--sunk'), surface: g('--surface'), signal: g('--signal'), ok: g('--ok'), bad: g('--bad'), spark: g('--spark'), lane: ALGOS.map(a => g(a.color)), fb: g('--f-body') || fallback.fb, fm: g('--f-mono') || fallback.fm }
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
  const top = 24, bottom = 22, ph = h - top - bottom, slot = (w - 8) / N, bw = Math.max(8, slot * 0.62)
  ctx.strokeStyle = c.line; ctx.lineWidth = 1
  ctx.beginPath(); ctx.moveTo(4, top + ph + 0.5); ctx.lineTo(w - 4, top + ph + 0.5); ctx.stroke()
  ctx.textAlign = 'center'
  for (let i = 0; i < N; i++) {
    const n = l.q[i]!.length, x = 4 + slot * i + (slot - bw) / 2
    const bh = Math.min(1, n / SCALE) * ph
    ctx.fillStyle = n <= 3 ? c.ok : n <= 10 ? c.spark : c.bad
    ctx.fillRect(x, top + ph - bh, bw, bh)
    if (i === l.last) { ctx.strokeStyle = c.signal; ctx.lineWidth = 2; ctx.strokeRect(x - 1.5, top + ph - bh - 1.5, bw + 3, bh + 3) }
    let labelY = top + ph - bh
    if (cfg.stale > 0) {
      const sy = top + ph - Math.min(1, l.snap[i]! / SCALE) * ph
      labelY = Math.min(labelY, sy)
      ctx.strokeStyle = c.ink; ctx.lineWidth = 2; ctx.setLineDash([3, 2])
      ctx.beginPath(); ctx.moveTo(x - 3, sy); ctx.lineTo(x + bw + 3, sy); ctx.stroke(); ctx.setLineDash([])
    }
    ctx.fillStyle = n > 10 ? c.bad : c.ink; ctx.font = `600 14px ${c.fm}`
    ctx.fillText(n > SCALE ? n + '↑' : String(n), x + bw / 2, Math.max(15, labelY - 6))
    ctx.fillStyle = c.muted; ctx.font = `14px ${c.fm}`
    ctx.fillText(speedOf(i) < 1 ? '½×' : String(i + 1), x + bw / 2, h - 5)
  }
}
function drawChart() {
  const cv = cvChart.value; if (!cv) return
  const f = fit(cv); if (!f) return
  const { ctx, w, h } = f, c = cols
  const left = 58, right = 12, top = 10, bottom = 10, pw = w - left - right, ph = h - top - bottom
  const lo = Math.log(50), hi = Math.log(10000)
  const y = (ms: number) => top + ph - ((Math.log(Math.min(10000, Math.max(50, ms))) - lo) / (hi - lo)) * ph
  ctx.font = `14px ${c.fm}`; ctx.textAlign = 'right'; ctx.lineWidth = 1
  for (const g of [100, 500, 1000, 5000]) {
    const gy = y(g)
    ctx.strokeStyle = g === SLO ? c.bad : c.line; ctx.setLineDash(g === SLO ? [5, 4] : [])
    ctx.beginPath(); ctx.moveTo(left, gy); ctx.lineTo(w - right, gy); ctx.stroke(); ctx.setLineDash([])
    ctx.fillStyle = g === SLO ? c.bad : c.muted; ctx.fillText(g >= 1000 ? g / 1000 + ' s' : g + ' ms', left - 6, gy + 5)
  }
  lanes.forEach((l, k) => {
    ctx.strokeStyle = c.lane[k]!; ctx.lineWidth = 2.5; ctx.setLineDash(DASH[k]!.split(' ').filter(Boolean).map(Number))
    ctx.beginPath(); let on = false
    l.hist.forEach((v, j) => {
      if (isNaN(v)) { on = false; return }
      const x = left + pw * ((j + HIST - l.hist.length) / (HIST - 1))
      if (on) ctx.lineTo(x, y(v)); else { ctx.moveTo(x, y(v)); on = true }
    })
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
        if (uiAcc >= 300) {
          uiAcc = 0
          lanes.forEach((l, i) => { views[i] = l.view() })
          simSec.value = t / 1000
          rushLeft.value = Math.max(0, (rushUntil - t) / 1000)
        }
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
.ctl small, .hint-s { color: var(--muted); font-size: .875rem; line-height: 1.35; }
.btns { flex-wrap: wrap; }
.lbtn[aria-pressed="true"] { background: var(--signal-soft); border-color: var(--signal); color: var(--signal); }
.lbtn:disabled { opacity: .7; cursor: default; }
.legend i.sq, .lane-head i.sq { width: 12px; height: 12px; border-radius: 3px; display: inline-block; margin-right: 6px; }
.legend svg { margin-right: 6px; }
.legend i.dash { width: 18px; height: 0; border-top: 2px dashed var(--ink); display: inline-block; margin-right: 6px; }
.lanes { display: grid; grid-template-columns: 1fr; gap: 14px; }
@container (min-width: 1000px) { .lanes { grid-template-columns: 1fr 1fr; } }
.lane { border: 1px solid var(--line); border-radius: var(--r-md); padding: 14px; display: flex; flex-direction: column; gap: 10px; min-width: 0; background: var(--bg); }
.lane-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
.lane-head h3 { font-size: 1.05rem; display: inline-flex; align-items: center; }
.lane canvas { height: 170px; border-radius: 6px; background: var(--surface); }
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
.dbody ol, .dbody ul { margin: 0; }
details.answer { border-color: var(--signal); }
.prac { display: grid; }
.prow { display: grid; grid-template-columns: 170px 1fr; gap: 12px; padding: 12px 0; border-bottom: 1px solid var(--line); }
.prow:last-child { border-bottom: 0; }
.prow b { font-family: var(--f-mono); font-size: .875rem; color: var(--signal); font-weight: 500; }
@media (max-width: 520px) { .prow { grid-template-columns: 1fr; gap: 2px; } }
.recap { background: var(--ink); color: var(--bg); border-radius: var(--r-md); padding: 22px; display: flex; flex-direction: column; gap: 12px; }
.recap h2 { color: var(--bg); }
</style>
