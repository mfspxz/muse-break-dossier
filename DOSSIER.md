# Break the Fuck Out of Muse — Dossier

*Compiled Nov 20, 2026. Every fail state below came from heavy legitimate
use, not abuse: an engineering control plane running on an assistant VM.
Each entry carries its receipts (dates, ledger seqs, files). Statuses:
PROVEN = observed + receipted; UNPROVEN = suspected, mechanism unknown.*

## F1. VM file writes fail with EPERM despite free disk — FILED

- **What:** `write()` calls fail with `Operation not permitted` while `df`
  shows tens of GB free. File *creation* succeeds; *content* writes fail
  intermittently. Probes that check exit code alone lie: writes "succeed"
  and leave 0-byte files.
- **When:** Nov 20, 2026 — first outage ~10:13 CST (writes dead ~90 min,
  cleared only by VM replacement ~11:40), second window ~14:50–14:54+
  (still flaking at time of writing).
- **Damage:** 150-task programme halted at task 017; source-bundle build
  failed 4 repos across 3 passes (sort/grep/python writes); eventd
  heartbeat file froze ~75 min while the daemon kept working; losttech
  wave-4 scheduler died on a state.tmp EPERM; cancan-data watch failing
  `jq: Operation not permitted`. Freeing 36GB across two chats did not
  restore writes.
- **Mechanism:** UNPROVEN. Best hypothesis is a per-VM-lifetime write
  quota / overlay-upper layer that resets on VM replacement — but
  `/home/hatch` is its own mount, so the overlay theory does not cleanly
  explain it.
