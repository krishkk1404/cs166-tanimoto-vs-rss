# CS166 Project: Tanimoto vs RSS on MassSpecGym

Krish Kapadia, Tufts CS166

Comparing Tanimoto (Morgan fingerprints) and RSS (|MCS| / |reference molecule|, using the smaller and the larger molecule as reference) on the MassSpecGym training set, based on Kunimoto et al. 2016. Spectral similarity (modified cosine from matchms) is added as a third measure.

Everything is in cs166_tanimotoVSrss_project.ipynb (runs in Google Colab). It has the data cleaning, pair scoring, Figures 1 and 2 from the paper (with and without spectra), and Spearman tests against modified cosine.

Still to do: test the paper's claim about small molecules kept inside bigger ones.
