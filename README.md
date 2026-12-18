# Astrocyte–Microglia Transcriptional Responses Following Ischemic Stroke

### Single-cell RNA-seq analysis, pseudobulk differential expression and ligand–receptor inference

**Author:** Ayaan Borthakur
**Project type:** Independent computational bioinformatics project
**Dataset:** GSE174574
**Organism:** *Mus musculus*
**Experimental model:** Middle cerebral artery occlusion (MCAO)

---

## 1. Project Overview

This project investigates cell-type-specific transcriptional responses of astrocytes and microglia following experimental ischemic stroke.

Publicly available single-cell RNA-sequencing data from a mouse MCAO model were reanalysed to characterise brain cell populations, investigate astrocyte and microglial gene-expression changes, identify enriched biological pathways, and explore potential ligand–receptor interactions between the two glial populations.

The workflow combines single-cell preprocessing, dimensionality reduction, marker-based cell annotation, sample-level pseudobulk differential expression, preranked gene set enrichment analysis and ligand–receptor-based cell communication inference.

The primary focus is to explore whether astrocytes and microglia exhibit distinct transcriptional responses following ischemic injury and identify candidate molecular interactions between these cell populations.

## 2. Dataset and Experimental Design

Data were obtained from the Gene Expression Omnibus:

- **GEO accession:** [GSE174574](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE174574)
- **Organism:** *Mus musculus*
- **Technology:** 10x Genomics single-cell RNA sequencing
- **Tissue:** Mouse brain
- **Experimental conditions:** Sham and MCAO
- **Biological replicates:** 3 samples per condition
- **Sampling timepoint:** 24 hours following MCAO or sham surgery.

Six sample-level count matrices were processed:

| Sample     | Condition |
| ---------- | --------- |
| GSM5319987 | Sham      |
| GSM5319988 | Sham      |
| GSM5319989 | Sham      |
| GSM5319990 | MCAO      |
| GSM5319991 | MCAO      |
| GSM5319992 | MCAO      |

## 3. Computational Workflow

### 3.1 Data preprocessing and quality control

The six 10x-style count matrices were imported into AnnData objects and combined for downstream analysis.

Quality control included:

- Retaining cells with 200–6,000 detected genes.
- Excluding cells with mitochondrial gene content of 20% or higher.
- Retaining genes detected in at least three cells.
- Examining per-sample distributions of total counts, detected genes and mitochondrial content.

**Dataset dimensions:**

| Metric | Before QC | After QC |
| ------ | --------: | -------: |
| Cells  |    58,528 |   58,333 |
| Genes  |    27,998 |   19,696 |

### 3.2 Normalisation, clustering and dimensionality reduction

The retained expression matrix was normalised using a library-size target of 10,000 counts per cell, followed by log1p transformation.

Highly variable gene selection and dimensionality reduction were performed using Scanpy.

The workflow included:

- Selection of 2,500 highly variable genes.
- Principal component analysis using 30 components.
- Construction of a neighbourhood graph using 15 neighbours.
- UMAP dimensionality reduction.
- Leiden clustering using the igraph implementation at resolution 0.6.

### 3.3 Cell-type annotation

Cluster identities were investigated using canonical marker genes and expression dotplots.

Marker expression was used to distinguish major brain cell populations, followed by manual cluster-to-cell-type mapping.

The resulting annotations included:

- Astrocytes
- Microglia
- Endothelial cells
- Macrophage/monocyte populations
- Neutrophils
- Oligodendrocytes
- Pericytes
- Smooth muscle cells
- Choroid plexus cells
- Fibroblasts
- Lymphocytes
- Erythrocytes

A focused astrocyte–microglia subset was subsequently extracted for downstream analysis.

### 3.4 Pseudobulk differential gene expression

To avoid treating individual cells as independent biological replicates, raw gene counts were aggregated by biological sample and cell type.

Separate pseudobulk matrices were generated for astrocytes and microglia.

Differential expression was performed using **PyDESeq2**, with:

- Design formula: `~condition`
- Reference condition: Sham
- Comparison: MCAO versus Sham
- Statistical test: Wald test
- Multiple-testing correction: Benjamini–Hochberg adjusted p-values.

