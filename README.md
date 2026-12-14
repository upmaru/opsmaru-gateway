# Opsmaru Gateway

A proposed Elixir library for products that authenticate callers and route their requests to [ExOS](https://github.com/upmaru/exos). The package name is `:opsmaru_gateway` and the module namespace is `Opsmaru.Gateway`.

The first goal is a shared path for catalog search, one signed read and recovery of its receipt. Each product owns its client sessions, keys and transport. ExOS decides whether the operation can run.

## Project status

Planning only. Follow [open proposals](https://github.com/upmaru/opsmaru-gateway/pulls) and [active changes](openspec/changes). There is no installable release yet.

## Working with OpenSpec

Start a `feature/*` branch from `develop`. With Node.js and OpenSpec installed at the versions in [mise.toml](mise.toml), run

```sh
openspec list
openspec validate --all --strict --no-interactive
```

Keep proposals separate from implementation. Include a proposal, design, capability deltas and a numbered task list. Open pull requests against `develop`.
