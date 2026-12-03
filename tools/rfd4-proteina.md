# RFD4-Proteina

Source reviewed December 2, 2026. RFD4-Proteina is a Baker Lab and NVIDIA
flow-matching model for joint biomolecular sequence and structure design. It
supports de novo generation, motif and binding-site conditioning, partial
diffusion, inverse folding, metric guidance, and reward-guided search.

## Input And Operation Contract

RFD4-Proteina accepts annotated mmCIF or YAML design specifications. Depending
on the operation, the input may describe fixed motifs, target chains, hotspots,
expandable regions, residue identities, burial, hydrogen bonds, or other
conditioning. The Python API can build the same annotations directly on an
AtomWorks `AtomArray`.

Record these details with each run.

- input structure and annotation hashes
- source, model, autoencoder, package, and backend identities
- generation mode, seed, initial noise, replicate count, and precision
- every condition and fixed/generated atom or residue mapping
- generated sequence and coordinates, metric tables, refold outputs, failures,
  and artifact hashes.

Measure how well outputs satisfy each condition. Check fixed regions, chain
and residue mappings, structural completeness, and clashes. Compare the
outputs with independent refolds and controls.

## Setup And Backends

The installation guide recommends Linux x86_64, Python 3.12, and an NVIDIA GPU.
It covers CUDA 13 and CUDA 12, plus container and CPU routes.
[Upstream installation guide](https://rfd4-proteina.org/latest/installation.html).

- **PyPI.** Published `rfd4-proteina` 0.0.3 requires Python 3.12
  (`>=3.12,<3.13`). Match the `all-cuda13` or `all-cuda12` extra to the
  environment. [PyPI metadata](https://pypi.org/project/rfd4-proteina/0.0.3/).
- **Source checkout.** The latest tag is `v0.0.3` at `bc004fe`. The newer
  reviewed checkout `db115af` reports the same package version and declares
  Python 3.12–3.14 (`>=3.12,<3.15`). In the RFD4 checkout, the
  [Makefile](https://github.com/RosettaCommons/RFD4-Proteina/blob/db115afc6ebd9e00157e22151dda3dea94b8f183/Makefile)
  provides the `setup` target for CUDA 13. Match the flow model, autoencoder,
  and configuration from the official bundle at `5ec66c3` to the selected
  source. [Source tags](https://github.com/RosettaCommons/RFD4-Proteina/tags),
  [checkout metadata](https://github.com/RosettaCommons/RFD4-Proteina/blob/db115afc6ebd9e00157e22151dda3dea94b8f183/pyproject.toml),
  [model bundle](https://huggingface.co/nvidia/RFD4-Proteina/tree/5ec66c399bf0b48727ab24e6b298dcf33864fa07).

Check the installed entry points with `rfd4-generate --help` and
`rfd4-evaluate --help`. The generation CLI defaults to
`inference_backend=native`. Use that backend with this checkout. The CUDA 13
extra at `db115af` allows BioIR 0.2.2, whose sampling API is incompatible
with this checkout's bridge. BioIR 0.2.1 retains the API expected by the
bridge. Use a separate compatibility check for the selected checkpoint and
operation if testing that backend.
[RFD4 backend guide](https://github.com/RosettaCommons/RFD4-Proteina/blob/db115afc6ebd9e00157e22151dda3dea94b8f183/docs/how-to/advanced/backends.md),
[RFD4 bridge](https://github.com/RosettaCommons/RFD4-Proteina/blob/db115afc6ebd9e00157e22151dda3dea94b8f183/src/rfproteina/nn/bioir_full.py#L65),
[BioIR 0.2.2 release notes](https://docs.nvidia.com/bionemo/inference-runtime/release-notes/0.2.2).

## Terms And Interpretation

The source and official model card state BSD-3-Clause terms. Retain notices and
review any optional refolding model, dataset, hosted service, or dependency
under its own terms.
[Source license](https://github.com/RosettaCommons/RFD4-Proteina/blob/db115afc6ebd9e00157e22151dda3dea94b8f183/LICENSE),
[model card](https://huggingface.co/nvidia/RFD4-Proteina/tree/5ec66c399bf0b48727ab24e6b298dcf33864fa07).

Generated structures and scores support computational candidate review.
