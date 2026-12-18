# Constant-Depth Circuit Bounds Beyond the Håstad Exponent, and Superlinear Bounds for QBF Proofs and Explicit Codes

**Work in progress.** This repository holds the drafts, notes, and checks written so far. It is not a finished paper, and nothing here has been refereed or independently verified.

Jason Gray.

## What the drafts claim

Depth shows that an explicit polynomial-time predicate on two n-bit inputs needs exp(Omega((n log n / log log n)^(1/(D-1)))) gates at every fixed depth D at least 3, with Cubic, Ccubic and Quartic as companions. QBF gives an explicit bounded-occurrence 3-CNF family that forces a superlinear number of distinct gates in circuit proofs with universal reduction. Codes gives two explicit codes identical across every cut, one testable in linear size and one needing a superlinear number of gates. Ambiguity and Cycle treat unambiguous verifiers.

## Status

- A light reading found no error. This is not a verification.
- The drafts use two outside inputs: OpenAI's signed restriction lemma (circuit depth) and its tensor-volume theorem for distinctness (QBF and codes).
- No outside literature search has been made. There is no Lean.

## Still to do

- Search the outside literature.
- A full reading.
- Write the paper.
- Lean formalization.

## What is here

- `drafts/`: 16 files
