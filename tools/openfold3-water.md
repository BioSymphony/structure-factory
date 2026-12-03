# OpenFold3 P2 Water Preview

Source reviewed December 2, 2026.

OpenFold3-P2-ft-water is an early protein-ligand co-folding preview that emits
explicit binding-site water coordinates. It uses a fine-tuned
OpenFold3-P2 checkpoint. [OMSF release note](https://omsf.substack.com/p/bringing-water-into-biomolecular).

## Setup

Sign in to the OpenFold Portal's Co-folding page and select the water
preview, which the Portal identifies as `openfold3-p2-155k-water`. The
query builder includes a public “Protein + Ligand + Water” example for
checking the selected model and query fields. Use the Portal UI for this
preview. The release announcement schedules downloadable weights,
fine-tuning code, training data, and methods for 2027. Check the Portal's
current service and output terms for the preview.
[OpenFold Portal](https://portal.openfold.io/co-folding),
[release announcement](https://omsf.substack.com/p/bringing-water-into-biomolecular).

## Input And Output Contract

A query supplies a protein sequence, a small-molecule ligand as a CCD code or
SMILES, and an explicit water count. The Portal's public 7FX1 example requests
nine waters. The authors recommend estimating the count from related
crystallographic systems. The preview places waters near small-molecule
ligands.

Record the complete query, protein and ligand identities, requested water
count and its source, model identity, seed, alignment posture, submission time,
Portal job identity, and returned structure/confidence bundle. A requested count
derived from the evaluated crystal structure is oracle information and must be
labeled as such.

## Reported Evaluation And Limits

At a 1 Angstrom matching cutoff, reported recall increased from 1% to 10% on
Runs N' Poses, from 1% to 12% on FoldBench, and from 3% to 19% on the neutron
set. Fine-tuning reduced ligand-pose success from 57% to 43%, 43% to 37%, and
78% to 75%, respectively. The authors supplied water counts from deposited
structures to both models and included some neutron-set structures in
fine-tuning. Use the preview for exploratory hydration-site hypotheses.
[Benchmark details](https://omsf.substack.com/p/bringing-water-into-biomolecular).
