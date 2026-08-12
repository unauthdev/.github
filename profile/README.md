# unauth

We publish the paths attackers request when they loot coding-agent
credentials, and we name the internet doors those paths walk through.

**Proof:** [unauth.dev/loot](https://unauth.dev/loot). 102 GET paths, one
session, 10 August 2026. The list is the request set, not files stolen.

**CI gate:** [`unauthdev/aicheck-scan`](https://github.com/unauthdev/aicheck-scan)
fails the build if `.claude` / `.codex` / `.qwen` land in git. No network.

```yaml
- uses: actions/checkout@v4
- uses: unauthdev/aicheck-scan@v2
```

Site: [unauth.dev](https://unauth.dev)
