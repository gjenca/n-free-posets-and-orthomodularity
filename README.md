# N-free posets and orthomodularity — Lean 4 formalization

This repository contains the machine-checked proofs accompanying the paper:

> **[Paper title]**  
> [Author(s)]  
> [Journal / Conference, Year]

All proofs are in [`Basic.lean`](Basic.lean).

## Main result

The main theorem (`compatible_iff_no_weakN_no_X`) states that for a finite poset *P*,
the incomparability orthoset of *P* is compatible if and only if *P* contains
no weak N and no X (as defined in the paper).

## Checking the proofs

The proofs are written in [Lean 4](https://lean-lang.org) and depend on
[Mathlib](https://leanprover-community.github.io/mathlib4_docs/).

### Prerequisites

Install **elan**, the Lean version manager:

```bash
curl https://elan.lean-lang.org/elan-init.sh -sSf | sh
```

elan will automatically install the correct Lean version (specified in
`lean-toolchain`) when you first run a `lake` command in this directory.

### Verifying the proofs

```bash
git clone <repository-url>
cd n-free-posets-and-orthomodularity

# Download pre-built Mathlib binaries (avoids compiling Mathlib from source)
lake exe cache get

# Build the project — all proofs in Basic.lean are checked
lake build
```

A successful run of `lake build` with exit code 0 means every proof in
`Basic.lean` has been verified by the Lean kernel.
