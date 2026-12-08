# firecrawl gold trace examples

<!-- cover:start -->
## The issues in this repository

Each issue has its own folder with its own README and `reproduce.sh`. Pick one, open its folder, and follow "Reproduce it". The pictures are drawn from the recordings in that folder.

### [Firecrawl: the queue worker's liveness probe fetches a host that only exists in the hosted cluster](controls/firecrawl-worker-liveness-probes-hardcoded-k8s-host/)

Firecrawl is a web scraping API with a separate queue-worker process. The worker's liveness check fetched a hard-coded host name, `http://firecrawl-app-service:3002`, that exists only inside Firecrawl's own hosted Kubernetes cluster. Anywhere else (a self-hosted install, docker-compose) the check always failed, so the orchestrator kept restarting healthy workers. PR 1747 removes the hard-coded network check. **Resiliency, web requests, configuration.** Control case (fixed upstream); captured, not reproduced.

[![What goes wrong](controls/firecrawl-worker-liveness-probes-hardcoded-k8s-host/diagrams/issue-flow.svg)](controls/firecrawl-worker-liveness-probes-hardcoded-k8s-host/)

This case was captured from the upstream fix and has not been reproduced or recorded with AppMap yet. The issue graph is drawn from the code at the commit before the fix.

Details: [controls/firecrawl-worker-liveness-probes-hardcoded-k8s-host/](controls/firecrawl-worker-liveness-probes-hardcoded-k8s-host/).
<!-- cover:end -->

AppMap gold trace review cases for firecrawl: each case folder holds the setup files Devin wrote (appmap.yml, the gold trace manifest, focused tests, setup scripts), the recordings, the review, and a `reproduce.sh` that rebuilds it.

How every case is built is in [PROTOCOL.md](PROTOCOL.md). Folder layout is the same as the original `evlawler/goldtrace-examples` repository, so relative paths in the scripts still work.

## Cases

- [`controls/firecrawl-worker-liveness-probes-hardcoded-k8s-host`](controls/firecrawl-worker-liveness-probes-hardcoded-k8s-host) — from `devin/1790200099-controls-crawl-fix-cases`

Copied from `evlawler/goldtrace-examples` on 2026-11-23. That repository is unchanged and still holds the full history and Devin's original branches.
