# 16. The restart budget: no preStop sleep, probes every second, a CDS archive, a two-core limit, and a gap of about 30 s for now

- Status: accepted
- Date: 2026-12-01

## Context

Phase 4's exit criterion is ten seconds from a tunnel's URL failing to it serving again across a
server deploy, with one tunnel open and no stream in flight. JBurrow runs as one pod with host
networking and `Recreate` (ADR-0008), so every second between the old process stopping and the new
one routing traffic is gap for every tunnel. The phase 4 design split the gap into steps with a
target each (`docs/phase-4-staying-connected/ARCHITECTURE.md` §The restart budget) and left startup,
budgeted at 4 s from container start to the edge bound, as the step nobody had measured.

The production deployment it inherited was shaped for phase 1: a 5-second `preStop` sleep, a startup
probe every 5 s, a readiness probe every 10 s and a one-core CPU limit (ADR-0013). Three restarts of
the phase 4 image on that deployment; for the second and third, a phase 4 CLI held an HTTP tunnel open
and a probe polled its URL:

| Step | Measured |
|---|---|
| Deletion → `SIGTERM` (the `preStop` sleep) | 5.2 s |
| Drain, one idle tunnel | 0.2 s |
| Drain's end → old pod gone | 4.2–4.5 s |
| Old pod gone → new container running | ≤ 1 s |
| Container start → edge bound | 26.4–27.9 s |
| Edge bound → `Ready` | 2.1–3.6 s |
| `Ready` → the client reconnected | 2.7–3.2 s |
| **The URL failing → serving again** | **39.8 s, 43.1 s** |

Both times the CLI came back with the same URL, its name seeded from the lease. The first of the three
restarts ran with no tunnel open, so nothing had kept Neon awake: three starts in a row
failed to connect for Flyway and the gap was 174 s. Startup is two thirds of the gap even when the
database behaves.

To see what startup is made of, the same image was measured locally under the production container settings (the same
`JAVA_TOOL_OPTIONS`, a 4 GiB memory limit, a read-only root file system) against an awake Postgres, so
the database is out of the numbers. "Started in" is Spring's own figure; each value is the median of
three starts:

| Image | CPU limit | Started in |
|---|---|---|
| launcher layout, no archive | 1 | 34.4 s |
| CDS archive | 1 | 22.1 s |
| launcher layout, no archive | 2 | 9.4 s |
| CDS archive | 2 | 6.2 s |
| CDS archive | 3 | 4.1 s |
| launcher layout, no archive | 4 | 7.8 s |
| CDS archive | 4 | 4.5 s |
| CDS archive, C1 only (`-XX:TieredStopAtLevel=1`) | 1 | 5.2 s |
| CDS archive, C1 only | 2 | 3.2 s |

Two things stand out. Startup is CPU time, not waiting: Postgres was local and awake. And a one-core
limit costs far more than half: from one core to two, startup falls by a factor of 3.6, because the
JIT compiler threads spend the quota the main thread needs, and code stays interpreted for longer
while they catch up.

## Decision

