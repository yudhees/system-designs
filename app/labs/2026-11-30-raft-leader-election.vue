<!-- sdl:title: Raft Leader Election -->
<!-- sdl:topic: Consensus -->
<template>
  <div class="labdoc">
    <header class="hero">
      <div class="eyebrow">System Design Lab · 2026-11-30 · Consensus</div>
      <h1>Who's in charge? Raft leader election</h1>
      <p class="hook">In the Raft authors' tests, servers with identical election timers took longer than 10 seconds to pick a leader. Adding just 5 ms of randomness cut the median to 287 ms.</p>
      <div class="tldr">
        <b class="tag">TL;DR</b>
        <p>A consensus cluster (a small group of servers, usually 3 or 5, that agree on every write) needs <b>exactly one leader</b> to accept writes. When the leader goes quiet, the others hold an election. A server needs votes from a majority to win.</p>
        <p>If two servers start an election at the same moment, the votes split and nobody wins. Raft avoids this with <b>random election timeouts</b>. A second guard, <b>Pre-Vote</b>, stops a server with a bad network link from forcing elections again and again.</p>
      </div>
    </header>

    <section>
      <div class="eyebrow">The real-world problem</div>
      <h2>Cloudflare: one half-broken switch, 6 hours 33 minutes</h2>
      <p>Cloudflare's control plane (the API and dashboard that customers use to change settings) runs in two regions. Its services rely on <b>etcd</b>, an open-source key-value store that uses Raft, to know which database is the primary.</p>
      <div class="story">
        <div class="beat"><span class="lbl">What happened · 2020-11-02, 14:43 UTC</span><p>A network switch went into a <b>partly working state</b>. Some of its protocols still reported healthy, but it did not forward all packets. One etcd server (node 1) could reach node 2 but not the leader, node 3. Node 2 could still reach node 3.</p></div>
        <div class="beat"><span class="lbl">What broke</span><p>Node 1 stopped hearing the leader, so it started elections again and again, voting for itself. Node 2 kept voting for node 3. The votes tied, and while elections run, etcd accepts no writes. The cluster became <b>read-only</b>. The switch recovered by itself <b>six minutes later</b>.</p></div>
        <div class="beat"><span class="lbl">The knock-on effect</span><p>With etcd read-only, two database clusters could not confirm a healthy primary, so they automatically promoted a replica. That worked without data loss, but a bug forced a rebuild of every replica. The authentication database lost its read replica and was overloaded.</p></div>
        <div class="beat"><span class="lbl">Impact and fix</span><p>The API and dashboard were degraded for <b>6 hours 33 minutes</b>. API success rate dipped to <b>75%</b> at times, and the dashboard was up to <b>80 times slower</b>. The edge network kept working. Cloudflare fixed the replica-rebuild bug and made automatic database promotion less eager.</p></div>
      </div>
      <div class="callout c-num"><span class="tag">Real numbers</span>
        <ul>
          <li><b>Raft paper</b>: no randomness → elections "consistently took longer than 10 seconds" because of split votes. With <b>5 ms</b> of randomness the median outage was <b>287 ms</b>. A 12–24 ms timeout elected a leader in <b>35 ms</b> on average. The authors recommend a conservative <b>150–300 ms</b>.</li>
          <li><b>etcd defaults</b>: heartbeat every <b>100 ms</b>, election timeout <b>1000 ms</b>. The timeout should be <b>at least 10 times the round-trip time</b> between members.</li>
          <li><b>etcd 3.4 (2019-08-30)</b> added <b>pre-vote</b>, because a server that rejoins after a network partition "can possibly trigger the leader re-election".</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">The concept</div>
      <h2>A meeting with no chair</h2>
      <div class="analogy">
        <div class="tile"><span class="t">The rule</span><p>Five people in a meeting. If the chair goes silent for a while, anyone may say "I'll chair, vote for me". You get one vote per round. A majority (3 of 5) wins.</p></div>
        <div class="tile"><span class="t">Same patience</span><p>Everyone waits exactly 10 seconds of silence. Four people say "vote for me" at the same instant. Each votes for themselves. Nobody gets 3 votes. Wait 10 seconds, repeat.</p></div>
        <div class="tile"><span class="t">Random patience</span><p>Each person waits 10 to 20 seconds, picked at random each time. One person almost always speaks first and collects the votes before the others even start.</p></div>
        <div class="tile"><span class="t">Pre-Vote</span><p>Someone who cannot hear the chair asks first: "Would you vote for me?" The others say "No, the chair is talking fine." No meeting is interrupted.</p></div>
      </div>
      <ul>
        <li><b>Term</b>: a numbered round of leadership. Every election starts a new term. A server that sees a higher term steps down to follower.</li>
        <li><b>Heartbeat</b>: a small "I'm still the leader" message the leader sends to everyone, often every 50–100 ms.</li>
        <li><b>Election timeout</b>: how long a follower waits without a heartbeat before it starts an election.</li>
        <li><b>Split vote</b>: two or more candidates share the votes, nobody gets a majority, and the term ends with no leader.</li>
        <li><b>Pre-Vote</b>: a trial round. A server asks "would you vote for me?" without raising the term. Others say no if they heard from a leader recently.</li>
      </ul>

      <div class="callout c-key"><span class="tag">Key idea</span>
        <p>Raft's safety (never two leaders in one term) comes from <b>majority votes, one per term</b>. Its speed comes from <b>timing</b>: the rule is broadcast time ≪ election timeout ≪ time between failures. Randomness keeps candidates from colliding, as long as the random range is <b>wider than the time a vote request takes to arrive</b>.</p></div>

      <div class="tbl"><table>
        <thead><tr><th>Design</th><th>Leader crash</th><th>Half-broken link</th><th>Cost</th></tr></thead>
        <tbody>
          <tr><td><b>Fixed timeout</b><br><small>everyone waits the same</small></td><td class="t-bad">Repeated split votes</td><td class="t-bad">Lonely node forces elections</td><td>Nothing</td></tr>
          <tr><td><b>Random timeout</b><br><small>e.g. 150–300 ms</small></td><td class="t-good">Usually one round</td><td class="t-bad">Still forces elections</td><td>Slightly slower worst case</td></tr>
          <tr><td><b>Random + Pre-Vote</b></td><td class="t-good">Usually one round</td><td class="t-good">Lonely node is ignored</td><td>One extra round trip per election</td></tr>
          <tr><td><b>Timeout too short</b><br><small>near the round-trip time</small></td><td class="t-meh">Fast, when it works</td><td class="t-bad">Leader changes on any delay</td><td>Constant churn on slow links</td></tr>
        </tbody>
      </table></div>

      <div class="callout c-gotcha"><span class="tag">Gotchas</span>
        <ul>
          <li><b>Partial failures are worse than full ones.</b> Cloudflare noted that if the switch had failed fully, traffic would have moved to its peer switch. A link that is "up" but drops packets confuses everyone.</li>
          <li><b>Cross-region clusters need longer timeouts.</b> Use the round-trip time between the farthest members, not the local one. etcd allows up to 50 s for globally spread clusters.</li>
          <li><b>Even numbers do not help.</b> 4 servers need 3 votes, the same as 5, but tolerate only 1 failure instead of 2.</li>
          <li><b>Real Raft also checks logs.</b> A server only votes for a candidate whose log is at least as up to date as its own. This lab leaves logs out to focus on timing.</li>
        </ul></div>
    </section>

    <section id="lab">
      <div class="intro">
        <div class="eyebrow">Interactive lab</div>
        <h2>Two five-server clusters, same failures</h2>
        <p><b>Try this:</b> crash the leader in both clusters and see which one gets a new leader first. Then break one network link and see which one keeps working.</p>
        <p class="hint">Both clusters run a small Raft-style election model: real terms, votes, heartbeats and message delays. The left cluster always uses a fixed timeout and no Pre-Vote. You tune the right one. Real timers are never exact, so every timer here also drifts by up to 4 ms. Time runs in slow motion. Pick 0.1× to follow single messages: grey dots are heartbeats, orange are vote requests, purple are pre-votes, green and red are yes and no answers.</p>
      </div>
      <div class="bench">
        <div class="controls">
          <div class="ctl"><label for="re-jit">Timeout randomness (right) <output>{{ cfg.jitter === 0 ? 'none' : '+0–' + cfg.jitter + ' ms' }}</output></label><input id="re-jit" v-model.number="cfg.jitter" type="range" min="0" max="150" step="5"><small>Each wait is the base timeout plus a random extra in this range. The left cluster always uses none.</small></div>
          <div class="ctl"><span class="lbl">Pre-Vote (right)</span>
            <div class="seg" role="group" aria-label="Pre-Vote on the right cluster">
              <button type="button" :aria-pressed="!cfg.preVote" @click="cfg.preVote = false">Off</button>
              <button type="button" :aria-pressed="cfg.preVote" @click="cfg.preVote = true">On</button>
            </div></div>
          <div class="ctl"><label for="re-base">Base election timeout <output>{{ cfg.base }} ms</output></label><input id="re-base" v-model.number="cfg.base" type="range" min="50" max="300" step="10"><small>Both clusters. Heartbeats go out every third of this.</small></div>
          <div class="ctl"><label for="re-net">Network delay, one way <output>{{ cfg.delay }} ms</output></label><input id="re-net" v-model.number="cfg.delay" type="range" min="1" max="60" step="1"><small>About 1 ms inside a data center, tens of ms between regions, more on slow links.</small></div>
          <div class="ctl"><span class="lbl">Speed</span>
            <div class="seg" role="group" aria-label="Simulation speed">
              <button v-for="s in SPEEDS" :key="s" type="button" :aria-pressed="cfg.speed === s" @click="cfg.speed = s">{{ s }}×</button>
            </div></div>
          <div class="btns">
            <button type="button" class="lbtn primary" @click="crashLeader">Crash the leader</button>
            <button type="button" class="lbtn" :aria-pressed="cut" @click="toggleCut">{{ cut ? 'Heal the link' : 'Break one link' }}</button>
          </div>
          <div class="btns">
            <button type="button" class="lbtn" :aria-pressed="!running" @click="running = !running">{{ running ? 'Pause' : 'Play' }}</button>
            <button type="button" class="lbtn" @click="resetAll">Reset</button>
          </div>
          <small class="hint-s">Break one link: cuts the connection between each cluster's leader and one follower, like Cloudflare's half-broken switch. Everything else still works.</small>
        </div>
        <div class="scope">
          <div class="scope-head">
            <div class="legend">
              <span><i class="dot" style="background:var(--ok)"></i>L = leader</span>
              <span><i class="dot" style="background:var(--spark)"></i>C = candidate</span>
              <span><i class="dot ring"></i>F = follower</span>
              <span><i class="dot" style="background:var(--c-4)"></i>P = pre-candidate</span>
              <span><i class="dot" style="background:var(--muted)"></i>✕ = down</span>
              <span><i class="cut"></i>broken link</span>
            </div>
            <span class="clock">sim time {{ simSec.toFixed(1) }} s</span>
          </div>
          <div class="lanes">
            <div v-for="(ln, i) in LANES" :key="ln.id" class="lane">
              <div class="lane-head"><h3>{{ ln.name }}</h3><span :class="['pill', views[i]!.pill.cls]">{{ views[i]!.pill.text }}</span></div>
              <p class="lane-cfg">{{ i === 0 ? 'Timeout ' + cfg.base + ' ms · Pre-Vote off' : 'Timeout ' + cfg.base + (cfg.jitter ? '–' + (cfg.base + cfg.jitter) : '') + ' ms · Pre-Vote ' + (cfg.preVote ? 'on' : 'off') }}</p>
              <canvas :ref="el => setCv(el, i)" class="net" role="img" :aria-label="'Five servers of the ' + ln.name + ' cluster with their roles and messages'"></canvas>
              <canvas :ref="el => setStrip(el, i)" class="strip" role="img" :aria-label="'Timeline of the last 10 seconds: when the ' + ln.name + ' cluster had a leader'"></canvas>
              <div class="stats">
                <div class="stat"><span class="v">{{ views[i]!.leader }}</span><span class="k">Leader · term</span></div>
                <div :class="['stat', { alert: views[i]!.availBad }]"><span class="v">{{ views[i]!.avail }}</span><span class="k">Writable, last 10 s</span></div>
                <div :class="['stat', { alert: views[i]!.outBad }]"><span class="v">{{ views[i]!.outage }}</span><span class="k">{{ views[i]!.outLabel }}</span></div>
                <div class="stat"><span class="v">{{ views[i]!.elections }}</span><span class="k">Elections · split votes</span></div>
              </div>
            </div>
          </div>
          <p class="hint">Timeline: a tall bar means the cluster had a leader that could reach a majority (writes work). A short red bar means no leader (read-only). Ticks on top mark election starts.</p>
          <div class="try">
            <h3>Try this</h3>
            <ol>
              <li>Press <b>Crash the leader</b>. The right cluster usually has a new leader in a few hundred milliseconds. The left one splits its votes round after round, because every follower times out at the same moment.</li>
              <li>Drag <b>Timeout randomness</b> to <b>none</b> and crash again: the right cluster is now just as stuck. Set it to <b>+0–5 ms</b>: only a little better, because a vote request takes about 5 ms to arrive. Set <b>+0–30 ms</b>: one round is usually enough. Now set <b>Network delay</b> to <b>1 ms</b>: even 5 ms of randomness works, as in the paper.</li>
              <li>Press <b>Break one link</b> with Pre-Vote <b>off</b>. The cut-off follower keeps starting elections, raising the term and knocking the leader out. Writes stall again and again. Turn <b>Pre-Vote on</b>: the others answer "the leader is fine", and the right cluster stays writable.</li>
              <li>Heal the link. Set <b>Network delay</b> to <b>40 ms</b>, <b>Base election timeout</b> to <b>50 ms</b> and randomness to <b>none</b>, then crash the leader. A vote now takes about 80 ms to come back, longer than the timeout, so candidates give up before they can win. Adding randomness helps a little, but the real fix is a longer timeout. This is why etcd wants the timeout to be at least 10 times the round-trip time.</li>
            </ol>
          </div>
        </div>
      </div>
    </section>

    <section id="solve">
      <div class="eyebrow">Solve it</div>
      <h2>The dispatch lock that kept flapping</h2>
      <div class="scenario">
        <p><b>Scenario.</b> A ride-hailing company assigns each city to one dispatch worker. A five-node consensus cluster stores "which worker owns which city". Nodes sit in three availability zones (separate data centers) in one region: 2 + 2 + 1. Round-trip time inside a zone is about 1 ms, and between zones about 2 ms.</p>
        <p>The cluster uses a fixed 100 ms election timeout and no Pre-Vote. During the evening peak in that region, a flaky network card on one node drops about half its packets to the leader. Writes stall for seconds at a time. Workers cannot renew their city leases, and drivers get no trips.</p>
        <p>The team also wants to add two nodes in a second region 80 ms away, for disaster recovery.</p>
        <p><b>Make leader elections fast and rare, keep the cluster writable through a half-broken link, and decide how to handle the far region.</b></p>
      </div>
      <details><summary>Hint 1: two problems, not one</summary><div class="dbody"><p>One problem is how long an election takes. The other is why elections happen when the leader is healthy. They need different fixes.</p></div></details>
      <details><summary>Hint 2: who should be allowed to start an election?</summary><div class="dbody"><p>If most nodes still hear the leader, should one node that cannot hear it be able to raise the term for everyone?</p></div></details>
      <details><summary>Hint 3: count the votes across regions</summary><div class="dbody"><p>With 7 voting nodes, a majority is 4. Where will those 4 votes come from, and how far apart are they?</p></div></details>
      <details class="answer"><summary>Reveal the model answer</summary><div class="dbody">
        <ul>
          <li><b>Randomize timeouts</b>: pick each wait at random from a range such as 150–300 ms, and draw a fresh value at every election. One node almost always times out first and wins in a single round.</li>
          <li><b>Respect the timing rule</b>: heartbeat about every 50 ms, timeout at least 10 times the worst round trip between voters. The 100 ms fixed timeout works on a 2 ms network, but leaves little room for pauses such as slow disks.</li>
          <li><b>Turn on Pre-Vote</b> (and leader quorum checks, where the store has them). The node with the flaky card asks first and is refused, because the other nodes heard the leader recently. It cannot raise the term, so the healthy leader stays.</li>
          <li><b>Find and remove the flaky node</b>: alert on a node that starts many pre-votes or elections. Repeated attempts from one node usually mean a network problem near that node.</li>
          <li><b>Far region</b>: do not make the 80 ms nodes voters. A 7-node cluster split 5 + 2 would mostly still elect locally, but every timeout must then cover the 160 ms round trip. Add them as non-voting members (learners) or as a separate cluster with asynchronous copies, and promote them only during a disaster.</li>
          <li><b>Make the leases safe</b>: workers should stop dispatching when their lease expires, and each lease should carry a fencing token (a number that only goes up) so a worker from an old term cannot overwrite a newer one.</li>
          <li><b>Proof</b>: in a test environment, drop 50% of packets on one link and kill the leader. Measure time without a leader and the number of terms per hour.</li>
        </ul></div></details>
    </section>

    <section>
      <div class="eyebrow">In practice</div>
      <h2>Where this lives in real systems</h2>
      <div class="prac">
        <div class="prow"><b>Coordination stores</b><p>Key-value stores used for configuration, service discovery and locks often run Raft. Check the heartbeat and election timeout settings against the real round-trip time between members, and check whether pre-vote is enabled.</p></div>
        <div class="prow"><b>Databases and queues</b><p>Many distributed databases and message queues run one Raft group per shard or partition. Thousands of small groups make election storms costly, so random timeouts and pre-vote matter even more.</p></div>
        <div class="prow"><b>Cluster managers</b><p>Systems that promote a database replica on failure depend on the consensus store. If that store goes read-only, automatic promotion can do more harm than good. Cloudflare made theirs less eager after the incident.</p></div>
        <div class="prow"><b>Network design</b><p>Put voters in separate failure domains (racks, zones) but within a low, steady round-trip time. Partial failures, such as a switch that drops some packets, are the hard case. Test them.</p></div>
        <div class="prow"><b>Observability</b><p>Alert on leader changes per hour, the current term rising fast, and pre-vote attempts per node. A healthy cluster changes leader rarely.</p></div>
      </div>
    </section>

    <section>
      <div class="eyebrow">Recap</div>
      <div class="recap">
        <h2>Remember this</h2>
        <ul>
          <li>One leader per term, chosen by a <b>majority vote</b>. One vote per server per term.</li>
          <li>Same timeouts cause split votes. <b>Randomize every timeout</b>, even a few milliseconds help.</li>
          <li>Keep broadcast time ≪ election timeout ≪ time between failures. Size the timeout from the real round trip.</li>
          <li>A node with a bad link should not unseat a healthy leader. <b>Use Pre-Vote</b>, and test partial network failures.</li>
        </ul>
      </div>
    </section>

    <section>
      <div class="eyebrow">Sources</div>
      <h2>Read the originals</h2>
      <ol class="sources">
        <li><a href="https://blog.cloudflare.com/a-byzantine-failure-in-the-real-world" target="_blank" rel="noopener">A Byzantine failure in the real world</a>: Cloudflare, Tom Lianza &amp; Chris Snook, 2020-11-27</li>
        <li><a href="https://raft.github.io/raft.pdf" target="_blank" rel="noopener">In Search of an Understandable Consensus Algorithm (Extended Version)</a>: Diego Ongaro &amp; John Ousterhout</li>
        <li><a href="https://etcd.io/docs/v3.5/tuning/" target="_blank" rel="noopener">etcd tuning: heartbeat interval and election timeout</a>: etcd documentation</li>
        <li><a href="https://kubernetes.io/blog/2019/08/30/announcing-etcd-3-4/" target="_blank" rel="noopener">Announcing etcd 3.4</a>: Gyuho Lee &amp; Jingyi Hu, 2019-08-30</li>
        <li><a href="https://raft.github.io/" target="_blank" rel="noopener">The Raft Consensus Algorithm</a>: project site with an interactive visualization</li>
      </ol>
    </section>
  </div>
