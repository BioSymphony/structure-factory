# BioNeMo Inference Runtime

## Purpose

Use NVIDIA BioNeMo Inference Runtime (BioIR) to accelerate supported structure
prediction and RFProteína inference. Record the scientific model, checkpoint,
inputs, sampling settings, and output contract separately from the runtime.

## Release Support

Reviewed December 2, 2026. BioIR 0.2.2 is the latest stable wheel. Select it
for the supported operations below. Your agent can install the wheel and call
the Python API directly. To launch BioIR through the binder executor, supply an
adapter for the selected model and operation. Pin the wheel or source commit.
[PyPI release](https://pypi.org/project/bionemo-ir/0.2.2/),
[release notes](https://github.com/NVIDIA-BioNeMo/BioNeMo-Inference-Runtime/releases/tag/v0.2.2)

| Operation | BioIR 0.2.2 support |
| --- | --- |
| AlphaFold2 and OpenFold2 structure prediction | Complete `build_processor` pipeline for the listed model keys |
| Boltz-1, Boltz-2, and OpenFold3 structure prediction | Complete `build_processor` pipeline, including supported ligand structures |
| Protenix-v2 structure prediction | Complete `build_processor` pipeline with a locally supplied v2 checkpoint |
| Boltz-2 ligand affinity | Model module only. Use native Boltz for its complete stable affinity workflow. |
| RFProteína design inference | Numerical engine for compatible host applications. See the host compatibility details below. |

[Stable support matrix](https://github.com/NVIDIA-BioNeMo/BioNeMo-Inference-Runtime/blob/a7ab1d6455c2776a6f0f790da798555ac5d80bdb/docs/ref/support-matrix.md),
[checkpoint sources](https://github.com/NVIDIA-BioNeMo/BioNeMo-Inference-Runtime/blob/a7ab1d6455c2776a6f0f790da798555ac5d80bdb/docs/ref/model-weights.md)

The reviewed upstream `main` snapshot adds an experimental workflow for
Boltz-2 affinity in `ScoringRegistry`. It is a separate scoring route with its
own workflow and adapter qualification.
[Upstream scoring workflow](https://github.com/NVIDIA-BioNeMo/BioNeMo-Inference-Runtime/blob/a5ed897f7a7cc9ed27b4cadada8c97af469fc302/docs/ref/workflows.md#scoring)

For Slurm phase orchestration around supported backends, use the
[BioNeMo Structure Prediction Pipeline card](https://github.com/BioSymphony/structure-factory/blob/main/tools/bionemo-structure-prediction-pipeline.md).
Its phase receipts and benchmark validation complement the model-specific
runtime checks described here.

## Selection Rules

- Preserve the requested scientific model and checkpoint when changing the
  runtime.
- Preserve sequence, chain, ligand, MSA, template, seed, recycle, sampling,
  and output settings.
- Record the confidence scale before applying a gate or comparing predictors.
- Keep preprocessing, model execution, postprocessing, scoring, and total
  elapsed time separate.
- Use a matched baseline when making correctness or speed claims.

## Runtime Requirements

### Protenix-v2

The stable structure pipeline expects an authorized local checkpoint supplied
via `PROTENIX_V2_CKPT` or the documented checkpoint directory. Record its hash,
MSA and template inputs, and the ranking and sample retention policy. The
postprocessor requires `return_full_data=True`, and the standard writer keeps
the highest-ranking sample. Use the native Protenix route when the operation
requires v2.0.0's recycled-pair Monte Carlo dropout, training-free guidance,
or its native output layout and sample retention.
[Stable Python API](https://github.com/NVIDIA-BioNeMo/BioNeMo-Inference-Runtime/blob/a7ab1d6455c2776a6f0f790da798555ac5d80bdb/docs/ref/api.md#protenix),
[native v2.0.0 release](https://github.com/bytedance/Protenix/releases/tag/v2.0.0)

### RFD4-Proteina Host Compatibility

BioIR 0.2.2 provides the RFProteína encoder, velocity network, integrator, and
decoder. A compatible host application supplies the design workflow and
handles inputs, scoring, and output. The RFD4-Proteina host at `db115af`
uses the earlier sampling API that BioIR 0.2.2 removed. BioIR 0.2.1 has the
API expected by that host. Qualify the exact checkpoint and operation before
selecting that pairing, and use native RFD4 for a stable route with the current
host when no qualified pairing is available.
[BioIR 0.2.2 API changes](https://github.com/NVIDIA-BioNeMo/BioNeMo-Inference-Runtime/releases/tag/v0.2.2#breaking-changes),
[RFD4 host bridge](https://github.com/RosettaCommons/RFD4-Proteina/blob/db115afc6ebd9e00157e22151dda3dea94b8f183/src/rfproteina/nn/bioir_full.py#L61),
[BioIR 0.2.1 model API](https://github.com/NVIDIA-BioNeMo/BioNeMo-Inference-Runtime/blob/dc63a0990eefdf10f779d51b034c3ba6473bd6fd/bionemo_ir/models/rfproteina/modeling.py)

Use native RFD4 for training-time validation, guidance, trajectory export,
runtime LoRA adapters, or search settings outside the BioIR bridge's accepted
subset. Keep downstream refolding and evaluation bound to their own
operations. Compare matched design distributions when evaluating a backend
change because the sampling trajectories can differ.
[RFD4 backend documentation](https://github.com/RosettaCommons/RFD4-Proteina/blob/db115afc6ebd9e00157e22151dda3dea94b8f183/docs/how-to/advanced/backends.md)

### OpenFold3 Seed Delivery

In BioIR 0.2.2, the resolved request `random_seed` seeds preprocessing and
defaults the model sampling seed. An explicit non-null `sampling_seed` in
`runtime_args` overrides the seed for diffusion and MSA subsampling at model
execution. Record the resolved values delivered to both stages.
[Stable Python API](https://github.com/NVIDIA-BioNeMo/BioNeMo-Inference-Runtime/blob/a7ab1d6455c2776a6f0f790da798555ac5d80bdb/docs/ref/api.md#runtime-args)

An adapter qualification test should inspect the arguments delivered to both
native calls and confirm that OpenFold3-only arguments remain confined to that
route. A runtime comparison also needs parsed prediction outputs for repeated
and changed seeds; mocked argument checks establish forwarding only.

### Environment

The stable wheel requires Linux x86_64 or aarch64 with glibc 2.34 or newer,
CPython 3.12–3.14, an upstream-supported NVIDIA GPU, and driver 580 or newer.
Use the release support matrix to distinguish hardware compatibility from
NVIDIA's release qualification. Verify checkpoint loading, prediction, and
output conversion for the specific model and adapter.
[Installation requirements](https://github.com/NVIDIA-BioNeMo/BioNeMo-Inference-Runtime/blob/a7ab1d6455c2776a6f0f790da798555ac5d80bdb/docs/install.md)

## Expected Evidence

- runtime and package manifest
- exact scientific model and checkpoint identity
- input and asset hashes
- parseable structure output
- complete confidence sidecars with a declared scale
- chain, residue, and atom accounting
- stage timing and peak-memory record
- adapter receipt and artifact hashes
- matched comparison notes when replacing another implementation

## License And Data Gates

BioIR code is Apache-2.0, with third-party notices and separately governed
runtime components. Selected checkpoints retain their own terms. Review the
exact image, dependencies, and checkpoint before redistribution or execution.
Keep weights, generated structures, private inputs, service credentials, and
provider records outside public git.

## Primary Sources

- [Upstream repository](https://github.com/NVIDIA-BioNeMo/BioNeMo-Inference-Runtime)
- [Upstream source snapshot reviewed for experimental workflows](https://github.com/NVIDIA-BioNeMo/BioNeMo-Inference-Runtime/tree/a5ed897f7a7cc9ed27b4cadada8c97af469fc302)

## Result Boundary

Runtime substitution can support a validated implementation-equivalence or
performance claim only after a matched comparison. Predicted structures remain
computational evidence and do not establish binding, function, affinity,
safety, or therapeutic value.
