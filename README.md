# hedgehog-core-permaweb-os-app

A [Hedgehog](https://github.com/skyf0xx/hedgehog) core for building
permaweb apps: static front ends on Arweave, and `lua@5.3a` processes on
arweave.net as their back ends.

```bash
npx @skyf0xx/hedgehog init --permaweb-os-app
```

## What it does

- Builds one of three shapes: a front end only, a process only, or both.
- Runs the whole app locally against a devnode that serves arweave.net's
  HTTP paths.
- Deploys on approval and signed with the Gleam wallet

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
