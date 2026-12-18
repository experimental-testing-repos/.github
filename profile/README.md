# Experimental Testing Repos

This organization hosts **live, intentionally messy GitHub repositories** for experimenting with and pressure-testing open-source developer tools that need realistic, complex Git and GitHub data (open pull requests, stacked branches, merge conflict clusters, renames, stale bases, force-pushed branches, and semantic test failures).

> **Notice:**
> - **For testing open-source tools only — NOT for production use.** Use at your own risk.
> - **100% fictional.** All project names, code, commit histories, and pull requests are completely fictional. Any resemblance to real persons, companies, or projects is purely coincidental.
> - **AI-generated.** These repositories were generated with AI assistance with deliberately varying degrees of complexity and slop to reflect messy real-world repos.
> - **Community welcome.** Others are free to use these repositories for testing their own tools or suggest changes to improve the test cases.
> - **License:** Dual-licensed under **MIT OR Apache-2.0** at your option.

## Experimental Testing Repositories

| Repository | Theme | Intentional Slop | Open PRs | What It Stress-Tests |
| --- | --- | --- | --- | --- |
| [`git-bucket-test-repo-1`](https://github.com/experimental-testing-repos/git-bucket-test-repo-1) | Orbit Weather CLI (Python) | Low | 14 | Clean fanout, 2 native `gh stack` stacks (3-deep and 2-deep), 1 draft PR |
| [`git-bucket-test-repo-2`](https://github.com/experimental-testing-repos/git-bucket-test-repo-2) | Bistro Menu API (TypeScript) | Medium | 12 | Multi-PR conflict clusters, reverts, stacked dependents on conflicting roots |
| [`git-bucket-test-repo-3`](https://github.com/experimental-testing-repos/git-bucket-test-repo-3) | Pebble Ledger (Python) | Medium-High | 12 | Zero Git merge conflicts, solo-broken PR, and interacting pair that only fails tests when combined (bisect torture) |
| [`git-bucket-test-repo-4`](https://github.com/experimental-testing-repos/git-bucket-test-repo-4) | Lantern SSG (Go/HTML/CSS) | High | 12 | Rename-vs-edit, delete-vs-edit, binary blobs, overlapping version/changelog bumps |
| [`git-bucket-test-repo-5`](https://github.com/experimental-testing-repos/git-bucket-test-repo-5) | Compass Task Runner (Monorepo) | Very High | 20 | Stale bases from older tags, branching stack, conflict clusters, nested slash/dot branch names |
| [`git-bucket-test-repo-6`](https://github.com/experimental-testing-repos/git-bucket-test-repo-6) | Aether Runtime (Monorepo) | Maximum | 141 | 93-commit history, 16 native `gh stack` stacks (up to 6 PRs deep, including conflict-rooted stacks), 25 ancient stale PRs, 5-way/4-way conflict clusters, binary conflicts, and 5 force-pushed PR branches |
