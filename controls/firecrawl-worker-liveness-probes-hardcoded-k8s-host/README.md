# Firecrawl: the queue worker's liveness probe fetches a host that only exists in the hosted cluster

<!-- cover:start -->
## At a glance

Firecrawl is a web scraping API with a separate queue-worker process. The worker's liveness check fetched a hard-coded host name, `http://firecrawl-app-service:3002`, that exists only inside Firecrawl's own hosted Kubernetes cluster. Anywhere else (a self-hosted install, docker-compose) the check always failed, so the orchestrator kept restarting healthy workers. PR 1747 removes the hard-coded network check. **Resiliency, web requests, configuration.** Control case (fixed upstream); captured, not reproduced.

![What goes wrong](diagrams/issue-flow.svg)

## Recordings

This case was captured from the upstream fix and has not been reproduced or recorded with AppMap yet. The issue graph is drawn from the code at the commit before the fix.

## Where to look

The defect and the fix are quoted from the code in the sections below; the fix itself is in [`files/fix.diff`](files/fix.diff).

---
<!-- cover:end -->

upstream       firecrawl/firecrawl
    what it is     Web scraping and crawling API. `apps/api` runs both the HTTP API and a
                   separate queue-worker process that consumes BullMQ jobs from Redis; the
                   worker exposes `GET /liveness` for the orchestrator
    stack          TypeScript, Node, Express, BullMQ on Redis, Postgres/ClickHouse (not on
                   this path)
    BASE           dcbed186a939cebf99abddb68bb2898f1f018e0b   parent of the fix
    HEAD           72b9074ecdf96f7b1e6d447a80a858b7a7b9cd2e   "Fix queue worker liveness endpoint
                                                              for self-hosted environments (#1747)",
                                                              2025-07-02
    pull request   https://github.com/firecrawl/firecrawl/pull/1747
    taxonomy       AI-O08  region or service endpoint written into code, one environment calls
                           another environment's backend
                   AI-R08  non-critical dependency added to the health check, the app is taken
                           out of service when a thing it can live without is down
    crawl record   files/crawl-record.json (both records; agent: Devin, kind: fixes)
    status         captured, not reproduced

HEAD is the fix. The defect is on BASE.

## The defect, read from the code at BASE

`apps/api/src/services/queue-worker.ts`, around line 1585:

```ts
let currentLiveness: boolean = true;

app.get("/liveness", (req, res) => {
  if (isWorkerStalled) {
    currentLiveness = false;
    res.status(500).json({ ok: false });
  } else {
    // networking check
    robustFetch({
      url: "http://firecrawl-app-service:3002",
      method: "GET", mock: null, logger: _logger,
      abort: AbortSignal.timeout(5000), ignoreResponse: true,
    })
      .then(() => { currentLiveness = true; res.status(200).json({ ok: true }); })
      .catch(e => {
        _logger.error("WORKER NETWORKING CHECK FAILED", { error: e });
        currentLiveness = false; res.status(500).json({ ok: false });
      });
  }
});
```

Two things are wrong at once, and the two crawl records each name one:

- **AI-O08.** `firecrawl-app-service:3002` is the Kubernetes service name of the API in the
  hosted deployment. In a docker-compose self-host, or anywhere else, the name does not
  resolve, `robustFetch` rejects, and the handler answers 500.
- **AI-R08.** Whether the worker can reach the API has nothing to do with whether the
  worker is alive. The worker's job is to pull from Redis and scrape. A liveness probe
  that fails on an unrelated fetch tells the orchestrator to kill a process that is
  working, and it does: with a 5 s timeout and the usual probe settings the worker is
  restarted in a loop while jobs it was processing are abandoned mid-flight.

The code supports both readings. They are the same lines.

## The fix

The fetch is gated on `USE_DB_AUTHENTICATION === "true"` (the hosted mode), and its
target is read from `FIRECRAWL_APP_HOST` / `FIRECRAWL_APP_PORT` / `FIRECRAWL_APP_SCHEME`
with the old literal as the default. Outside hosted mode the handler answers
`200 {ok: true}` after the stall check alone. Full diff in `files/fix.diff` (one file,
+27 −18). Note that the fix removes the check for self-hosters and keeps it, still as a
liveness dependency, for the hosted cluster. AI-R08 is only half addressed.

## Why nothing names it

CWE has hardcoded-credential and hardcoded-path entries, not "hardcoded another
environment's hostname". Liveness-vs-readiness confusion is operational folklore, not a
weakness entry, and a scanner sees a well-formed URL and a correct 500-on-error branch.
In a trace it is one HTTP request from inside a `/liveness` handler to a host that is not
the process's own dependency, followed by a 500.

## Reproduction plan (not run)

1. `apps/api`: `pnpm install`, a local Redis (the worker connects on start). Postgres is
   not needed for this path. Set `USE_DB_AUTHENTICATION=false` as a self-host would.
2. Probe: start the worker module in a test (or the worker process with
   `appmap-node`), `GET /liveness`. Do not stub DNS. The point is that
   `firecrawl-app-service` does not resolve here either.
   BASE: 500 `{ok:false}` after up to 5 s, log line `WORKER NETWORKING CHECK FAILED`.
   HEAD: 200 `{ok:true}` immediately.
3. Control on both sides: set `isWorkerStalled = true` (or drive the stall timer) and
   confirm 500 on both, so the stall branch is shown untouched.
4. Optional second HEAD run with `USE_DB_AUTHENTICATION=true` and no
   `FIRECRAWL_APP_HOST` to show the hosted path still fails the same way, which is the
   AI-R08 remainder.
5. Trace to keep: the `/liveness` request recording, `robustFetch` → outbound fetch with
   its URL argument on BASE, absent on HEAD.

Expected: step 2 differs by side. Step 3 identical.

## What is in this folder

    README.md                 this file
    files/crawl-record.json   the AI-O08 and AI-R08 crawl records, verbatim
    files/fix.diff            the fix, apps/api/src/services/queue-worker.ts only