</template>

<script setup lang="ts">
// Raft leader election lab. Two independent five-node clusters run the same discrete-time model:
// terms, RequestVote, heartbeats, optional Pre-Vote, per-message delay with ±20% jitter.
// Logs are left out (every node is equally up to date), so only timing decides elections.
// Every timer also drifts by 0-4 ms (scheduling, clock ticks), so even "fixed" timers are not perfectly equal.
const LANES = [
  { id: 'fixed', name: 'Fixed timeout' },
  { id: 'tuned', name: 'Your Raft settings' },
] as const
const SPEEDS = [0.1, 0.25, 1] as const
const N = 5, MAJ = 3, DT = 0.25, WIN = 10000, BUCKET = 50, NOISE = 4
const cfg = reactive({ jitter: 150, preVote: false, base: 150, delay: 5, speed: 0.25 as number })
const running = ref(true)
const cut = ref(false)
const simSec = ref(0)

interface View { leader: string, avail: string, availBad: boolean, outage: string, outLabel: string, outBad: boolean, elections: string, pill: { text: string, cls: string } }
const blankView = (): View => ({ leader: '–', avail: '–', availBad: false, outage: '–', outLabel: 'Last time without leader', outBad: false, elections: '0 · 0', pill: { text: 'starting', cls: 'warn' } })
const views = reactive<View[]>(LANES.map(blankView))

