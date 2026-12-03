# Mol-1

Source reviewed December 2, 2026. Mol-1 predicts all-atom biomolecular
complexes with a Protenix-derived diffusion model.

## Setup

Install the source checkout for the model you want. Both branches report
the distribution as `molence` 1.0.0, use Python 3.12 or 3.13, and expose the
`mol` CLI. Use separate environments and record the source commit and
checkpoint hash for each run.

| Model | Source | Command | Checkpoint |
| --- | --- | --- | --- |
| Base | [`main` at `e6e6486`](https://github.com/molence/Mol-1/tree/e6e64866ee89640a91cef7ee777a85f1d8be03bb) | `mol pred` | `mol-1-base.pt` (2.394 GB) |
| Constraint | [`constraint` at `9e85ad1`](https://github.com/molence/Mol-1/tree/9e85ad16b3d7031dd92c34d99f895ee65547038b) | `mol cpred` | `mol-1-constraint.pt` (2.311 GB) |

The upstream setup guides cover CUDA 13, CUDA 12, CPU, and reference-cache
preparation. Verify the environment with `mol doctor` and check the selected
subcommand's `--help`.
[Base installation](https://github.com/molence/Mol-1/blob/e6e64866ee89640a91cef7ee777a85f1d8be03bb/docs/installation.md),
[constraint installation](https://github.com/molence/Mol-1/blob/9e85ad16b3d7031dd92c34d99f895ee65547038b/docs/installation.md).

## Input And Output Contract

Input JSON lists jobs containing protein, DNA, RNA, ligand, or ion entries, with
optional covalent bonds and residue modifications. `mol cpred` accepts
optional SITE, CONTACT, and EXCLUSION conditioning. Measure constraint
satisfaction in the returned coordinates.
[Constraint documentation](https://github.com/molence/Mol-1/blob/9e85ad16b3d7031dd92c34d99f895ee65547038b/docs/constraint_semantics.md).

Outputs contain CIF structures and per-sample confidence JSON.
`--need_atom_confidence true` retains full data, including token-indexed PAE.
Preserve token, atom, and chain mappings. Summary `plddt` uses a 0–100 scale
and `chain_plddt` uses 0–1. By default, jobs with missing protein MSAs use the
public ColabFold service and template search is off.
[Output reference](https://github.com/molence/Mol-1/blob/e6e64866ee89640a91cef7ee777a85f1d8be03bb/docs/output_format.md),
[alignment and template reference](https://github.com/molence/Mol-1/blob/e6e64866ee89640a91cef7ee777a85f1d8be03bb/docs/msa_template_pipeline.md).

## Terms And Limits

Apache-2.0 covers the source. A GitHub issue reply describes the weights as
Apache-2.0, with the reply's project authority unverified. Confirm the terms
for the selected checkpoint and reference data separately.
[Source license](https://github.com/molence/Mol-1/blob/9e85ad16b3d7031dd92c34d99f895ee65547038b/LICENSE),
[weights discussion](https://github.com/molence/Mol-1/issues/5#issuecomment-6574928682).
