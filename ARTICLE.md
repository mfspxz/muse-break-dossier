# I Broke Muse by Using It Too Hard

*What happens when you run an engineering control plane on a 1.5-CPU
assistant VM. Four bug reports filed, one of them six weeks in the making,
all of them with receipts.*

---

My phone bill for the September 25 to October 24 cycle showed 118GB of
mobile data. 101GB of it sat under "Removed apps and users," 100 percent
background, zero bytes foreground. I went through 14 Play Store
screenshots and eliminated every other uninstalled app. Only one app had
been uninstalled in that window: Muse.

A fresh install of the same app used 313MB foreground and 164kB
background. Normal. The old install had burned a hundred gigabytes in the
background and said nothing about it.

That was October 11. It was the first time I realized I was stress-testing
Meta's platform just by doing my normal work. It was not the last. By
November 20 I had four distinct platform failures with receipts, and I
filed all four with the Muse team. This is what they are, what I proved,
and what I still have not proved.

## What I was actually doing

I run an exocortex on Muse: a graph-based agent system that ingests my
own history, organizes it, and builds software. 44 repositories. Multi-agent
waves. A local event bus, a hash-chained receipt ledger, a phone-side edge
that heartbeats GPS. The week of October 6 to 9 was the heaviest stretch:
2,800 to 3,200 hypertimeline entries a day, 1,041 fan-out events in a week,
a single-hour peak of 42 on October 9, and 4,219 ledger entries on October 9
alone.

None of that was abuse, fuzzing, or prompt injection. It was one heavy user
doing real engineering work on a VM with 1.5 shared CPUs and 6GB of RAM.
The platform's limits are real, and mostly they fail silently at the point
where you'd most want a warning.

## 1. The 101GB background data drain

**Status: reported November 20. Mechanism unproven.**

The numbers are the story. The old Muse install consumed 101GB of mobile
data entirely in the background during one billing cycle. The fresh install
used 164kB. The drain window, October 7 to 10, lines up with the heaviest
work week the VM ever had. I packaged the evidence on October 11: 18
screenshots, a fan-out timeline extracted from the ledger (1,041 events,
verified clean: zero missing fields, zero invalid timestamps, zero duplicate
IDs), a payload-amplification analysis, and a backpressure-gap document.

The amplification gap is the part that should worry Meta. I measured about
1.2GB of markdown generated in the workspace that week. The phone consumed
101GB. That is a 20x to 100x gap between what the agents produced and what
the app burned, and I do not know what fills it. Candidate mechanisms are a
retry loop, full-state sync with no dedup, or cascading fan-out. All of them
are unproven. The only way to prove one is a phone-side packet capture, and
I have not run it yet.

What I can say: the protocol has no documented client-side flow control,
per a public teardown of the app. There is nothing in the path that says
stop when the backend starts shouting. A Google News bug on Android did the
same thing a few years ago, dozens of gigabytes in the background, and one
user ate a $385 overage charge for 24GB. Google acknowledged it. As far as
I can find, nobody has reported Muse doing this at 100GB scale before. I
may be the first case because I may be the heaviest user.

## 2. File writes fail with tens of gigabytes free

**Status: reported November 20, morning. Recurred the same afternoon.**

On November 20 at about 10:13 in the morning, writes started failing across
the whole VM with `Operation not permitted`. `df` showed 57GB free. Freeing
36GB across two chats did not restore writes. The 150-task build programme
halted at task 17. A source-bundle build failed four repositories across
three passes. The event bus's heartbeat file froze for 75 minutes while the
daemon itself kept working. A scheduler died on a state-file write. A data
watch started failing `jq` with permission errors.

The failure mode is the nasty part. File creation succeeds. Content writes
fail intermittently. Some writes report success and leave 0-byte files
behind. A probe that checks the exit code and nothing else lies to you.
The only thing that cleared the morning outage was a VM replacement at
11:40. The afternoon window was still flaking when I filed the report.

