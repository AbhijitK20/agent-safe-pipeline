# What `agentsafe proxy` adds to a request

The gateway sits in the path of every request it governs, so the first question an operator asks
is what it costs. [`scripts/benchmark/Overhead.mjs`](../../scripts/benchmark/Overhead.mjs)
measures it, and the [Proxy overhead benchmark](../../.github/workflows/benchmark.yml) workflow
runs it on a GitHub-hosted runner every week, on every pull request that changes it, and on
demand. Each run's summary page shows the table, and its `proxy-overhead` artifact holds the full
result.

## What it measures

Three paths, each at the same constant request rate on loopback:

| Path        | What happens                                                                                                                                                |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| direct      | the load generator calls the upstream itself: the baseline                                                                                                  |
| passthrough | a read through the gateway, which no route governs                                                                                                          |
| governed    | a write through the gateway: the intent captured and hashed, a decision from the local Decionis double, the grant checked, the exact request forwarded once |

The overhead is each gateway path's latency less the direct path's, at the same percentile.

## How it measures

- **An open loop at a constant rate.** Requests go out on a fixed schedule whatever the answers do,
  and each latency is measured from the moment the request was due, not the moment it was sent. A
  slow answer therefore counts against every request queued behind it rather than hiding them
  (coordinated omission).
- **Separate processes.** The upstream and the local Decionis double run in one child process,
  the gateway (the real `agentsafe` binary) in another, and the load generator in a third, so no
  two share an event loop.
- **Every sample is checked.** A governed write must come back `AgentSafe-Execution: FORWARDED`
  and a read `PASSTHROUGH`; a request that took any other path fails the run rather than counting
  as a fast answer.
- **A warm-up first.** Five seconds on each path before it is measured.

## What it does not measure

- The network between a gateway and Decionis, and the time Decionis takes to decide. The local
  double decides on loopback; a hosted decision adds that round trip. Shadow mode measures it on
  your own traffic ([shadow mode](../shadow-mode.md)).
- Throughput limits. The rate is fixed; the benchmark answers what the gateway adds at that rate,
  not how many requests it can take.
- Your machine. A shared CI runner is noisy, so compare runs with each other rather than reading
  one run as a guarantee.

## Run it yourself

```bash
pnpm --filter @decionis/agent-safe-pipeline build && pnpm --filter @decionis/agentsafe build
node scripts/benchmark/Overhead.mjs --rate 200 --seconds 30 --warmup 5
```

It prints the result as JSON (`agentsafe-proxy-overhead/1`), with the commit, the Node version and
the machine it ran on. Run it on an idle machine: anything else competing for the CPU shows up as
gateway overhead.
