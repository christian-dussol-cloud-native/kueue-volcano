# AGENTS.md

Instructions for coding agents, and for humans, working in this repository.

## What this repository is

The companion repository of CNCF Project Focus episode #9: Kueue and Volcano. The episode relies on the official quick starts (Kueue Quick Start on kueue.sigs.k8s.io, Volcano Quick Start on volcano.sh), so this repository holds no lab of its own yet: the README and the episode carousel.

## Layout

- `README.md`: what the episode covers and where the labs are.
- `carousel/cncf-project-focus-09-kueue-volcano.pdf`: the episode carousel.

If an own lab is added later, follow the lab template (`christian-dussol-cloud-native/lab-template`): `labs/NN-<name>/` with a header, `manifests/`, `scripts/`, a `Makefile` and `VERIFIED.md`.

## Rules

- This repository is published and linked from [christiandussol.dev](https://www.christiandussol.dev) and the knowledge hub. Never move or rename a file without updating them in the same batch.
- Every output shown in a README comes from a real run. Never invent, shorten or "clean up" an output.
- File names: lowercase kebab-case, no spaces, no `#`.
- Documentation in English. No em dashes.
- Every change goes through a pull request; `main` is protected.
- The state at publication is tagged `published-ep09`.

## Licenses

Code: Apache-2.0 (`LICENSE`). Content: CC BY-SA 4.0 (`LICENSE-content`).