Genes were considered statistically significant at:

`padj < 0.05`

For volcano plot visualisation, an additional fold-change threshold was applied:

`padj < 0.05` and `|log2FoldChange| >= 1.0`

### 3.5 Pathway enrichment analysis

Preranked Gene Set Enrichment Analysis was performed using **GSEApy (`gp.prerank`)**.

Genes were ranked according to their PyDESeq2 Wald statistics.

Analysis parameters:

- Gene-set database: `KEGG_2019_Mouse`
- Permutations: 1,000
- Minimum gene-set size: 10
- Maximum gene-set size: 500
- Random seed: 42

The enrichment analysis was used to investigate broader inflammatory, metabolic and cellular response programmes associated with ischemic injury.

### 3.6 Ligand–receptor-based cell communication

Potential astrocyte–microglia interactions were explored using **LIANA**, with its `mouseconsensus` ligand–receptor resource.

Separate exploratory analyses were performed for Sham and MCAO conditions.

The analysis incorporated predictions from multiple ligand–receptor methods, including:

- CellPhoneDB
- Connectome
- log2FC
- NATMI
- SingleCellSignalR

Candidate ligand–receptor pairs were extracted to investigate potential communication between astrocytes and microglia.

These predictions represent transcriptomic evidence of potential interactions rather than experimentally validated signalling events.

## 4. Results and Biological Findings

### 4.1 Astrocyte transcriptional response

Using the combined volcano plot thresholds, **842 genes** passed the selection criteria:

- Upregulated: 513
- Downregulated: 329

Notable MCAO-associated upregulated genes included:

- *Ccl4*
- *Ccl12*
- *Ctla2a*
- *Cdkn1a*
- *Gfap*
- *Ccl2*
- *Serpina3n*
- *Hmox1*

These genes highlight inflammatory chemokine-associated expression, reactive astrocyte markers and cellular stress-associated responses.

Pathway enrichment identified TNF signalling among the prominent positively enriched pathways.

### 4.2 Microglial transcriptional response

A total of **2,179 genes** passed the combined volcano plot thresholds:

- Upregulated: 1,198
- Downregulated: 981

Notable upregulated genes included:

- *Ccl3*
- *Ccl4*
- *Cd14*
- *Tnf*
- *Cd63*
- *C5ar1*
- *Lpl*
- *Lilrb4a*

Reduced expression of *P2ry12* was also observed, indicating changes in homeostatic microglial-associated transcriptional signatures.

Pathway enrichment highlighted oxidative phosphorylation, proteasome-associated activity and protein processing in the endoplasmic reticulum among the positively enriched pathways.

### 4.3 Comparison of astrocyte and microglial responses

Both populations exhibited inflammatory-associated transcriptional changes, although their gene-level and pathway-level signatures were not identical.

The results suggest distinct transcriptional responses between astrocytes and microglia following ischemic injury, providing a basis for further investigation of cell-type-specific inflammatory and metabolic adaptations.

### 4.4 Candidate astrocyte–microglia interactions

LIANA identified several highly ranked candidate interactions in the condition-specific analyses.

Examples included:

- APOE–TREM2
- PSAP–GPR37L1
- APOE–LRP1
- C1QB–LRP1
- APOE–ABCA1

These interactions provide hypotheses for investigating lipid-associated signalling, glial responses and potential intercellular communication following ischemic injury.

The condition-specific results are exploratory and do not establish statistically significant changes in communication between Sham and MCAO.

## 5. Visualisations and Outputs

The repository contains the following analytical outputs:

| Figure | Description                                                                |
| ------ | -------------------------------------------------------------------------- |
| 01     | Per-sample quality-control distributions                                   |
| 02     | UMAP visualisation of Leiden clusters, experimental conditions and samples |
| 03     | Marker gene expression across clusters                                     |
| 04     | Provisional cell-type annotation                                           |
| 05     | Cell-type composition across biological samples                            |
| 06     | Astrocyte and microglia subset UMAP                                        |
| 07     | Astrocyte and microglial marker expression                                 |
| 08     | Astrocyte differential-expression volcano plot                             |
| 09     | Microglial differential-expression volcano plot                            |

