# Experimental Testing Repos

This organization hosts **live, intentionally messy GitHub repositories** for experimenting with and pressure-testing open-source developer tools that need realistic, complex Git and GitHub data (open pull requests, stacked branches, merge conflict clusters, renames, stale bases, and semantic test failures).

> **Notice:**
> - **Not for production use.** Everything here is a synthetic test fixture. Use at your own risk.
> - **100% fictional.** All project names, code, commit histories, and pull requests are completely fictional. Any resemblance to real persons, companies, or projects is purely coincidental.
> - **AI-generated.** These repositories were generated with AI assistance with deliberately varying degrees of complexity and slop to reflect messy real-world repos.
> - **Free to use and improve.** Others are welcome to point their open-source tools at these repos for testing, or open issues/PRs suggesting improvements to the test cases.
> - **License:** Dual-licensed under **MIT OR Apache-2.0** at your option.

## Demo Repositories

| Repository | Theme | Intentional Slop | What It Stress-Tests |
| --- | --- | --- | --- |
| [`git-bucket-demo-repo-1`](https://github.com/experimental-testing-repos/git-bucket-demo-repo-1) | Orbit Weather CLI (Python) | Low | High fanout, 8 clean PRs, 2 mini-stacks (3-deep and 2-deep), 1 draft PR |
| [`git-bucket-demo-repo-2`](https://github.com/experimental-testing-repos/git-bucket-demo-repo-2) | Bistro Menu API (TypeScript) | Medium | Multi-PR conflict clusters, reverts, stacked dependents on conflicting roots |
| [`git-bucket-demo-repo-3`](https://github.com/experimental-testing-repos/git-bucket-demo-repo-3) | Pebble Ledger (Python) | Medium-High | Zero Git merge conflicts, solo-broken PR, and interacting pair that only fails tests when combined (bisect torture) |
| [`git-bucket-demo-repo-4`](https://github.com/experimental-testing-repos/git-bucket-demo-repo-4) | Lantern SSG (Go/HTML/CSS) | High | Rename-vs-edit, delete-vs-edit, binary blobs, overlapping version/changelog bumps |
| [`git-bucket-demo-repo-5`](https://github.com/experimental-testing-repos/git-bucket-demo-repo-5) | Compass Task Runner (Monorepo) | Maximum | 20 open PRs, stale bases branched from older tags, branching 4-PR stack, conflict clusters, nested branch names |