function mulberry(s: number) {
  return () => { s = (s + 0x6D2B79F5) | 0; let t = Math.imul(s ^ (s >>> 15), 1 | s); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296 }
}
const fmtMs = (ms: number) => (ms < 1000 ? Math.round(ms) + ' ms' : (ms / 1000).toFixed(1) + ' s')

type Role = 'F' | 'P' | 'C' | 'L'
type Kind = 'hb' | 'hbr' | 'pv' | 'pvr' | 'rv' | 'rvr'
interface Msg { from: number, to: number, kind: Kind, term: number, ok: boolean, sent: number, at: number }
interface Node { role: Role, term: number, voted: number, deadline: number, votes: Set<number>, heard: number, nextHb: number, downUntil: number }

class Cluster {
  idx: number
  rng: () => number
  nodes: Node[] = []
  msgs: Msg[] = []
  t = 0
  cutPair: [number, number] | null = null
  elections = 0
  splits = 0
  noLeaderSince = 0
  lastOutage = -1
  hist: { ok: boolean, el: boolean }[] = []
  bucketOk = true
  bucketEl = false
  bucketEnd = BUCKET
  cv: HTMLCanvasElement | null = null
  strip: HTMLCanvasElement | null = null
  constructor(idx: number, seed: number) {
    this.idx = idx; this.rng = mulberry(seed)
    // servers boot at slightly different times, so the very first election works in both clusters
    for (let i = 0; i < N; i++) this.nodes.push({ role: 'F', term: 0, voted: -1, deadline: cfg.base + this.rng() * 300, votes: new Set(), heard: -1e9, nextHb: 0, downUntil: 0 })
  }
  get tuned() { return this.idx === 1 }
  get preVote() { return this.tuned && cfg.preVote }
  timeout() { return cfg.base + (this.tuned && cfg.jitter > 0 ? this.rng() * cfg.jitter : 0) + this.rng() * NOISE }
  alive(i: number) { return this.nodes[i]!.downUntil <= this.t }
  linked(a: number, b: number) { const c = this.cutPair; return !(c && ((c[0] === a && c[1] === b) || (c[0] === b && c[1] === a))) }
  send(from: number, to: number, kind: Kind, term: number, ok = false) {
    if (!this.linked(from, to)) return
    this.msgs.push({ from, to, kind, term, ok, sent: this.t, at: this.t + cfg.delay * (0.8 + 0.4 * this.rng()) })
  }
  bcast(from: number, kind: Kind, term: number) { for (let j = 0; j < N; j++) if (j !== from) this.send(from, j, kind, term) }
  stepDown(n: Node, term: number) { if (term > n.term) { n.term = term; n.voted = -1 } n.role = 'F'; n.votes.clear() }
  startElection(i: number) {
    const n = this.nodes[i]!
    n.term++; n.role = 'C'; n.voted = i; n.votes = new Set([i]); n.deadline = this.t + this.timeout()
    this.elections++; this.bucketEl = true
    this.bcast(i, 'rv', n.term)
  }
  becomeLeader(i: number) {
    const n = this.nodes[i]!
    n.role = 'L'; n.votes.clear(); n.nextHb = this.t; n.heard = this.t
  }
  deliver(m: Msg) {
    const n = this.nodes[m.to]!, me = m.to
    if (m.kind === 'pv') { // a trial vote: never changes the receiver's state
      const leaderRecent = n.role === 'L' || this.t - n.heard < cfg.base
      this.send(me, m.from, 'pvr', n.term, m.term > n.term && !leaderRecent)
      return
    }
    if (m.kind === 'pvr') {
      if (n.role === 'P' && m.ok) { n.votes.add(m.from); if (n.votes.size >= MAJ) this.startElection(me) }
      else if (m.term > n.term) this.stepDown(n, m.term)
      return
    }
    if (m.term > n.term) this.stepDown(n, m.term)
    switch (m.kind) {
      case 'rv': {
        const grant = m.term === n.term && (n.voted === -1 || n.voted === m.from) && n.role !== 'L'
        if (grant) { n.voted = m.from; n.deadline = this.t + this.timeout() }
        this.send(me, m.from, 'rvr', n.term, grant)
        break
      }
      case 'rvr':
        if (n.role === 'C' && m.term === n.term && m.ok) { n.votes.add(m.from); if (n.votes.size >= MAJ) this.becomeLeader(me) }
        break
      case 'hb':
        if (m.term === n.term) {
          if (n.role !== 'F') { n.role = 'F'; n.votes.clear() }
          n.heard = this.t; n.deadline = this.t + this.timeout()
        }
        this.send(me, m.from, 'hbr', n.term, true)
        break
      case 'hbr': break // higher terms were handled above
    }
  }
  leader(): number {
    // a leader counts only if it holds the highest term among live nodes and can reach a majority
    let maxT = 0
    for (let i = 0; i < N; i++) if (this.alive(i)) maxT = Math.max(maxT, this.nodes[i]!.term)
    for (let i = 0; i < N; i++) {
      const n = this.nodes[i]!
      if (!this.alive(i) || n.role !== 'L' || n.term < maxT) continue
      let reach = 1
      for (let j = 0; j < N; j++) if (j !== i && this.alive(j) && this.linked(i, j)) reach++
      if (reach >= MAJ) return i
    }
    return -1
  }
  tick() {
    this.t += DT
    const t = this.t
    // restart crashed servers as followers with their old term
    for (let i = 0; i < N; i++) {
      const n = this.nodes[i]!
      if (n.downUntil > 0 && n.downUntil <= t) { n.downUntil = 0; n.role = 'F'; n.votes.clear(); n.deadline = t + this.timeout() }
    }
    if (this.msgs.length) {
      const due: Msg[] = []
      this.msgs = this.msgs.filter(m => (m.at <= t ? (due.push(m), false) : true))
      for (const m of due) if (this.alive(m.to) && this.linked(m.from, m.to)) this.deliver(m)
    }
    const hbEvery = cfg.base / 3
    for (let i = 0; i < N; i++) {
      if (!this.alive(i)) continue
      const n = this.nodes[i]!
      if (n.role === 'L') {
        if (t >= n.nextHb) { this.bcast(i, 'hb', n.term); n.nextHb = t + hbEvery }
        continue
      }
      if (t < n.deadline) continue
      if (n.role === 'C') this.splits++ // the last term ended with no winner
      if (this.preVote) {
        n.role = 'P'; n.votes = new Set([i]); n.deadline = t + this.timeout()
        this.bcast(i, 'pv', n.term + 1)
      } else this.startElection(i)
    }
    const L = this.leader()
    if (L < 0) { if (this.noLeaderSince < 0) this.noLeaderSince = t; this.bucketOk = false }
    else if (this.noLeaderSince >= 0) { this.lastOutage = t - this.noLeaderSince; this.noLeaderSince = -1 }
    if (t >= this.bucketEnd) {
      this.hist.push({ ok: this.bucketOk, el: this.bucketEl }); if (this.hist.length > WIN / BUCKET) this.hist.shift()
      this.bucketOk = true; this.bucketEl = false; this.bucketEnd += BUCKET
    }
  }
  crash() {
    const L = this.leader()
    const i = L >= 0 ? L : this.nodes.findIndex((n, k) => n.role === 'L' && this.alive(k))
    if (i < 0) return
    this.nodes[i]!.downUntil = this.t + 3000
    this.nodes[i]!.role = 'F'
  }
  view(): View {
    const L = this.leader()
    const okN = this.hist.filter(h => h.ok).length
    const avail = this.hist.length >= 10 ? (okN / this.hist.length) * 100 : NaN
    const ongoing = this.noLeaderSince >= 0 ? this.t - this.noLeaderSince : -1
    const out = ongoing >= 0 ? ongoing : this.lastOutage
    const pill = L >= 0 ? (avail < 95 ? { text: 'leader, recovering', cls: 'warn' } : { text: 'writable', cls: 'ok' }) : { text: 'no leader · read-only', cls: 'bad' }
    return {
      leader: L >= 0 ? 'N' + (L + 1) + ' · ' + this.nodes[L]!.term : 'none · ' + Math.max(...this.nodes.map(n => n.term)),
      avail: isNaN(avail) ? '–' : avail.toFixed(avail > 99.5 || avail < 10 ? 0 : 1) + '%',
      availBad: !isNaN(avail) && avail < 95,
      outage: out < 0 ? '–' : fmtMs(out),
      outLabel: ongoing >= 0 ? 'No leader for (ongoing)' : 'Last time without leader',
      outBad: out > 1000,
      elections: this.elections + ' · ' + this.splits,
      pill,
    }
  }
}

