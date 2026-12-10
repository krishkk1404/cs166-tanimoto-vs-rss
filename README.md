# CS166 Project: Tanimoto vs RSS on MassSpecGym

Krish Kapadia, Tufts CS166 (Computational Systems Biology)

## Question

Which structural similarity measure better tracks how similar two molecules' MS/MS spectra are: Tanimoto similarity on Morgan fingerprints (radius 2, 2048 bits) or the MCS-based Relative Substructure Similarity (RSS = MCS bonds / reference molecule bonds)? RSS is computed two ways: with the smaller molecule as the reference and with the larger molecule as the reference. Spectral similarity is the modified cosine score (matchms, tolerance 0.01).

## Data

MassSpecGym (Hugging Face: roman-bushuiev/MassSpecGym, data/MassSpecGym.tsv). Train fold only, [M+H]+ adduct, Orbitrap instrument, one spectrum per molecule (collision energy closest to 30), valid RDKit structure, at least 5 peaks. Result: 9,740 molecules.

## Notebook

cs166_tanimotoVSrss_project.ipynb (open in Google Colab; the first cell installs rdkit, matchms and huggingface_hub). Sections: setup, data loading, filtering, spectrum cleaning, pair building (random and nearest-neighbour similar pairs), pair scoring (Tanimoto, MCS, RSS small/large reference, modified cosine), scaling test (1,000 to 20,000 random pairs), Spearman correlations, bootstrap 95% confidence intervals, and score distribution plots.

## Status

Working end to end on 20,000 random pairs and 491 similar pairs. Next: pick similar pairs in a way that does not favour Tanimoto (lower-ranked neighbours, RSS-picked pairs), and add a size-ratio analysis.
