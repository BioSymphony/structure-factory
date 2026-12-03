# Tool Cards

Use a card to find the upstream installation guide, supported operations, example inputs, and expected outputs. Your agent can install a released tool in your environment and call its native CLI or Python API. For a hosted tool, use the service interface described on its card.

Public docs link to the upstream software and checkpoint terms. Runtime use needs current primary-source review for the selected version, hardware and operation. License-gated tools may require the user to obtain model access before the agent can complete setup.

To run a tool through the Structure Factory binder executor, list records with `bsf binder-lane adapters --workspace .`. Inspect [the registry](../references/binder-execution-adapters.json) for exact commands, variants, and supported routes. A `ready` record supplies a command binding for an installed tool. For a selection marked `adapter_required`, your agent supplies the binding and dry-runs it with the installed executable. The [adapter guide](../docs/binder-lane-round.md#run-tools-through-adapters) gives the commands and bindings format.

Browse [software and model records](../references/software-registry.yaml), [additional methods](../docs/tool-and-skill-radar.md), [confidence outputs](../docs/confidence-sidecars.md), and [scoring conventions](../docs/scoring-invariants.md).

## Cards

### Backbone And Peptide Design

- [Published binder cohort](published-binder-cohort.md). Exact Anthropic-study identities, replay-versus-swap semantics, and runtime binding rules.
- [RFdiffusion3](rfdiffusion3.md). Atom-level diffusion for binder backbones, miniproteins, and biomolecular interfaces.
- [RFpeptides](rfpeptides.md). Cyclic and constrained peptide design in the RFdiffusion family.
- [BindCraft](bindcraft.md). Integrated binder-design pipeline behind PyRosetta, AF2-weight, dependency, and use-context gates.
- [BindCraft2](bindcraft2.md). AF2/ProteinMPNN design for proteins, peptides, scaffolded antibodies, and multistate objectives; includes GPU controls and hosting-license terms.
- [FreeBindCraft](freebindcraft.md). BindCraft-family generation without a required PyRosetta step.
- [GuideFlip](guideflip.md). AlphaFold-guided sequence and structure co-design for flexible or disordered targets, with an ADFlip prior and separate validation stages.
- [BoltzGen](boltzgen.md). Boltz-family binder generation lane for canaries and method comparison.
- [PXDesign](pxdesign.md). Target-conditioned binder backbone generation with explicit sequence-design handoff.
- [Proteina-Complexa](proteina-complexa.md). Protein-, ligand-, and motif-binder co-design for predefined or custom targets.
- [RFD4-Proteina](rfd4-proteina.md). Joint sequence-structure design with annotated conditioning, partial diffusion, metric guidance, and reward-guided search.
- [HelixDiff](helixdiff.md). Short helical peptide design conditioned on target hotspots.
- [PepGLAD](pepglad.md). Full-atom peptide sequence-structure co-design.
- [EvoBind](evobind.md). Sequence-centered peptide optimization for ranked candidate sets.
- [Genie3 peptides and miniproteins](genie3-peptides.md). Length-aware peptide and miniprotein generation.
- [Baker miniprotein-GPCR pipeline](baker-miniprotein-gpcr.md). Motif-directed RFdiffusion + ProteinMPNN + AF2 recipe for Class B GPCR ECD binders. A methods bundle, not a forked tool.

For browser inference with LocalFold, confidence heads from FastPLMs, or covalent crosslink conditioning with AF3x, see [browser and conditioned prediction](../docs/tool-and-skill-radar.md#browser-and-conditioned-prediction-sources). The [prediction and design table](../docs/tool-and-skill-radar.md#prediction-and-design) also covers ODesign.

### Sequence Design

- [ProtonPottsMPNN](protonpottsmpnn.md). Protonation-conditioned sequence design and learned state-score interpretation.
- [MoMPNN](mompnn.md). Property-aligned ProteinMPNN checkpoints with explicit host, mask, and terms checks.
- [ProteinMPNN](proteinmpnn.md). Backbone-to-sequence design. Includes SolubleMPNN for soluble targets.

### Antibody Sequence Evolution And Scoring

- [CoSiNE](cosine.md). Antibody affinity maturation as a neural CTMC: sequence-only evolutionary likelihood, zero-shot variant-effect prediction (VEP), and oracle-guided CDR/FR maturation. Structure-free; route candidates through the cofold scoring stack for an orthogonal structural check.

### Multistate And Switch Design

- [SwitchCraft](switchcraft.md). De novo design of state-switching proteins: one sequence, multiple ligand-conditioned conformations (allostery, induced binding, ligand discrimination, small-molecule biosensors). Route every switch through the cofold scoring stack for an orthogonal check.

### Construct Assembly And Multidomain Fusion

- [DOMINO](domino.md). Domain co-occurrence scoring and multidomain sequence generation for fusion constructs downstream of a validated binder. Adjacent to the binder stack, not a binder designer; upstream license unresolved at review.

### Cofold, Structure Prediction, And Scoring

- [ipSAE2](ipsae2.md). Directional interface scores from predicted PAE, including mixed-molecule and grouped-chain conventions.
- [Mol-1](mol-1.md). Base all-atom prediction and a distinct constraint-conditioned model with SITE, CONTACT, and EXCLUSION inputs.
- [Cofold scoring stack](cofold-scoring-stack.md). Multi-validator slate plus ipSAE rescore. Reads from the individual cards below.
- [Binder filtering](binder-filtering.md). Interface diagnostics, pKa methods, and format-specific developability annotations with matched filter qualification.
- [AtlasFold-M](atlasfold.md). MSA-free protein-complex prediction with a dated source and checkpoint review.
- [DeCAF-Boltz](decaf.md). Released few-step cofolding sampler with separate structure-only and confidence-enabled checkpoints.
- [Boltz](boltz.md). Open biomolecular cofold with confidence and full PAE outputs.
- [Chai-1](chai.md). Open biomolecular cofold with MSA-driven prediction.
- [OpenDDE](opendde.md). OpenDDE 2.0.0 all-atom complex prediction, checkpoint selection, native setup, and confidence outputs.
- [OpenFold3 and OpenBind v0](openfold3.md). All-atom biomolecular structure prediction with the current default OpenBind v0 parameters and an explicit no-affinity boundary.
- [OpenFold3 P2 water preview](openfold3-water.md). Portal-only protein-ligand co-folding with explicit requested binding-site waters and a separate preview/terms boundary.
- [ESMFold2](esmfold2.md). Biohub structure prediction and foldability review lane; the upstream package and Biohub API offer separate routes. Using the legacy Structure Factory wrapper through `bsf` requires a port to the stable package.
- [BioNeMo Inference Runtime](bioir.md). BioIR 0.2.2 folding support by model and checkpoint, including Protenix v2. The RFD4 integration has its own backend version requirements.
- [BioNeMo Structure Prediction Pipeline](bionemo-structure-prediction-pipeline.md). Slurm MSA search, folding, and postprocessing with verified phase handoffs.
- [Anthropic inference optimization kits](anthropic-optimization-kits.md). Pinned runtime acceleration layers with mode, activation, isolation, compatibility, and matched-qualification contracts.
- [SimpleFold-Turbo](simplefold-turbo.md). TeaCache acceleration evaluation for SimpleFold with matched baseline, uncached, and cached arms.
- [PATCHR](patchr.md). Missing-region completion with explicit fixed, movable-boundary, and generated atom masks plus coordinate-drift checks.
- [ESMFold2 binder control notes](esmfold2-binder-controls.md). Sequence, structure, interface, logit, and optimization controls for constraining ESMFold2/Biohub binder-design runs against a deposited target site.
- [SimpleFold](simplefold.md). Apple single-protein structure and conformational-ensemble prediction through PyTorch or MLX, behind the released-model research-use gate.
- [Promera](https://github.com/bjing2016/promera/blob/0840973a339029ac5c6ee9aef6970c6df2585b21/README.md#running-structure-prediction). Native structure prediction from tinyprot schemas, a Promera checkpoint, and prepared alignments. The upstream guide covers environment setup and the Python entry point.
- [Protenix](protenix.md). Biomolecular complex prediction; Protenix-v2 is the exact published binder-study scoring variant.
- [BioEmu](bioemu.md). Sequence-conditioned monomer ensemble sampling for flexibility-risk review.
- [BioEmu2](bioemu2.md). All-atom structure prediction, equilibrium sampling, and time-lagged propagation for multicomponent biomolecular systems.

### Refinement And Visualization

- [Refinement stack](refinement-stack.md). Energy minimization, interface analysis, and quality filters.
- [MolViewSpec](molviewspec.md). Declarative molecular-view state files for compact, reproducible report scenes.
- [ChimeraX peptide visualization](chimerax-peptide-viz.md). Publication-style render lanes for figures.
- [ChimeraX onboarding](chimerax-onboarding.md). Single-file teammate-handoff brief for first render in ~30 minutes.

### Screening And Pose Review

- [Protein-ligand affinity scoring](ligand-affinity.md). AEV-PLIG, Nesso-1, FLOWR.root, and Vinardo with separate pose, endpoint, and scale checks.
- [MolPAL](molpal.md). Active-learning tranche planner for large ligand libraries.
- [PoseBusters](posebusters.md). Pose plausibility checks for generated or docked ligand poses.
- [PLACER](placer.md). Focused protein-ligand local conformational ensemble lane.

### Target Prep

- [GCGR target prep](gcgr-target-prep.md). Worked example of public-deposited target preparation.

## When To Use What

A short routing guide. Pick the designer arm by target and binder length, then add the rest of the stack.

| If you want | Start with | Add downstream |
| --- | --- | --- |
| Head-to-tail macrocyclic peptides | [RFpeptides](rfpeptides.md) | Declared sequence design, cyclic-aware refolding, and [Cofold scoring stack](cofold-scoring-stack.md) |
| Linear helical peptides | [HelixDiff](helixdiff.md) or [PepGLAD](pepglad.md), under the selected model's length policy | Sequence completion for backbone-only outputs; preserve PepGLAD native pairs, then [Cofold scoring stack](cofold-scoring-stack.md) |
| Sequence-centered peptide optimization | [EvoBind](evobind.md) | Optional [ProteinMPNN](proteinmpnn.md) consistency check, [Cofold scoring stack](cofold-scoring-stack.md) |
| Miniprotein binders (50 aa and up) | [RFdiffusion3](rfdiffusion3.md), [Genie3](genie3-peptides.md), or [RFD4-Proteina](rfd4-proteina.md) | [ProteinMPNN](proteinmpnn.md) when the generator does not supply a native sequence; [Cofold scoring stack](cofold-scoring-stack.md) |
| Integrated binder-design canary | [BindCraft](bindcraft.md) or [BoltzGen](boltzgen.md) | [Cofold scoring stack](cofold-scoring-stack.md), [Refinement stack](refinement-stack.md) |
| Scaffolded antibodies or multistate AF2 design | [BindCraft2](bindcraft2.md) | [Cofold scoring stack](cofold-scoring-stack.md) with separate results for each target state |
| Binder design for flexible or disordered targets | [GuideFlip](guideflip.md) | Fixed-sequence validation, [Cofold scoring stack](cofold-scoring-stack.md), and explicit target-template masks |
| Class B GPCR ECD antagonist by peptide mimicry | [Baker miniprotein-GPCR](baker-miniprotein-gpcr.md) | [ProteinMPNN](proteinmpnn.md) (SolubleMPNN), [Cofold scoring stack](cofold-scoring-stack.md) |
| A protein that changes shape on ligand binding (allostery, AND gate, biosensor) | [SwitchCraft](switchcraft.md) | [Cofold scoring stack](cofold-scoring-stack.md) for the orthogonal switch check |
| Compare multidomain fusion constructs | [DOMINO](domino.md) | [Cofold scoring stack](cofold-scoring-stack.md) to inspect predicted domain geometry |
| Triage or mature antibody variant libraries (sequence-only) | [CoSiNE](cosine.md) | [Cofold scoring stack](cofold-scoring-stack.md) for an orthogonal structural check |
| Cofold one designed candidate against a target | [Boltz](boltz.md), [Chai-1](chai.md), [OpenDDE](opendde.md), [OpenFold3](openfold3.md), or [Mol-1](mol-1.md) alone | [Cofold scoring stack](cofold-scoring-stack.md) for multi-validator gating |
| Check foldability or uncertainty for a public sequence/candidate | [ESMFold2](esmfold2.md) | [Cofold scoring stack](cofold-scoring-stack.md) when interface or binder claims are requested |
| Sample alternate monomer conformations from a public sequence | [SimpleFold](simplefold.md) | [Cofold scoring stack](cofold-scoring-stack.md) when interface or binder claims are requested |
| Check biomolecular conformational spread | [BioEmu](bioemu.md) for its supported monomer lane or [BioEmu2](bioemu2.md) for supported multicomponent systems | [MolViewSpec](molviewspec.md) for report scenes; independent fold, interface, physicality, and failure checks |
| Prioritize a large ligand library | [MolPAL](molpal.md) | Score provider lane, [PoseBusters](posebusters.md), screening consensus ranking |
| Check ligand pose plausibility | [PoseBusters](posebusters.md) | [PLACER](placer.md) or refinement follow-up for focused cases |
| Promote a candidate from a design batch | [Cofold scoring stack](cofold-scoring-stack.md) | [Refinement stack](refinement-stack.md), [ChimeraX](chimerax-peptide-viz.md) |
| Prepare a target from public deposited evidence | [GCGR target prep](gcgr-target-prep.md) as a pattern | Translate the selected chains and residues into the chosen designer’s input format. |

## Stack Pattern

A common end-to-end binder campaign:

```text
target prep
  -> designer (RFdiffusion3 | RFpeptides | HelixDiff | PepGLAD | EvoBind | Genie3)
  -> preserve native sequence/structure pairs; complete backbone-only outputs
     with the declared sequence designer (optional redesign creates children)
  -> foldability/uncertainty review (ESMFold2 where useful)
  -> cofold slate (Boltz + Chai-1 + AF2-Multimer + optional OpenDDE)
  -> ipSAE rescore on PAE matrices
  -> consensus gate
  -> refinement
  -> rendered report
```

The cofold scoring stack card explains how to compose Boltz, Chai-1,
AF2-Multimer, and optional OpenDDE into the validator slate.

## Important Context

- Retain per-predictor confidence and interface scores. Select ranking thresholds using the campaign's controls and documented comparison set.
- Wet-lab confirmation lives downstream of every card here. The cards describe in silico triage and provenance, not binding proof.
- For each new target, start with a target-prep step that pins accession, chain, hotspots, and uncertainty. Translate that selection into each designer’s native input format.