let epoch = 1
let clusters: Cluster[] = []
function build() {
  const old = clusters
  clusters = LANES.map((_, i) => new Cluster(i, 7 + epoch * 31 + i * 101))
  clusters.forEach((c, i) => { c.cv = old[i]?.cv ?? cvs[i] ?? null; c.strip = old[i]?.strip ?? strips[i] ?? null })
}
function crashLeader() { for (const c of clusters) c.crash() }
function applyCut() {
  for (const c of clusters) {
    if (!cut.value) { c.cutPair = null; continue }
    let L = c.leader()
    if (L < 0) L = Math.max(0, c.nodes.findIndex(n => n.role === 'L'))
    c.cutPair = [L, (L + 2) % N]
  }
}
function toggleCut() { cut.value = !cut.value; applyCut() }
function resetAll() { epoch++; cut.value = false; build(); views.forEach((_, i) => { views[i] = blankView() }); simSec.value = 0 }
const cvs: (HTMLCanvasElement | null)[] = []
const strips: (HTMLCanvasElement | null)[] = []
function setCv(el: unknown, i: number) { cvs[i] = (el as HTMLCanvasElement) || null; if (clusters[i]) clusters[i]!.cv = cvs[i]! }
function setStrip(el: unknown, i: number) { strips[i] = (el as HTMLCanvasElement) || null; if (clusters[i]) clusters[i]!.strip = strips[i]! }
build()