Additional tabular outputs include:

- Pseudobulk count matrices.
- Sample metadata.
- PyDESeq2 differential-expression results.
- GSEApy preranked enrichment reports.
- LIANA condition-specific interaction tables.

**Volcano plot note:** Adjusted p-values below 1 × 10⁻³⁰⁰ were capped at 1 × 10⁻³⁰⁰ for visualisation. The corresponding plotted values therefore reach a maximum of 300 on the negative log10 adjusted p-value axis.

## 6. Software and Tools

| Analysis                | Software / Packages            |
| ----------------------- | ------------------------------ |
| Data handling           | Python, NumPy, Pandas, SciPy   |
| Single-cell analysis    | Scanpy, AnnData                |
| Clustering              | igraph (Leiden implementation) |
| Differential expression | PyDESeq2                       |
| Pathway enrichment      | GSEApy                         |
| Cell communication      | LIANA                          |
| Visualisation           | Matplotlib, Scanpy plotting    |
| Volcano annotations     | adjustText                     |

## 7. Repository Structure

```text
astrocyte-microglia-ischemic-stroke/
│
├── README.md
├── requirements.txt
│
├── notebooks/
│   └── astrocyte_microglia_project.ipynb
│
└── GSE174574_project/
    │
    └── results/
        ├── figures/
        │   ├── 01_qc_by_sample.png
        │   ├── 02_umap_clusters_conditions_samples.png
        │   ├── 03_marker_dotplot_by_cluster.png
        │   ├── 04_umap_provisional_cell_types.png
        │   ├── 05_cell_composition_by_sample.png
        │   ├── 06_glial_subset_umap.png
        │   ├── 07_glial_marker_dotplot.png
        │   ├── 08_astrocyte_volcano.png
        │   └── 09_microglia_volcano.png
        │
        ├── differential_expression/
        │   ├── pydeseq2_astrocyte_MCAO_vs_Sham.csv
        │   └── pydeseq2_microglia_MCAO_vs_Sham.csv
        │
        ├── gsea_astrocyte/
        ├── gsea_microglia/
        │
        ├── cell_communication/
        │   ├── liana_sham_all_pairs.csv
        │   ├── liana_sham_astro_microglia.csv
        │   ├── liana_mcao_all_pairs.csv
        │   └── liana_mcao_astro_microglia.csv
        │
        ├── pseudobulk_astrocyte_counts.csv
        ├── pseudobulk_microglia_counts.csv
        ├── pseudobulk_sample_metadata.csv
        ├── cell_counts_and_fractions_by_sample.csv
        └── cluster_marker_scores_for_manual_review.csv
```

The raw sequencing matrices are not duplicated in this repository. They can be obtained directly from the original GEO accession.

## 8. Limitations

This project is an exploratory reanalysis of publicly available data and has several limitations:

1. The analysis includes three biological replicates per experimental condition, limiting statistical power.
2. Cell-type annotation is based on marker expression and manual cluster mapping rather than experimental validation.
3. Cell composition represents proportions of recovered cells, not direct measurements of absolute tissue cell abundance.
4. Differential-expression results are based on sample-level pseudobulk aggregation and should be interpreted in the context of the limited biological replicate number.
5. Pathway enrichment reflects coordinated transcriptional patterns and does not directly measure biochemical pathway activity or metabolic flux.
6. LIANA predictions are based on ligand and receptor expression and do not demonstrate physical interactions or functional signalling.
7. Condition-specific cell communication results are exploratory and have not undergone replicate-aware differential communication testing.

## 9. Reproducibility and Data Availability

The original single-cell dataset is publicly available through NCBI GEO:

[https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE174574](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE174574)

The Jupyter notebook, processed result tables and visualisations are provided in this repository.

The analysis was conducted in Python. PyDESeq2 and GSEApy were used for differential expression and preranked pathway enrichment, respectively.

## 10. Author

**Ayaan Borthakur**

GitHub: [AyB44](https://github.com/AyB44)