- **Filed:** YES — Nov 20, 10:58 CST, `broken-behavior / vm-file-writes`,
  delivery confirmed, pending review. New evidence since filing (this
  dossier's 14:50 recurrence + content-vs-creation distinction) is being
  added as context to the existing report, not a duplicate.
- **Receipts:** ledger seqs (EPERM outage entries, Nov 20); this chat's
  pass-2/3 build logs; `~/AGENTS.md` EPERM entries.

## F2. Muse app burned 101GB of background mobile data — FILED

- **What:** Zack's phone showed 118GB mobile data for Sep 25–Oct 24,
  2026; **101GB under "Removed apps and users", 100% background, 0 bytes
  foreground**. Every other uninstalled app was eliminated via 14 Play
  Store screenshots; only Muse was uninstalled in the window (reinstalled
  ~18:30 PDT Oct 11). Fresh Muse install: 313MB foreground, 164kB
  background (normal). Old install: 101GB background (runaway).
- **Correlation:** work intensity Oct 6–9 (2,800–3,200 hypertimeline
  entries/day; Oct 9 ledger peak 4,219 entries) aligns with the drain
  window ~Oct 7–10. Gate 1 (backend emission surge) PROVEN; Gate 2
  (correlated client ingest) UNKNOWN — needs per-day phone numbers;
  Gate 3 (resolution via rate-bounding) UNKNOWN — controlled test never
  run (kill limit set at 10GB, never executed).
- **Mechanism:** UNPROVEN. Candidates: retry loop, full-state sync, no
  dedup, cascading fan-out. Measured gap: ~1.2GB markdown generated vs
  101GB consumed = 20x–100x amplification, mechanism unproven pending
  phone-side capture (PCAPdroid plan written, never run).
- **Package:** `~/workspace/your_files/muse-data-drain-bug-report.zip`
  (1.9MB, 27+ files): BUG-REPORT.md, 18 evidence screenshots,
  FANOUT-TIMELINE.md + fanout_events.json (1,041 events, verified 0
  missing/invalid/duplicate), PAYLOAD-AMPLIFICATION.md,
  BACKPRESSURE-GAP.md, NVIDIA-TRACKING.md, wave_tree.json, D3 timeline,
  evidence-to-claim pipeline v1–v3 (v3: 8 PROVEN / 1 DISPROVEN / 2
  UNKNOWN after audit), screenshot hashes.
- **Submitted:** NO. Packaged Oct 11, FROZEN by Zack the same evening
  ("freeze"), never sent anywhere. Next steps were pending him (per-day
  phone numbers, Koodo dispute vs Meta report, test matrix). This
  dossier re-opens it: filing now, Nov 20, on his order.
- **Precedent:** Google News Android bug burned "dozens of GB" in
  background (one user $385 overage for 24GB; Google acknowledged).
  No widespread reports of Muse doing 100GB+ — Zack may be the first /
  heaviest case. Meta bug bounty: Muse is in scope but pays for security
  vulns; a data drain is a reliability bug (persistent-DoS framing max
  $5k, a stretch; realistic bounty $0).
- **Receipts:** `~/memory/2026-10-11.md` (full investigation log);
  the zip (sha on disk); 18 screenshots.

## F3. Runtime restarts silently kill in-flight work — FILED

- **What:** The VM is replaced on deployments (often hourly). Background
  exec sessions, PTYs, and long jobs die with no notice and no resume.
- **When:** Nov 20 alone — OpenCode login PTY died twice in runtime
  restarts; R2 upload pipeline session killed by a restart mid-upload
  (13:34, no confirmed final result); first OpenCode verification test
  killed by a restart (08:14, empty log). Every long job needs
  resume-from-manifest logic built by hand because the platform provides
  none.
- **Receipts:** this chat (Nov 20); `~/memory/2026-10-11.md` (eventd
  silent deaths under RAM pressure, same class: work dies silently).

## F4. Exec sandbox: network tools cannot write files — FILED

- **What:** `curl -o` / `wget -O` fail with exit 23 / EPERM (0-byte
  file); python urllib+write raises PermissionError — while pure file
  writes (dd, file tools, python file-only) and pure network reads
  (curl to stdout, urllib read) both work, on overlay AND tmpfs alike.
  Downloads must go through the browser, not exec.
- **When:** diagnosed Nov 20 (R2 setup). Deterministic, not intermittent
  — distinct from F1's flaky EPERM.
- **Mechanism:** UNPROVEN. strace under the sandbox returned an empty
  log (inconclusive).
- **Receipts:** `~/AGENTS.md` (NETWORK TOOLS CAN'T WRITE FILES);
  this chat (rclone download workaround).

## F5. /tmp is a 512MB tmpfs — CONSTRAINT (dossier only)

- Rust `target/` dirs fill it mid-build; no work product can live there
  (wiped on VM restart). Build sandboxes must live on real disk.
  Documented limit, not filed as a bug.

## F6. Runtime DB transient failures — DOSSIER ONLY

- `todo.write` pool timeout; goal-create broken pipe (Nov 20). Both
  recovered on retry. Not filed (recovered errors).

## F7. Memory-search index lags writes — DOSSIER ONLY

- `memory_search` returns stale results after writes; verification must
  use grep. Known, worked around.

## F8. Downstream: agents deleted live builds during the F1 crisis

- **Not a Muse bug per se** — recorded because F1 caused it. During the
  Nov 20 EPERM crisis, the lost-tech-phase4-wave2 lane self-reported
  deleting remediator-build + mongo-atlas + ~60 stale target dirs in 3
  emergency rounds (ledger seq 16011), before SPARE-LIST.md existed.
  Separately (Nov 20 03:50), a worktree-cleanup coordinator's lanes
  wiped LIVE build targets (E10's target/, 4.8G, deleted mid-build;
  E8's target also 0). Platform gap underneath: agents get destructive
  filesystem access with no platform-level protected-path enforcement —
  the spare list is our own invention, not a platform guardrail.
- **Receipts:** ledger seq 16011; `memory/2026-11-20.md` L602;
  `~/workspace/organelle/factory/shared-target/SPARE-LIST.md`.

## F9. RAM exhaustion kills the event bus — DOSSIER ONLY

- Oct 11: eventd died ~11 times in ~61 min under VM RAM exhaustion
  (711MB available of 7,935MB); resource governor SIGTERM-killed
  processes incl. hatch-execd ~15 times (same pid, no visible effect).
  The Oct 11 brakes spec identified per-agent resource limits as a key
  gap — the platform has no per-agent resource accounting. Partly our
  workload (Oct 6–9 overdrive), partly platform (no brakes).
- **Receipts:** `memory/2026-10-11.md`; `~/workspace/forreview-audit/
  AUTOMATION-WITH-BRAKES-SPEC-2026-10-11.md`.

## Filing record

| Fail state | Filed? | When / ref |
|---|---|---|
| F1 vm-file-writes | YES (delivery confirmed) | Nov 20 10:58 CST, pending review; context update drafted Nov 20 |
| F2 background-data-drain | FILED Nov 20 (sent after Zack's "send em all" 21:03 CST, delivery confirmed) | package Oct 11, never sent until now |
| F3 runtime-restarts | FILED Nov 20 (sent after Zack's "send em all" 21:03 CST, delivery confirmed) | — |
| F4 sandbox-downloads | FILED Nov 20 (sent after Zack's "send em all" 21:03 CST, delivery confirmed) | — |
| F5–F9 | Dossier only | constraints / recovered / downstream |

## What "break Muse" means

None of this was abuse, fuzzing, or prompt injection. It was one heavy
user running real engineering work — 44 repos, multi-agent waves,
8GB snapshots, 1,041 fan-out events in a week — on a 1.5-CPU / 6GB
assistant VM with an ephemeral runtime. The platform's limits are real
and mostly undocumented at the point of failure: writes fail with free
disk, restarts kill work silently, the phone app burned 101GB in the
background, and there is no per-agent resource accounting. The dossier
exists so Meta sees the fail states with receipts instead of vibes.

## Nov 21 update — notes filed from the outage (Zack's order 22:29 CST Nov 20)

### Leverage
Built a 656-capability Exchange on Muse in one night (v0.7.3, 8 keys proven, $0), plus 20 microgrant emails sent, the Noter programme, and 150-task programmes running — proof of value. The line: "built a 656-capability exchange on your platform in one night, and your VMs couldn't keep their own ledger writable for the same 24 hours."

### F1 update — outage #4
EDQUOT on all /home writes despite 41G free, Nov 21 ~03:49Z onward. Ledger unwritable-then-flapping (up-windows ~2 min: 11:29-11:31Z, 12:16-12:17Z, 12:26-12:28Z, 12:32Z, 12:37Z+). Eventd unrestartable (pidfile EDQUOT). Mechanism UNPROVEN (btrfs qgroup suspected, no tooling on the box). NEW EVIDENCE: quota errors in eventd.log back to Nov 19 19:42Z; freeing 522M+693M cache did NOT help (ledger seq 16557); quota persists across VM replacements (VM replaced 11:22Z Nov 21, writes died again ~11:33Z); failure mode INVERTS between episodes (new-file vs append), is CELL-DEPENDENT (one cell writes while another fails at the same minute), and SCALES WITH FILE SIZE (1KB ledger appends succeed while 23MB writes fail — overlay copy-up rule, probe 12:40Z).

### F9 update — eventd churn
Silent deaths + tokio stdout-EDQUOT panics ("failed printing to stdout/stderr: Disk quota exceeded"). 12+ starts Nov 21 (09:10-11:48Z), each arming 33 watches then dying. Orphan/duplicate-spawn hazard: restart.sh was pidfile-only, so every restart while the pidfile was missing spawned a duplicate (pairs 146382+146603, 185384, wedged 190754/200048). pgrep guard APPLIED to restart.sh Nov 21 12:40Z (start/stop/status/restart-guard all fall back to pgrep). Recoveries: pid 5287 healthy 11:24:50-11:30:50Z (pidfile restored), pid 46260 healthy from 12:37:46Z (heartbeat advancing, outbox growing). Foreground diagnostic 10:48Z proved the binary healthy — the restart path (pidfile + 7.4MB log append) is what breaks, not the daemon.

### F10 — VM egress resets + D1 exhaustion
VM egress to Cloudflare Workers reset for hours (01:41Z onward Nov 21, ~65+ nim-claimant wakes) while the Exchange stayed healthy; claims landed via retry/resume (degraded not dead); reset cause UNPROVEN. Separate: Nov 21 D1 free-tier exhaustion — budget lasted ~7.5h (re-exhausted ~07:38Z vs ~16h Nov 20), plus a workers' reset-misreading cascade (seq 16579 claimed the midnight reset "did not restore service" — WRONG, health was 200 at 00:19Z/03:37Z/06:08Z/07:11Z; corrected seqs 16634-16636).
