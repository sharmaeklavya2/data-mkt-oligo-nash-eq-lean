# Equilibrium Pricing in Oligopolistic Data Markets

Lean formalization of Theorem 1 (1.363-approximate Nash equilibrium may not exist for linear pricing)
from the paper "Equilibrium Pricing in Oligopolistic Data Markets"
([arXiv:2608.14018](https://arxiv.org/abs/2608.14018)).

The three main results are listed in `DataMktOligo.lean`.

## Project Structure

The lean files are split into 3 sub-directories:

* `DataMktOligo/LinDataMkt`: formally defines data markets and the pricing game.
* `DataMktOligo/NashInapprox`: states the main theorem and reduces it to an optimization problem.
* `DataMktOligo/MuOpt`: solves the optimization problem.

## Local Setup

Install [`elan`](https://github.com/leanprover/elan). Then in this directory:

```bash
lake exe cache get   # download pre-built Mathlib .olean files
lake build           # build all targets
```

## VS Code with Docker Dev-container

One can open this repository in a VS code devcontainer.
See <https://code.visualstudio.com/docs/devcontainers/containers> for details.
The container is specified in the `.devcontainer` directory.
This setup runs Lean 4 and Claude Code in a docker container.

## AI Use

The proofs have been written using [Claude Code](https://code.claude.com) (Opus 4.8 and 5).
Claude Code was given the proof in LaTeX and some guidance on proof-writing in Lean+Mathlib (see CLAUDE.md).
I (Eklavya Sharma) have carefully reviewed the definitions and theorem statements, and I think
they accurately represent what the paper ([arXiv:2608.14018](https://arxiv.org/abs/2608.14018)) claims.