interface Cols { ink: string, muted: string, line: string, sunk: string, surface: string, signal: string, ok: string, bad: string, spark: string, pre: string, fm: string }
const fallback: Cols = { ink: '#111', muted: '#666', line: '#ccc', sunk: '#eee', surface: '#fff', signal: '#44f', ok: '#2a7', bad: '#c33', spark: '#c80', pre: '#93e', fm: 'monospace' }
let cols: Cols = fallback
function readColors() {
  const cs = getComputedStyle(document.documentElement), g = (n: string, f: string) => cs.getPropertyValue(n).trim() || f
  cols = { ink: g('--ink', fallback.ink), muted: g('--muted', fallback.muted), line: g('--line', fallback.line), sunk: g('--sunk', fallback.sunk), surface: g('--surface', fallback.surface), signal: g('--signal', fallback.signal), ok: g('--ok', fallback.ok), bad: g('--bad', fallback.bad), spark: g('--spark', fallback.spark), pre: g('--c-4', fallback.pre), fm: g('--f-mono', fallback.fm) }
}
function fit(cv: HTMLCanvasElement) {
  const dpr = window.devicePixelRatio || 1, w = cv.clientWidth, h = cv.clientHeight
  if (!w || !h) return null
  if (cv.width !== Math.round(w * dpr) || cv.height !== Math.round(h * dpr)) { cv.width = Math.round(w * dpr); cv.height = Math.round(h * dpr) }
  const ctx = cv.getContext('2d')!
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0); ctx.clearRect(0, 0, w, h)
  return { ctx, w, h }
}
function drawNet(c: Cluster) {
  if (!c.cv) return
  const f = fit(c.cv); if (!f) return
  const { ctx, w, h } = f, k = cols
  const cx = w / 2, cy = h / 2 + 10, R = Math.min(w * 0.34, (h - 96) / 1.81), r = Math.max(18, Math.min(26, R * 0.26))
  const pos = Array.from({ length: N }, (_, i) => { const a = -Math.PI / 2 + (i * 2 * Math.PI) / N; return { x: cx + R * Math.cos(a), y: cy + R * Math.sin(a) } })
  // links
  ctx.lineWidth = 1
  for (let a = 0; a < N; a++) for (let b = a + 1; b < N; b++) {
    const p = pos[a]!, q = pos[b]!
    if (!c.linked(a, b)) {
      ctx.strokeStyle = k.bad; ctx.lineWidth = 2; ctx.setLineDash([6, 4])
      ctx.beginPath(); ctx.moveTo(p.x, p.y); ctx.lineTo(q.x, q.y); ctx.stroke(); ctx.setLineDash([]); ctx.lineWidth = 1
      const mx = (p.x + q.x) / 2, my = (p.y + q.y) / 2
      ctx.fillStyle = k.surface; ctx.beginPath(); ctx.arc(mx, my, 10, 0, Math.PI * 2); ctx.fill()
      ctx.fillStyle = k.bad; ctx.font = `700 16px ${k.fm}`; ctx.textAlign = 'center'; ctx.textBaseline = 'middle'; ctx.fillText('✕', mx, my + 1)
    } else { ctx.strokeStyle = k.line; ctx.beginPath(); ctx.moveTo(p.x, p.y); ctx.lineTo(q.x, q.y); ctx.stroke() }
  }
  // messages in flight
  for (const m of c.msgs) {
    const p = pos[m.from]!, q = pos[m.to]!, u = Math.min(1, Math.max(0, (c.t - m.sent) / (m.at - m.sent)))
    const x = p.x + (q.x - p.x) * u, y = p.y + (q.y - p.y) * u
    const vote = m.kind === 'rv' || m.kind === 'pv' || ((m.kind === 'rvr' || m.kind === 'pvr') && m.ok)
    ctx.fillStyle = m.kind === 'hb' || m.kind === 'hbr' ? k.muted : m.kind === 'pv' || m.kind === 'pvr' ? k.pre : m.kind === 'rv' ? k.spark : m.ok ? k.ok : k.bad
    ctx.beginPath(); ctx.arc(x, y, vote ? 4.5 : 3, 0, Math.PI * 2); ctx.fill()
  }
  // nodes
  const L = c.leader()
  ctx.textAlign = 'center'; ctx.textBaseline = 'middle'
  for (let i = 0; i < N; i++) {
    const n = c.nodes[i]!, p = pos[i]!, up = c.alive(i)
    const fill = !up ? k.muted : n.role === 'L' ? k.ok : n.role === 'C' ? k.spark : n.role === 'P' ? k.pre : k.surface
    ctx.fillStyle = fill; ctx.strokeStyle = n.role === 'F' && up ? k.ink : fill; ctx.lineWidth = 2
    ctx.beginPath(); ctx.arc(p.x, p.y, r, 0, Math.PI * 2); ctx.fill(); ctx.stroke()
    if (i === L) { ctx.strokeStyle = k.ok; ctx.lineWidth = 2; ctx.beginPath(); ctx.arc(p.x, p.y, r + 5, 0, Math.PI * 2); ctx.stroke() }
    // election timer: the arc shrinks as the follower runs out of patience
    if (up && n.role !== 'L') {
      const left = Math.max(0, Math.min(1, (n.deadline - c.t) / (cfg.base + (c.tuned ? cfg.jitter : 0))))
      ctx.strokeStyle = k.signal; ctx.lineWidth = 3
      ctx.beginPath(); ctx.arc(p.x, p.y, r + 5, -Math.PI / 2, -Math.PI / 2 + left * Math.PI * 2); ctx.stroke()
    }
    const onDark = up && n.role !== 'F'
    ctx.fillStyle = onDark ? k.surface : !up ? k.surface : k.ink
    ctx.font = `700 15px ${k.fm}`
    ctx.fillText(up ? n.role : '✕', p.x, p.y - 1)
    ctx.fillStyle = k.ink; ctx.font = `600 14px ${k.fm}`
    const below = p.y > cy - 2
    const ly = below ? p.y + r + 18 : p.y - r - 16
    ctx.fillText('N' + (i + 1) + ' · t' + n.term, p.x, ly)
  }
}
function drawStrip(c: Cluster) {
  if (!c.strip) return
  const f = fit(c.strip); if (!f) return
  const { ctx, w, h } = f, k = cols
  const slots = WIN / BUCKET, bw = w / slots, top = 8, ph = h - top
  ctx.fillStyle = k.sunk; ctx.fillRect(0, top, w, ph)
  const off = slots - c.hist.length
  c.hist.forEach((b, j) => {
    const x = (off + j) * bw
    if (b.ok) { ctx.fillStyle = k.ok; ctx.fillRect(x, top, bw + 0.5, ph) }
    else {
      ctx.fillStyle = k.bad; ctx.fillRect(x, top + ph * 0.6, bw + 0.5, ph * 0.4)
    }
    if (b.el) { ctx.fillStyle = k.ink; ctx.fillRect(x, 0, Math.max(1.5, bw * 0.5), 7) }
  })
}

