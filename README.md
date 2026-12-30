# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets, so the rules of the repositories that extend them don't drift apart.

| Preset                             | Reference                                       | For                                                                                                                                                                                                    |
| ---------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`default.json`](default.json)     | `github>cosa-systems/renovate-config`           | every repository: recommended config, semantic commits, Dependency Dashboard, Europe/Berlin, `dependencies` label, digest pinning, no PR limits, majors as solo PRs, npm releases only once 3 days old |
| [`sveltekit.json`](sveltekit.json) | `github>cosa-systems/renovate-config:sveltekit` | SvelteKit sites: npm constraint, lock file maintenance at any time (3-day cutoff), dev-dependency / toolchain / ESLint groups, TypeScript hold, npm 12 only once a fixed release exists                |

A repository's `renovate.json` extends the presets and keeps only what is specific to it:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>cosa-systems/renovate-config",
    "github>cosa-systems/renovate-config:sveltekit"
  ]
}
```

Rules from the presets come first, the repository's own `packageRules` after them, so a repository rule can still override a preset rule for the same packages.

Changes here reach every repository on its next Renovate run. Keep every rule's `description` explaining why it exists, and check a change with:

```sh
podman run --rm -v "$PWD:/w:ro,z" -w /w --entrypoint renovate-config-validator ghcr.io/renovatebot/renovate:45 default.json sveltekit.json
```

The repository is public, so the Renovate runs of every organisation can read it.
