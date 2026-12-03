# BioEmu2

Source reviewed December 2, 2026. BioEmu2 is Microsoft's approximately
500-million-parameter all-atom diffusion model for structure prediction,
equilibrium ensemble sampling, and time-lagged propagation. It supports
systems containing multiple protein chains, nucleic acids, ligands, and other
chemical components. [Model card](https://github.com/microsoft/bioemu2/blob/8d4a2b7238716a94543ceaf411dfe32f99c1ae7c/MODEL_CARD.md).

## Setup

- **Published package.** PyPI `bioemu2` 0.1.0rc0 corresponds to the
  `v0.1.0rc0` source tag at `0d58383`. On the CUDA 13 route, install with
  `python -m pip install "bioemu2[cuda]==0.1.0rc0"`.
  [PyPI metadata](https://pypi.org/project/bioemu2/0.1.0rc0/),
  [release](https://github.com/microsoft/bioemu2/releases/tag/v0.1.0rc0).
- **Current source.** The reviewed checkout `8d4a2b7` includes post-tag fixes
  for polymer identities in mmCIF imports, SMILES protonation and formal
  charges, numerical stability of steering, and reuse of cached CCD data.
  Generated CIF files record model-input charges. Use this checkout when
  those fixes matter, and record the model bundle revision independently.
  [Source setup](https://github.com/microsoft/bioemu2/tree/8d4a2b7238716a94543ceaf411dfe32f99c1ae7c#installation),
  [post-tag fixes](https://github.com/microsoft/bioemu2/pull/16),
  [model bundle `dd4b0c1`](https://huggingface.co/microsoft/bioemu2/tree/dd4b0c1b69984b68edcb6200a544213be4d75242).

Upstream documents Linux with NVIDIA GPUs and Python 3.12–3.14, with
benchmarks run on Python 3.12. Use the `cuda` extra for the CUDA 13 route
(compute capability 7.5 or newer). The guide provides a CUDA 12.6 route for
Volta and reports testing T4 with the same route. Context-parallel sampling
requires at least four GPUs. Check the CLI with `bioemu2 --help`.
[System and installation requirements](https://github.com/microsoft/bioemu2/tree/8d4a2b7238716a94543ceaf411dfe32f99c1ae7c#system-requirements).

## Operations And Outputs

The CLI exposes `predict-structure`, `sample-equilibrium`, and `propagate`.
The Python API provides `System`, `EmuSession`, functional sampling and
propagation calls, physicality checks, and frame writers.

Typical outputs include:

- a topology mmCIF
- sampled coordinates or trajectory frames
- per-frame physicality status

Keep equilibrium frames as independent samples. For propagation, record the
requested lag and the starting frame for each step. Keep every frame joined to
its physicality status.

Record molecular composition, modifications, explicit bonds, contacts, residue
numbering, chain mapping, and the exact MSA. A public ColabFold request may be
made on an MSA cache miss; provide a hashed local alignment when the alignment
identity or data destination must be controlled.

Keep source and model revisions, seed, sampler, precision, and input and output
hashes. The README lists end-to-end tests on several GPU families. The model
card reports an 80 GB A100 as its smallest tested device. Measure memory for
the selected system and settings.

## Terms And Interpretation

The source and model card state MIT terms. Preserve the third-party notices
and review dependency terms.
[Source license](https://github.com/microsoft/bioemu2/blob/8d4a2b7238716a94543ceaf411dfe32f99c1ae7c/LICENSE),
[third-party notices](https://github.com/microsoft/bioemu2/blob/8d4a2b7238716a94543ceaf411dfe32f99c1ae7c/NOTICES.md).

The model card describes ensemble frequencies as uncalibrated and excludes
quantitative affinity and absolute free energy. Check fold and interface
geometry against appropriate references, and assess ligand and nucleic-acid
geometry separately from protein physicality.
