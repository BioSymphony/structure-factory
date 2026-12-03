# Tool and skill radar

Updated 2026-12-02. Entries identify papers, releases, and pinned source reviews.
The software registry (`references/software-registry.yaml`) records license
posture and adapter qualification; the tool index (`tools/README.md`) describes
existing contracts.

## December runtime and model updates

| Tool | Operation and setup |
| --- | --- |
| [BioIR 0.2.2](../tools/bioir.md) | Folding pipelines for AF2/OpenFold2, Boltz-1/2, OpenFold3 and Protenix v2. Boltz-2 affinity exposes a model module in this release. |
| [OpenDDE 2.0.0](https://github.com/BioSymphony/structure-factory/blob/main/tools/opendde.md) | Install the native package for all-atom prediction. Select the general v2 prediction checkpoint or the distinct backbone-design checkpoint for the intended operation. |
| [ipSAE2 v0.1.13](https://github.com/BioSymphony/structure-factory/blob/main/tools/ipsae2.md) | Directional CPU interface scoring. The tag raises the default minimum protein distance scale to 2 Å. Record this setting when comparing versions. |

## November 24–26 source updates

| Tool And Current Reviewed Source | Useful Operation | Required Record |
| --- | --- | --- |
| [BioEmu2](https://github.com/BioSymphony/structure-factory/blob/main/tools/bioemu2.md), source `8d4a2b7`, package `v0.1.0rc0` | All-atom structure prediction, equilibrium ensembles, and time-lagged propagation for supported multicomponent systems | Molecular system and MSA identity, source/model/environment, seed, precision, sampler/lag, every frame, physicality status, and independent fold/interface checks. |
| [RFD4-Proteina](https://github.com/BioSymphony/structure-factory/blob/main/tools/rfd4-proteina.md), source `db115af`, release `v0.0.3` | Joint sequence-structure design, partial diffusion, inverse folding, guidance, and search | Matched source/model/autoencoder/backend identities, annotated conditions, fixed/generated mappings, seed/noise, all outputs and failures, condition-satisfaction measurements, and independent refolds. |
| [OpenFold3 P2 water preview](https://github.com/BioSymphony/structure-factory/blob/main/tools/openfold3-water.md), Portal release November 24 | Protein-ligand co-folding with an explicit requested count of binding-site waters | Complete query, count and its source, model/seed/alignment posture, returned bundle, assignment cutoff, ligand-pose tradeoff, and oracle-information label where applicable. |

## Recent Scoring And Design Sources

The November 10 review covers the following scoring and design methods.

| Tool And Pinned Source | Useful Operation | Required Record |
| --- | --- | --- |
| [HyInv](https://github.com/Tencent-Hunyuan/Hyra-results/tree/8a3581550df8f9a86657f9b82779fd134275f52a/AI4Science/hyinv) | Fixed-backbone sequence design with fixed residues and multichain inputs | Checkpoint, residue masks, seed, batch size, and FP32/exact/BF16 path. Structure-reward training uses ESMFold2; retain an independent predictor for refold comparisons. |
| [FoldAbS](https://github.com/nohandsomewujun/FoldAbS/tree/d35530281fb18afd01ac5f9407d41df8f77de961) | Antibody specificity, affinity, and developability heads over frozen Protenix-v1 features | Task-head identity, score normalization, supplied per-chain MSAs, and Protenix-v1 assets. Developability additionally requires ESM-2 650M; released tasks exclude solubility. |
| [Mol-1 Base And Constraint Models](https://github.com/BioSymphony/structure-factory/blob/main/tools/mol-1.md) | All-atom prediction with a separate `mol cpred` route for SITE, CONTACT, and EXCLUSION conditioning | Separate source/checkpoint hashes, supplied MSAs, and confidence settings. Measure restraint satisfaction and check predicted geometry separately. |
| [PartiDesign / PartiScore](https://github.com/MegaGatlingPea/PartiDesign-official/tree/38d3adc21e6e3d6ba63af58d2d0e253705d2dd3d) | Joint molecular identity/structure generation and interface scoring with bonds, motifs, and partial diffusion | Selected modality, input constraints, generation/scoring checkpoints, and optional backend terms. Qualify score scales for each comparison. |
| [ProteoCraft](https://github.com/smiles724/ProteoCraft_v1/tree/43e2c77290d15aaed935b7b7da41ed13a8d28719) | Gradient-guided proposals and two-stage tree search with full-complex verification | Proposal and verifier protocols, search budget, and final sequence/structure pairs. The released distribution uses ESMFold2. |
| [Chaperone](https://github.com/RosettaCommons/chaperone/tree/2d3ac1e7ce8078e7b99ce1511940fda61c7198ae) | Dataframe blocks pass structures, metrics, and lineage between design tools | Selected blocks, component versions, container terms, and dispatch records. Local, Slurm, and container setup depend on the selected components. |
| [RFDpoly](https://github.com/RosettaCommons/RFDpoly/tree/afc9122a219baef3e5f3dffc478a55561f00eeb9), 2025 method | Mixed DNA/RNA/protein structural generation | Polymer identities, conditioning, checkpoint, and output mapping. Its BSD notice covers named weights; PyRosetta and container terms remain separate. |

[CycleCritic](https://arxiv.org/html/2610.40665v1) studies early-recycle proxies
for allocating prediction compute. [Epitope excision](https://arxiv.org/html/2610.33195v1)
studies target-window selection for binder design. These are method references:
preserve completed-predictor scores and full-target/MSA comparisons when testing
their compute-saving proposals.

## Browser And Conditioned-Prediction Sources

Sources reviewed December 2, 2026.

| Source | Useful Operation | Required Record |
| --- | --- | --- |
| [LocalFold](https://github.com/sokrypton/localfold/tree/7b6935e1986ab43bce5c8218d141a43e1c6be937) | Browser structure prediction and a [BioEmu2 port](https://github.com/sokrypton/localfold/blob/7b6935e1986ab43bce5c8218d141a43e1c6be937/docs/BIOEMU2.md) | Identify the model bundle and browser backend. Check which confidence fields the model produces. The Beer-Ware license covers LocalFold code. |
| [FastPLMs](https://github.com/Synthyra/FastPLMs/tree/6554a56d4d90b447188a1dc665f88a1cf60d35db) | Trained confidence heads for small ESMFold2 300M/600M variants | The [300M](https://huggingface.co/Synthyra/ESMFold2-300/tree/b76d9e3063571de5d43825f26f07bd4da2e906f8) and [600M](https://huggingface.co/Synthyra/ESMFold2-600/tree/38fa0be7397a485afd4a752202447693098f3d50) checkpoints include their trained confidence heads. Record the checkpoint and score scale. The small model cards specify MIT. |
| [AF3x v0.3.0](https://github.com/KosinskiLab/af3x/tree/b66ff65936b910aa7cb63f9e04141df4de29e944) | Explicit covalent crosslinker conditioning on AlphaFold 3 v3.0.5 | Record linker chemistry, residue and atom mapping, and held-out restraints. [Installation](https://github.com/KosinskiLab/af3x/blob/b66ff65936b910aa7cb63f9e04141df4de29e944/docs/af3x/installation.md) requires AF3 parameters. The code is Apache-2.0. AF3 parameter and output terms apply. |

## Prediction and design

| Tool and dated evidence | Useful addition | Required record or unresolved question |
| --- | --- | --- |
| [ProtonPottsMPNN](https://github.com/BioSymphony/structure-factory/blob/main/tools/protonpottsmpnn.md), source reviewed October 6, 2026 | Protonation-conditioned fixed-backbone sequence design with explicit His/Asp/Glu states | Checkpoint/vocabulary, center and mutation masks, partner grouping, and independent final-sequence refolds. Numerical-pH populations require separate calibration. |
| [AtlasFold-M](https://github.com/SeonghwanSeo/atlasfold/blob/8ab3aca0e18c8b814d5ca6756b2617a07d72c68d/README.md), [September 2026 preprint](https://www.biorxiv.org/content/10.64898/2026.09.04.749352v2) | MSA-free protein-complex prediction | Model/AtlasLM hashes, chain mapping, emitted confidence fields, and reference comparison. Code and weights state MIT terms. |
| [DeCAF-Boltz](https://github.com/genesistherapeutics/decaf/blob/471477e0e786f91bae77d4cebf4b7d14901bc174/README.md), [June 2026 preprint](https://arxiv.org/abs/2606.08375) | Released few-step cofolding code and weights | Structure-only and confidence-enabled checkpoints differ. Compare geometry, confidence, and timing at matched budgets. |
| [Odin-Multi](https://github.com/DigBioLab/odin_multi), [September 2026 preprint](https://www.biorxiv.org/content/10.64898/2026.09.08.749745v1) | Shared-sequence design across multiple contexts | Per-context results and input hashes; MIT source with separate AF2/ColabDesign and optional AF3 terms. Source review only. |
| [ODesign v0.1.2](https://github.com/OTeam-AI4S/ODesign/tree/a5e7a1d5a6fa3c67e8fd416076ca3e8290dbc6cd), [October 2025 report](https://arxiv.org/abs/2510.22304) | All-atom generative modeling across molecular types | Exact checkpoint/component terms, input schema, output counts, and independent scoring. Upstream states Apache-2.0 for code and parameters. |
| [Protenix-v2](https://github.com/bytedance/Protenix/blob/85767b811c40ed46e73a9b39519cf6bfca8701ba/README.md), April 2026 release | Existing cofolding identity with a changed terms record | The reviewed README contains conflicting v2-specific and blanket weight notices. Resolve exact checkpoint terms before use; registry gate applies. |
| [OpenFold3 v0.5.0 / OpenBind-0](https://github.com/aqlaboratory/openfold-3/releases/tag/v0.5.0), August 2026 release | Existing all-atom predictor | Preserve source, parameter filename/hash, and model identity. Distinguish the parameter set from the separate OpenBind benchmark dataset. |

## Evaluation and deposited evidence

For interface diagnostics, pKa methods, and format-specific developability
models, use the [binder filtering card](https://github.com/BioSymphony/structure-factory/blob/main/tools/binder-filtering.md) and
[filter qualification contract](https://github.com/BioSymphony/structure-factory/blob/main/docs/binder-filter-qualification.md). The card
distinguishes ProtDBench verifier evaluation, FoldBench native-reference
challenges, and PXMeter reference scoring. Protein-ligand methods have a
separate [affinity scoring card](https://github.com/BioSymphony/structure-factory/blob/main/tools/ligand-affinity.md).

| Tool and dated evidence | Useful addition | Required record or unresolved question |
| --- | --- | --- |
| [PSBench](https://github.com/BioinfoMachineLearning/PSBench), [May 2025 paper](https://arxiv.org/abs/2505.22674) | Protein-complex model-accuracy calibration with CASP splits | Split identifiers, reference metrics, and calibration table. MIT code; review dataset terms separately. Keep the model corpus external. |
| [PoseBench v1.1.0](https://pypi.org/project/posebench/1.1.0/), March 2026 package | Protein-ligand benchmark with corrected scoring | [Upstream](https://github.com/BioinfoMachineLearning/PoseBench) reports a v1.0.0 ligand-scoring bug. Rerun affected comparisons with a pinned corrected version. |
| [ProLIF v2.2.2](https://github.com/chemosim-lab/ProLIF/releases/tag/v2.2.2), September 20, 2026 UTC release | Interaction fingerprints alongside pose geometry | Reference-pose provenance, atom mapping, and interaction recovery table. Apache-2.0 code; recovery requires a reference. |
| [RCSB validation API](https://cdn.rcsb.org/rcsb-pdb/general_information/news_publications/newsletters/2025q3/query.html), 2025 Q3 update | Deposited experimental-fit and geometry summaries | Accession, report version, retrieval time, source URL, and available validation fields. Map reconstruction remains a CryoCore task. |

Confidence, reference similarity, and interaction recovery measure different
properties. Select ranking thresholds against the campaign's controls and
report per-model scores and missing outputs.

## Agent retrieval and workflow tools

| Tool and dated evidence | Useful addition | Required record or unresolved question |
| --- | --- | --- |
| [RCSB MCP](https://github.com/rcsb/rcsb-mcp), [v0.15.0 August 2026](https://pypi.org/project/rcsb-mcp/0.15.0/) | Structure, entity, assembly, and sequence-coordinate retrieval | Query/version, normalized accessions, source URLs, retrieval time, and incomplete responses. MIT code; integrated data retain source terms. |
| [PDBe MCP](https://github.com/PDBeurope/PDBe-MCP-Servers), [v1.1.6 July 2026](https://pypi.org/project/pdbe-mcp-server/) | PDBe REST and Solr searches | Record API version and fields. Graph tools require a separately available Neo4j database. Apache-2.0 code. |
| [Noodle](https://github.com/helena-bioinformatics/noodle-mcp), [v0.2.0 August 2026](https://zenodo.org/records/22166486) | Biomedical paper retrieval and bounded citation graphs | DOI/PMID, primary-paper links, corpus date, and response hash. Apache-2.0 code; [hosted privacy terms](https://noodle.helena.bio/privacy) govern queries. |
| [EMICSS](https://www.ebi.ac.uk/emdb/emicss), [September 2025 paper](https://academic.oup.com/bioinformaticsadvances/article/5/1/vbaf203/8248485) | EMDB cross-references for metadata handoffs | Entry and collection dates, linked accessions, annotation conflicts, and source terms. Retain compact records rather than maps. |
| [Prosculpt](https://github.com/ajasja/prosculpt), [June 2026 preprint](https://www.biorxiv.org/content/10.64898/2026.06.25.732351v1) | YAML orchestration of existing design and prediction tools | Component versions, stage outputs, and restart state. BSD-3-Clause wrapper; components keep their terms. |
| [ProteinDJ v3](https://github.com/PapenfussLab/proteindj), [January 2026 publication](https://doi.org/10.1002/pro.70464) | Nextflow/Apptainer design workflow | Preserve major version, container identities, model-cache terms, and output mapping. Upstream labels its license MIT (Modified). |
| [BioNeMo Structure Prediction Pipeline](https://github.com/NVIDIA-BioNeMo/BioNeMo-Structure-Prediction-Pipeline/blob/cb14f6eb3302b6701884123b6b5453ba5fe8cdf9/docs/pipeline-overview.md), source reviewed October 1, 2026 | Slurm preprocessing, folding, and postprocessing with content-addressed MSA handoffs and separate phase receipts | Cluster, container, database, checkpoint, chain mapping, and artifact-acceptance records. The [pipeline card](https://github.com/BioSymphony/structure-factory/blob/main/tools/bionemo-structure-prediction-pipeline.md) records backend and chain-count policies. Execution needs a qualified site profile and adapter. |
| [RO-Crate 1.3](https://github.com/ResearchObject/ro-crate/releases), June 2026 recommendation | Versioned provenance envelope | Pin the [Workflow Run profile](https://www.researchobject.org/workflow-run-crate/), context, validator, and artifact hashes. Review payload licenses separately. |

## Ensembles and model inputs

| Tool and dated evidence | Useful addition | Required record or unresolved question |
| --- | --- | --- |
| [ConfRover](https://github.com/ByteDance-Seed/ConfRover), November 2025 release | Single-chain temporal sampling and state interpolation | Checkpoint identity, input-frame hashes, frame count/stride, and trajectory summary. Upstream states Apache-2.0 for code and weights. |
| [PAR](https://github.com/bytedance-Seed/par-protein), [February 2026 preprint, revised May](https://arxiv.org/abs/2602.04883) | Multiscale backbone completion and scaffolding | Prompt masks, checkpoint identity, preservation checks, and independent structural assessment. [Model card](https://huggingface.co/ByteDance-Seed/PAR) states Apache-2.0. |
| [DynamicsPLM](https://github.com/kalifadan/DynamicsPLM), [May 2026 paper](https://doi.org/10.1093/bioinformatics/btag254) | Representations derived from conformational ensembles | Ensemble and asset hashes, base-model terms, and representation manifest. MIT code; the separate [Zenodo artifact](https://doi.org/10.5281/zenodo.17668302) is CC-BY-4.0. |
| [Biotite 1.6.0](https://github.com/biotite-dev/biotite/releases/tag/v1.6.0), January 2026 release | Structure/sequence arrays, A3M handling, and assembly parsing | Parser version, normalized field counts, accession provenance, and parse manifest. BSD-3-Clause code. |
| [AtomWorks 2.2.0](https://github.com/RosettaCommons/atomworks/releases/tag/v2.2.0), December 2025 release | AI input loaders and composable molecular transforms | Source revision, transform settings, tensor shapes, and input hashes. BSD-3-Clause code; external executables, weights, and datasets keep separate terms. |
| [Foldseek](https://github.com/steineggerlab/foldseek) and [FoldMason](https://github.com/steineggerlab/foldmason), 2025 tagged releases | Structure search and multiple-structure alignment | Source tag, database/split identity, accession ledger, and bounded TSV/alignment report. GPL-3.0 code; search and alignment remain separate operations. |

## Further source review

### Format-Specific Generation Sources

The following sources were checked on 2026-10-01. Select the generation
operation and output format before comparing these methods with a minibinder
workflow.

| Source | Useful Operation | Required Record |
| --- | --- | --- |
| [IgGM](https://github.com/TencentAI4S/IgGM/tree/06abc563b3fc8c7ea020543add16b69b6f8a1c8d) | Antibody/nanobody sequence and structure design, maturation, and inverse design | Framework/CDR masks, epitope, checkpoint terms and hashes, and optional PyRosetta access. MIT code; initial execution can download weights. |
| [DPLM-2 Bit](https://github.com/bytedance/dplm/tree/8a2e15e53416b4536f03f79ad1f6f6a9cbd5e19d) | Sequence/structure co-generation, inverse folding, and motif scaffolding | Exact `airkingbd/dplm2_bit_650m` snapshot, decoder, prompt masks, and output mapping. This operation differs from target-conditioned binder generation. |
| [UniMoMo](https://github.com/kxz18/UniMoMo/tree/f58f117d43975d45dc2521b34ae3066a095582f0) | Small-molecule, peptide, and antibody-CDR design | Selected modality, framework numbering, released checkpoint hash, and component terms. MIT code; qualify the selected input/output path. |
| [AnewOmni](https://github.com/bytedance/AnewOmni/tree/926e99818ea18cf9d9b2064ce0319fe691b7a1f1) | All-atom molecular and CDR design, with a separate antibody/nanobody pipeline | Exact operation, design masks, heavy/light order, framework numbering, checkpoint, and downstream predictor. MIT code. |
| [APM](https://github.com/bytedance/apm/tree/a98e59b17df29aec9424b598c5fac4bdc492b3e7) | All-atom complex generation and conditional design | Selected backbone/side-chain/refinement modules, receptor context, checkpoint hashes, and output counts. Upstream declares Apache-2.0 code and CC BY 4.0 weights/data. |
| [MoMPNN](https://github.com/BioSymphony/structure-factory/blob/main/tools/mompnn.md) | Property-guided fixed-backbone sequence design | The authors document ProteinMPNN-compatible checkpoints and inference through LigandMPNN. Record the exact checkpoint, property objective, masks, and terms; qualify downstream properties independently. |

[SimpleDesign](https://arxiv.org/abs/2609.03377) describes joint sequence and
structure design; qualify an official source/checkpoint release before adding
an executable route. [FlexEvo](https://arxiv.org/html/2609.33726v1) studies
design across target conformations. Distinguish frozen-coordinate reranking
from coordinate adaptation, which creates a different design artifact.
Record exact released software and assets before runtime evaluation.

### Other Sources

[ORI](https://github.com/TencentAI4S/ori) needs reconciliation of its repository
license label with the [paper's code terms](https://www.nature.com/articles/s41467-026-69855-6)
and separate code/weight deposits. [MoE-Bind](https://github.com/dipayanskr/MoE-Bind)
and [SeedProteo](https://github.com/SeedProteo/SeedProteo.github.io) remain research
leads until reproducible pretrained releases and terms are established.
[Paper2Agent](https://github.com/jmiao24/Paper2Agent) is relevant when a specific
method needs an MCP wrapper; a general conversion framework adds little to an
already documented adapter.

Keep source URLs, versions, compact manifests, and comparison tables in Git.
Keep model weights, benchmark corpora, generated structures, and service records
in runtime storage. A source review adds no installed dependency or execution result.
