### Hi, I'm Soyeon Chun 👋

PhD candidate in **Systems Biology** at **Seoul National University** (dissertation defended; degree to be conferred **February 2027**).
Dissertation: *A Systems Approach to Discover Candidate Therapeutic Targets*

I build computational pipelines that turn multi-omics data into testable biology, with a focus on single-cell and spatial transcriptomics, clinical data integration, and drug target discovery.

#### Research interests

- **Single-cell transcriptomics**: trajectory inference, cell-state transitions, batch integration, and making pseudotime results robust to sampling
- **Spatial transcriptomics**: Stereo-seq data handling and visualization
- **Multi-omics integration**: combining transcriptomic and other omics layers through matrix factorization (NMF), p-value integration, and permutation-based statistics
- **Clinical data integration and survival analysis**: linking molecular profiles to patient characteristics and outcomes
- **Single-cell foundation models**: applying pretrained models such as Geneformer and scGPT to cell-state analysis
- **Drug target discovery**: moving from omics signatures to candidate targets

#### Tech stack

| Area | Tools |
|---|---|
| Languages | Python · R · MATLAB · Shell (Bash) |
| Omics data | WES · WGS · bulk RNA-seq · single-cell RNA-seq · ATAC-seq · TCR / BCR repertoire · spatial transcriptomics · proteomics · metabolomics |
| Disease areas | obesity · atherosclerosis · COVID-19 · influenza · RSV · glioblastoma (GBM) · pancreatic cancer (PDAC) · breast cancer (BRCA) · colorectal cancer (CRC) |
| Integration | multi-dataset integration · multi-omics integration · clinical data integration |
| Databases | GEO · TCGA · CPTAC · GTEx · CCLE · UK Biobank · dbGaP · Single Cell Portal |
| Tools & resources | HOMER · IGV · DAVID · ConsensusPathDB · Human Protein Atlas |
| Single-cell | Seurat · Monocle3 · MAGIC · Harmony · scVI |
| Deep learning & foundation models | PyTorch · Geneformer · scGPT |
| Scientific Python | NumPy · SciPy · pandas · Jupyter |
| Methods | Survival analysis · PLS / VIP · NMF · trajectory inference · permutation tests · target transcription factor analysis · receptor-ligand interaction analysis · network analysis |
| Tooling | Tkinter (desktop GUIs) · Git |

#### Projects

| Project | Description |
|---|---|
| [pls-vip-permutation](https://github.com/Soyeon59/pls-vip-permutation) | PLS regression of gene expression on clinical severity with VIP and permutation tests, supporting missing values; COVID-19 example *(Python)* |
| [tcga-expression-survival](https://github.com/Soyeon59/tcga-expression-survival) | Kaplan-Meier / log-rank survival screening of genes in TCGA cohorts; pancreatic cancer example *(Python)* |
| [pseudotime-consensus-modules](https://github.com/Soyeon59/pseudotime-consensus-modules) | Sampling-robust gene modules along single-cell pseudotime: 2,000 subsamples, Monocle3, MAGIC, reference-profile matching *(R, Python, MATLAB)* |
| [stereoseq-viewer](https://github.com/Soyeon59/stereoseq-viewer) | Desktop viewer that maps gene expression onto Stereo-seq tissue sections, with layered gene overlays and expression-based bin filtering *(Python, Tkinter, matplotlib)* |
| [nmf-analysis](https://github.com/Soyeon59/nmf-analysis) | Python toolkit for A-orthogonal NMF clustering, p-value integration and permutation-based differential statistics on omics data *(Python, NumPy, SciPy)* |
