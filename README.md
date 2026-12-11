# hedgehog-core-permaweb-os-app

A [Hedgehog](https://github.com/skyf0xx/hedgehog) core for building
permaweb apps: static front ends on Arweave, and `lua@5.3a` processes on
arweave.net as their back ends.

```bash
npx @skyf0xx/hedgehog init --permaweb-os-app
```

## What it does

- Builds one of three shapes: a front end only, a process only, or both.
- Generates each feature from a kind (`records`, `game`, `page`,
  `local`, `process`) and checks each layer: Lua lint and simulator tests
  that model the node's rules, page weight, CSP and hosting rules.
- Runs the whole app locally against a devnode that serves arweave.net's
  HTTP paths, with dev identities and adjustable chain speed.
- Deploys when you ask, signed with the Gleam wallet, and prints the
  links to test.

## Layout

| Path | Contents |
|---|---|
| `hedgehog-core.yaml` | The package manifest |
| `CLAUDE.core.md` | This core's section of a project's `CLAUDE.md` |
| `agents/` | `permaweb-eng` |
| `skills/` | Loop, bootstrap, process, front end, deploy, update |
| `workspace/` | The workspace a project starts from, with `core.yaml` |

## License

MIT