- **No `preStop` sleep.** With one pod, nothing else takes the traffic while the old pod sleeps; the
  sleep is gap. The drain (phase 4's `GOAWAY` and 5-second bound) does the work the sleep was for.
- **Startup and readiness probes every second**, the startup probe's failure threshold raised to 120
  so it still allows two minutes. The readiness timeout drops to one second. Liveness stays at 20 s,
  and `terminationGracePeriodSeconds` at 30.
- **A class data sharing archive in the image.** The image build runs the server once with the `cds`
  profile and `-Dspring.context.exit=onRefresh`: the context refreshes with no database (Flyway off,
  Hibernate told its dialect, no schema validation) and the JVM exits before any lifecycle starts, so
  nothing binds and nothing connects. `-XX:ArchiveClassesAtExit` writes every class it loaded to
  `application.jsa`, and the entry point maps it with `-XX:SharedArchiveFile`. The image runs
  `java -jar jburrow-server.jar` from Spring Boot's plain extract layout: the archive only holds classes
  from the JDK's own class loaders, and the launcher layout loads the application through one of
  Spring Boot's. It saves about 40% of startup at every CPU limit measured.
- **A two-core CPU limit.** The request stays at 250m, so nothing is reserved that wasn't before. The
  limit only lets a start, or a burst, use a second core when the node has one free.
- **Phase 4 exits at the gap these give, about 30 s, not at ten.** With all four applied, a restart
  on production measured:

  | Step | Before | After |
  |---|---|---|
  | Deletion → `SIGTERM` | 5.2 s | 0.2 s |
  | Drain | 0.2 s | 0.6 s, three requests in flight |
  | Drain's end → old pod gone | 4.2–4.5 s | 1.7 s |
  | Old pod gone → new container running | ≤ 1 s | 0.6 s; 7.9 s when the deploy brings a new image |
  | Container start → edge bound | 26.4–27.9 s | 13.0–19.5 s |
  | Edge bound → `Ready` | 2.1–3.6 s | ≤ 1.5 s |
  | `Ready` → the client reconnected | 2.7–3.2 s | 5.5–6.4 s, on a client link at 600–1,000 ms round trip |
  | **The URL failing → serving again** | **39.8 s, 43.1 s** | **28.8 s** |

  Every restart, before and after, gave the client its URL back without the user doing anything,
  which is what phase 4 is for. The ten seconds would take startup down to about 4 s, from 13 to 20 on
  this node, with work that doesn't change what a user can do (see Consequences). Accounts (phase 5)
  are worth more to the people using JBurrow now than the next twenty seconds of a deploy, so the
  ten-second target moves to the phase 4 design's open questions and phase 4 is complete with the
  measured gap.

## Consequences

- The image grows by about 100 MiB, the archive. It lives in the application layer, rebuilt with
  every commit, so a deploy pulls it each time; that pull is a step of the gap to watch.
- The archive is made by the image's own JDK, so it can never disagree with the runtime it is used
  with. If the JVM refuses the archive (a different garbage collector, say), it starts without it and
  logs why, slower but correct.
- The `cds` profile has to keep up with the server: a bean that connects to something during context
  refresh fails the image build until the profile covers it. That failure is loud and early, at build
  time.
- Startup waits on Postgres. A Neon that won't connect is a gap with no bound, as the first baseline
  restart showed; that is an open question of the phase 4 design, not something this budget covers.
- A deploy costs every tunnel about 30 s, 37 s when it brings a new image. The levers left for the ten
  seconds, in order: pulling the image before the old pod stops (an ArgoCD `PreSync` hook running the
  new image once); C1-only compilation, after a throughput measurement; a third core on the limit;
  and starting Hibernate and the lease seeding alongside the web servers, or Spring AOT. Production's
  CPU is about half as fast as the machine the local numbers came from, so each is measured there.
- The phase 4 exit was declared on the restarts above. The exit criteria that need a deliberate test
  (a second principal refused the name during a deploy, a TCP tunnel, a crash, an ingress reload, a
  network change, a slow upload, a phase 3 CLI at a deploy) were not run on production at the exit;
  the end-to-end suites prove the same behaviours with a real server and client in one JVM.

## Alternatives considered

- **Keeping the `preStop` sleep.** It exists so an ingress stops routing to a pod before the pod stops
  listening. With one pod there is nowhere else to route to, so it only lengthens the gap.
- **A longer drain.** Every second of drain is a second of gap for every tunnel, including the idle
  ones. 5 s covers ordinary requests, and anything longer is cut at the end of any drain anyway.
- **Two pods.** The only way to no gap at all, and out of scope: host networking and the TCP port range
  mean two pods can't bind the same ports (ADR-0008).
- **C1-only compilation (`-XX:TieredStopAtLevel=1`).** The fastest start measured, 3.2 s at two cores,
  because nothing waits on C2. But it holds for the life of the process: the relay, the codec and the
  flow model never get C2's code. It is the first lever if production's gap is over budget, and
  needs a throughput measurement (`scripts/load/StreamLoad.java`) before it is taken.
- **Spring AOT or a native server image.** Larger changes to how the server is built and run, for a
  saving CDS and the CPU limit may already give. Revisit if they don't.
