# unauth

Someone asked our n8n decoy for `.claude` files. We published the list.

**The list:** [unauth.dev/loot](https://unauth.dev/loot). 102 GET paths, one
session, 10 August 2026. What they asked for, not what they stole.

**CI:** [`unauthdev/aicheck-scan`](https://github.com/unauthdev/aicheck-scan)
fails the build if `.claude` / `.codex` / `.qwen` land in git. No network.

```yaml
- uses: actions/checkout@v4
- uses: unauthdev/aicheck-scan@v2
```

Site: [unauth.dev](https://unauth.dev)
