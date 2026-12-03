# OpenDDE

OpenDDE 2.0.0 is an all-atom structure predictor and cofolder for complexes
containing proteins, DNA, RNA, ligands, and ions. Its default `opendde_v2`
model has 1.02 billion parameters and supports native distance-conditioned
prediction. The same prediction entry point supports masked backbone design
with the design-optimized checkpoint. Use its mmCIF structures and confidence outputs as computational
evidence for structural comparison. [OpenDDE 2.0.0 release notes](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/docs/releases/2.0.0.md)

## Release and checkpoints

OpenDDE 2.0.0 was released December 1, 2026. PyPI publishes
`opendde-2.0.0-py3-none-any.whl` (417,826 bytes) with SHA-256
`35fe1aef16862c7a206d51a159c43598692812d11e0680c9c602524a1ff9a1c4`.
Its source revision is `19bd569566c62e19879f1fd7cf77b55490336b69`.
[PyPI release files and provenance](https://pypi.org/project/opendde/2.0.0/#files)

The four released checkpoints are pinned to Hugging Face revision
`e37b53cd1a703bb96a51daa48981126721768369`.
[Upstream checkpoint manifest](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/opendde/config/model_manifest.json)

| Checkpoint | CLI model | Release role | Size in bytes | SHA-256 |
| --- | --- | --- | ---: | --- |
| `opendde_v2.pt` | `opendde_v2` | Default for general-purpose cofolding | 2,043,703,343 | `7befb64c6007abc3c76bad105e9bb9ab44130eab937e82b85d4f65d4662fe492` |
| `opendde_v2_co.pt` | `opendde_v2` | Alternate v2 weights optimized for design | 2,043,716,810 | `230f9e30e3075ab31d8ccc8fabc27042b78f82d4c58202d435ddd5681c82c27d` |
| `opendde.pt` | `opendde_v1` | General-purpose v1 weights | 2,625,249,069 | `7b826620390afad877ee2babc6a4d0df81b94d3a0be030959853d6a7da0807cc` |
| `opendde_abag.pt` | `opendde_v1` | v1 weights tuned for antibody–antigen complexes | 2,625,271,509 | `5cf37441ddef2a2f148b81dd4a218ad274f996fecaf17dec901ab6cf1351713d` |

The model repository stores the v2 files in [`checkpoints/v2/`](https://huggingface.co/aurekaresearch/OpenDDE/tree/e37b53cd1a703bb96a51daa48981126721768369/checkpoints/v2).
After download the CLI uses the selected model's default file under
`$OPENDDE_ROOT_DIR/checkpoint/`. Select `-n opendde_v1` to use `opendde.pt`.
For an alternate checkpoint, pass its file with `--load_checkpoint_path` and
select the matching model family with `-n`.
[Supported models and pinned weight files](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/docs/supported_models.md)

## License

- **Code and v1 weights** are Apache-2.0. This covers the inference code,
  tooling, documentation, `opendde.pt`, and `opendde_abag.pt`.
  [Apache-2.0 license](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/LICENSE)
- **v2 weights and model derivatives** use the OpenDDE-v2 Community License.
  It permits research, benchmarking, internal R&D, fine-tuning, and drug
  development and commercialization without a model license fee or a share of
  drug proceeds. Aureka updated the license text after the source release.
  External model services require a written agreement or the interim
  authorization described in section 7, which includes notice and negotiation
  requirements. Section 5 covers acknowledgment when publishing discovery
  methods to which the model materially contributed.
  [License text reviewed December 2](https://github.com/aurekaresearch/OpenDDE/blob/c6e3cdb41795fed8948e68999991c8779a642131/LICENSE-OpenDDE-v2.md)

## Native setup

Use CPython 3.12–3.14 and PyTorch `>=2.12,<2.16`. The standard path supports
CUDA, Apple Silicon MPS, and CPU, in that order for `--device auto`. Inference
defaults to BF16. Apple MPS uses FP32 below macOS 14. The optional `gpu` extra
installs OpenDDE-Kernel on Linux x86-64 for the PyTorch 2.12 and CUDA 13.0 stack.
It accelerates `opendde_v2` on supported NVIDIA GPUs with compute capability
8.0 or newer.
[Package requirements](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/pyproject.toml), [CLI options](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/runner/batch_inference.py), [kernel compatibility](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/docs/kernels.md)

Use the pinned checkout below for the upstream data helper and run the
remaining commands from its root. Install the versioned package in a Python
3.13 environment. Use
`'opendde[gpu]==2.0.0'` in the install command for the supported Linux NVIDIA
kernel route. For a CPU-only PyTorch install with `uv`, pass
`--torch-backend cpu`.
[OpenDDE 2.0.0 on PyPI](https://pypi.org/project/opendde/2.0.0/)

```bash
git clone https://github.com/aurekaresearch/OpenDDE.git
cd OpenDDE
git switch --detach 19bd569566c62e19879f1fd7cf77b55490336b69
uv venv --python 3.13
uv pip install --python .venv 'opendde==2.0.0'
.venv/bin/opendde --version
.venv/bin/opendde doctor
.venv/bin/opendde pred --help
```

The upstream NVIDIA container bundles Python 3.13, PyTorch 2.12, CUDA 13.0,
and OpenDDE-Kernel. The `aurekaresearch/opendde:v2` tag resolved to Linux
amd64 manifest `sha256:d96da926c7b8d1a8a0f12fab556d5a583db254de8ea0f3c4c5d1fb0dcfca384e`
on December 2, 2026. Use the manifest digest to reproduce that image.
[Upstream Docker guide](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/docs/docker_installation.md), [Docker Hub tag metadata](https://hub.docker.com/v2/repositories/aurekaresearch/opendde/tags/v2)

Install and verify the checkpoint before prediction. Run the following from
the pinned source checkout to prepare the default checkpoint and common files
for a protein-only run with search disabled. The download helper requires an
explicit data directory.
[Pinned download helper](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/scripts/download_opendde_data.sh)

```bash
export OPENDDE_ROOT_DIR="${OPENDDE_ROOT_DIR:-$HOME/.cache/opendde}"
bash scripts/download_opendde_data.sh --skip-search-database
```

Prediction can fetch missing common files and expects the checkpoint to be
present. Local template and RNA-MSA search need their own databases and
binaries. Protein MSA can use supplied A3M files or a configured MMseqs2
endpoint. Use the public endpoint only with inputs approved for public
submission.
[Runtime data and preprocessing](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/docs/inference_instructions.md)

## Prediction inputs and outputs

The input JSON is a list of jobs. Each job has a `name` and `sequences` with
`proteinChain`, `dnaSequence`, `rnaSequence`, `ligand`, or `ion` entities.
Entity records include a `count`; the schema also supports chain IDs,
modifications, CCD ligands, ligand files, SMILES, prepared MSAs and templates,
and job-level `covalent_bonds`. The v2-only `distance_constraint` field
conditions prediction directly. `modelSeeds` sets seeds per job and
`--seeds` overrides them.
[OpenDDE JSON schema](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/docs/infer_json_format.md)

Save the upstream minimal protein example as `tiny.json` and use the same
`OPENDDE_ROOT_DIR` as in data preparation. This command predicts one sample
with search disabled.
[Minimal JSON example](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/docs/inference_instructions.md#input-json), [native prediction commands](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/docs/inference_instructions.md#run-prediction)

```bash
.venv/bin/opendde pred -i tiny.json -o output/opendde -n opendde_v2 \
  --use_msa false --use_template false --use_rna_msa false \
  --seeds 101 --sample 1 --need_atom_confidence true
```

For each job and seed, files are written under
`<out_dir>/<job_name>/seed_<seed>/predictions/`.

| File | Contents |
| --- | --- |
| `<job_name>_sample_<rank>.cif` | Predicted structure in mmCIF, with per-atom pLDDT available even when full confidence output is disabled. |
| `<job_name>_summary_confidence_sample_<rank>.json` | Confidence summary, including `plddt`, `gpde`, `ptm`, `iptm`, pairwise chain ipTM, clash flags, and `ranking_score` where available. |
| `<job_name>_full_data_sample_<rank>.json` | Detailed confidence with `--need_atom_confidence true`, including `token_pair_pae`, `token_pair_pde`, and `contact_probs`. |

Join outputs by job, seed, and rank. Check the expected file count, parse the
mmCIF and JSON, and inspect `ERR/` for job failures. Retain full confidence
sidecars for downstream scoring that needs token-pair arrays. Record the
checkpoint and runtime hashes, input, search settings, seeds, sample count,
and output hashes with the result.
[Output layout](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/docs/infer_json_format.md#output-layout), [confidence fields](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/opendde/model/sample_confidence.py), [job failure handling](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/runner/inference.py)

## v1 compatibility

The July 2026 preview introduced v1 cofolding. The October 2026 release,
`1.2.0`, added optional Training-Free Guidance (TFG). OpenDDE 2.0.0 still
loads the same v1 weights explicitly and supports TFG with both families.
Use `opendde_v2` for inputs containing `distance_constraint`. The built-in
Fold-CP flags were removed in 2.0.0. Standard multi-GPU prediction distributes
whole jobs across GPUs.
[OpenDDE 1.2.0 release history](https://pypi.org/project/opendde/1.2.0/), [OpenDDE 2.0.0 upgrade notes](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/docs/releases/2.0.0.md#upgrade--breaking-changes), [multi-GPU inference](https://github.com/aurekaresearch/OpenDDE/blob/19bd569566c62e19879f1fd7cf77b55490336b69/docs/inference_instructions.md#multi-gpu-inference)
