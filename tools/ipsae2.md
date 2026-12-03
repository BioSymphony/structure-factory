# ipSAE2

Source reviewed December 2, 2026.

ipSAE2 computes directional interface confidence scores on CPU from predicted
coordinates and predicted aligned error (PAE). The latest source tag is
alpha `v0.1.13` at `3e959ee`. It scores protein, DNA, RNA, ligand, and ion
interactions. Ion-ion scores are undefined.
[Source tag](https://github.com/DunbrackLab/IPSAE2/tree/3e959ee39c132decc41d0fd6ca272fd2519d2542),
[MIT license](https://github.com/DunbrackLab/IPSAE2/blob/3e959ee39c132decc41d0fd6ca272fd2519d2542/LICENSE).

## Setup

On Linux or macOS with Python 3.10 or newer, check out the source tag and
use `python -m pip install .` in a dedicated virtual environment. Check
`ipsae --version`. Use `ipsae predictions/ --dry-run` to review file pairings
before batch scoring.
[Upstream installation and CLI](https://github.com/DunbrackLab/IPSAE2/blob/3e959ee39c132decc41d0fd6ca272fd2519d2542/README.md#install-linux-or-macos).

## Input And Output Contract

Supply PDB or mmCIF coordinates with native PAE in JSON or NPZ from the same
prediction, and optional predictor confidence data. Preserve coordinate and
PAE token order. The output TSV records directional scores for each molecular
pair and available native ipTM.

`ipsae12` aligns on `chn1` and scores `chn2`. `ipsae21` reverses those roles.
For ordinary same-type pairs, `ipsae` takes the larger direction. The
alignment order for mixed-type pairs is protein, nucleic acid, ligand, then
ion.

`--region` selects contiguous or discontinuous polymer segments, and
`--group` combines original PAE tokens from chains, regions, or named
groups. Region and named-group mode can score disjoint objects within the
same chain. Grouped `ipsae` takes the maximum valid direction. Virtual pairs
have no native ipTM. Keep the `*_objects.tsv` mapping for region or named
group runs, and use PDB chain IDs or mmCIF `label_asym_id`.
[Region and group scoring](https://github.com/DunbrackLab/IPSAE2/blob/3e959ee39c132decc41d0fd6ca272fd2519d2542/README.md#score-polymer-regions-and-named-groups---region---group).

## Limits

Version 0.1.13 raises the minimum protein length scale (`d0`) from 1 to 2 Å.
Use `--protein-min-d0 1.0` to reproduce the earlier minimum. Record the
version, direction, input mapping, grouping, PAE cutoff, contact cutoff, and
length scale with each score. Validate thresholds for the selected prediction
format and scoring convention, including when comparing with original ipSAE.
[Scoring conventions](https://github.com/DunbrackLab/IPSAE2/blob/3e959ee39c132decc41d0fd6ca272fd2519d2542/README.md#how-scoring-works),
[original ipSAE](https://github.com/DunbrackLab/IPSAE).
