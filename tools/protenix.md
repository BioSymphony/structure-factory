# Protenix

## Purpose

Use Protenix for biomolecular complex prediction and confidence scoring.
Protenix-v2 is the exact Protenix variant in the published binder-study score
stack.

## Public Status

Reviewed December 2, 2026. The upstream v2 release notice describes the v2
checkpoint as proprietary and restricts its transfer. The same README's
general License section describes the code and model parameters as Apache-2.0.
Resolve the exact checkpoint's terms before acquiring, running, hosting, or
redistributing v2 weights. The registry and public adapter record use
`protenix_v2_weight_terms_review`.
[Protenix README](https://github.com/bytedance/Protenix/blob/85767b811c40ed46e73a9b39519cf6bfca8701ba/README.md),
[BioIR checkpoint documentation](https://github.com/NVIDIA-BioNeMo/BioNeMo-Inference-Runtime/blob/a7ab1d6455c2776a6f0f790da798555ac5d80bdb/docs/ref/model-weights.md)

The public adapter also applies this review gate to an unqualified Protenix
selection until its checkpoint identity is resolved. A v1 route needs its own
explicit model and terms record. For each model, record the source revision,
parameter hash, MSA route and GPU.

## Routes

- Use the [BioIR](bioir.md) 0.2.2 `build_processor` route for supported
  Protenix-v2 structure prediction with the authorized local checkpoint. Call BioIR from Python directly or
  configure a binder-executor adapter for that operation.
- Use native Protenix for v1, training-free guidance, the v2.0.0 recycled-pair
  Monte Carlo dropout behavior, or native sample retention. Run its CLI in a
  reviewed local or hosted GPU runtime.
- Use `protenix-v2` for an exact published-stack arm. Record another model name
  as a deliberate variant or swap.

The native command shape is `protenix pred -i <input.json> -o <output> -n
protenix-v2`. Check the installed version's help before execution because the
package and model catalog can change.

## Inputs And Outputs

Record the input assembly, chain and entity types, template policy, MSA route,
model identity, seed set, and source revision. Preserve predicted structures,
confidence JSON, PAE data when available, logs, output counts, and hashes.

Use ipSAE and scDockQ as separate interface-scoring operations. Do not merge a
Protenix confidence field and a derived interface score under one metric name.

## References

- Upstream repository: https://github.com/bytedance/Protenix
- Public workflow identity:
  [`published-binder-comparison-workflow.json`](../references/published-binder-comparison-workflow.json)