let raf = 0, stopped = false, uiAcc = 0, visible = true, acc = 0
let io: IntersectionObserver | undefined, mo: MutationObserver | undefined, mq: MediaQueryList | undefined
onMounted(() => {
  readColors()
  mq = window.matchMedia('(prefers-color-scheme: dark)'); mq.addEventListener('change', readColors)
  mo = new MutationObserver(readColors); mo.observe(document.documentElement, { attributes: true, attributeFilter: ['data-theme'] })
  const root = cvs[0]?.closest('.bench')
  io = new IntersectionObserver(([e]) => { visible = !!e?.isIntersecting })
  if (root) io.observe(root)
  clusters.forEach((c, i) => { c.cv = cvs[i] ?? null; c.strip = strips[i] ?? null })
  let last = performance.now()
  const frame = (now: number) => {
    if (stopped) return
    const dt = Math.min(100, now - last); last = now
    if (visible) {
      if (running.value) {
        acc += dt * cfg.speed
        while (acc >= DT) { for (const c of clusters) c.tick(); acc -= DT }
        uiAcc += dt
        if (uiAcc >= 250) { uiAcc = 0; clusters.forEach((c, i) => { views[i] = c.view() }); simSec.value = clusters[0]!.t / 1000 }
      }
      clusters.forEach(c => { drawNet(c); drawStrip(c) })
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
.tbl table { min-width: 600px; }
.tbl th { background: var(--sunk); }
.tbl tr:last-child td { border-bottom: 0; }
.tbl small { color: var(--muted); font-size: .875rem; }
.t-bad { color: var(--bad); font-weight: 600; } .t-good { color: var(--ok); font-weight: 600; } .t-meh { color: var(--spark); font-weight: 600; }
.ctl small, .hint-s { color: var(--muted); font-size: .875rem; line-height: 1.35; }
.btns { flex-wrap: wrap; }
.lbtn[aria-pressed="true"] { background: var(--signal-soft); border-color: var(--signal); color: var(--signal); }
.legend i.dot { width: 12px; height: 12px; border-radius: 50%; display: inline-block; margin-right: 6px; }
.legend i.dot.ring { border: 2px solid var(--ink); background: var(--surface); }
.legend i.cut { width: 18px; height: 0; border-top: 2px dashed var(--bad); display: inline-block; margin-right: 6px; }
.lanes { display: grid; grid-template-columns: 1fr; gap: 14px; }
@container (min-width: 1000px) { .lanes { grid-template-columns: 1fr 1fr; } }
.lane { border: 1px solid var(--line); border-radius: var(--r-md); padding: 14px; display: flex; flex-direction: column; gap: 10px; min-width: 0; background: var(--bg); }
.lane-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
.lane-head h3 { font-size: 1.05rem; }
.lane-cfg { font-family: var(--f-mono); font-size: .875rem; color: var(--muted); }
.lane canvas.net { height: 280px; border-radius: 6px; background: var(--surface); }
.lane canvas.strip { height: 34px; border-radius: 4px; }
.stats { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; }
.stat { background: var(--surface); border: 1px solid var(--line); border-radius: var(--r-sm); padding: 8px 10px; display: flex; flex-direction: column; min-width: 0; }
.stat .v { font-family: var(--f-mono); font-size: 1.15rem; font-weight: 500; font-variant-numeric: tabular-nums; white-space: nowrap; }
.stat .k { font-size: .875rem; color: var(--muted); line-height: 1.25; }
.stat.alert { border-color: var(--bad); }
.stat.alert .v { color: var(--bad); }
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
