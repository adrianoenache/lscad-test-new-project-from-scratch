# lscad-test-new-project-from-scratch

Project scaffolded with the
[learn-supply-chain-attack-defence](https://github.com/adrianoenache/learn-supply-chain-attack-defence)
toolkit.

## Setup

```bash
npm run defence:bootstrap   # first install through the defence gates
npm run prepare             # wire the git hooks
```

## Defence commands

- `npm run defence:add -- <pkg>@<version>` — add a dependency through the
  age, signature, vulnerability, and license gates.
- `npm test` / `npm run lint` — adopted suite and Biome checks.
- `npm run defence:trust-report` — dependency trust overview.