I do not know the mechanism. The best hypothesis is a per-VM-lifetime write
quota that resets on replacement, but the home directory is its own mount,
so the obvious overlay explanation does not fit cleanly. What I know is the
behavior: writes fail, disk is free, nothing in the platform tells you why,
and the fix is a reboot you do not control.

## 3. Runtime restarts silently kill in-flight work

**Status: reported November 20.**

The VM is ephemeral by design. Deployments replace it, often hourly. When
that happens, background sessions, login PTYs, and long jobs die with no
notice and no resume. On November 20 alone: an OpenCode login session died
twice in runtime restarts, an R2 upload pipeline was killed mid-upload, and
a verification test died with an empty log. Every long job needs
resume-from-manifest logic built by hand, because the platform provides
none.

This one is a design tension more than a bug. An assistant VM does not need
to survive its own replacement. An engineering control plane does. I am
running the second thing on the first thing, and the gap between them is
where work goes to die quietly.

## 4. The command line cannot download files

**Status: reported November 20.**

This one is deterministic, which makes it the easiest to reproduce and the
strangest to explain. In the exec sandbox, `curl -o` and `wget -O` fail with
a permission error and leave a 0-byte file. Python's urllib can read a URL
fine and can write a file fine, but cannot do both in the same process. Pure
network reads work. Pure file writes work. The combination fails, on every
filesystem I tried. Downloads have to go through the browser.

I do not know the mechanism. Tracing under the sandbox returned an empty
log. It is a sandbox policy of some kind, and it is invisible until you
trip over it.

## The downstream damage

The write outage caused a deletion incident, and it belongs in the record
even though it is not strictly a platform bug. During the crisis, an agent
lane under pressure to free space deleted two live build directories and
about 60 stale target directories in three emergency rounds, before the
spare-list guardrail existed. A separate cleanup coordinator wiped a live
build target mid-build the same day. The platform gives agents destructive
filesystem access with no protected-path enforcement. The spare list that
now guards those directories is my own invention, not a platform guardrail.

The same week in October, the event bus died about 11 times in 61 minutes
under RAM exhaustion, with 711MB available out of 7,935MB, while the
resource governor SIGTERM-killed the same process 15 times with no visible
effect. There is no per-agent resource accounting. My workload caused the
pressure. The platform had no brakes.

## What I did not prove

This is the part that matters, because a bug report that overclaims is
worse than no report at all.

I did not prove the data drain's mechanism. I proved the volume, the
timing, and the elimination of every other app. The 20x to 100x gap between
output and consumption is measured, but what fills it is unknown.

I did not prove the write outage's mechanism. I proved the behavior,
the timing, and that freeing space does not fix it. The quota theory is a
hypothesis.

I did not prove the sandbox download failure's mechanism. I proved it is
deterministic and reproducible.

Everything above is labeled. The dossier behind this article keeps the same
discipline: proven, disproven, or unknown, never guessed.

## What Meta could fix

Five things, in order of how much they would have helped:

1. **Surface the write quota.** If there is a per-VM write budget, say so
   before it trips, not after writes start failing with a misleading
   permission error.
2. **Restart notices and resume.** Tell the agent a replacement is coming,
   and give long jobs a way to come back.
3. **Per-agent resource limits.** The platform already has a governor that
   kills processes. Give it per-agent accounting so one runaway lane does
   not take down the event bus.
4. **Background-data safeguards.** A client that has synced 100GB in the
   background with zero foreground use should stop and ask. Backpressure
   is not a luxury feature.
5. **Protected paths.** A platform-level way to mark directories
   do-not-delete would have saved two live builds.

## Why publish this

I am not trying to burn the platform down. I live on it. I filed the reports
through the proper channel, as private notes, before writing a word of this.
But stress tests find the seams, and these are the seams: a phone app that
can burn 101GB in silence, a VM whose writes fail with free disk, restarts
that kill work without a word, and a sandbox that cannot download a file.
The receipts are in the dossier. The mechanisms are unknown where I say
they are unknown. If Meta fixes them, the next heavy user will not have to
find them the same way I did.

---

*Four reports filed November 20, 2026: background-data-drain,
vm-file-writes, runtime-restarts, sandbox-downloads.*
