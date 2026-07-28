

# clinvar-diabetes-panel-project$$

# ClinVar Variant Analysis: Monogenic & Autoimmune Diabetes Gene Panel

## Problem Statement

Type 1 and monogenic diabetes involve distinct but sometimes overlapping genetic mechanisms, and searches for "type 1 diabetes" in ClinVar return variants scattered across genes with very different levels of evidence. This project catalogs and characterizes **Pathogenic** and **Likely pathogenic** single nucleotide variants in three genes implicated in diabetes — **INS**, **HNF1A**, and **CTLA4** — covering insulin production (INS), monogenic diabetes of the young / MODY3 (HNF1A), and autoimmune dysregulation (CTLA4). The dataset is pulled from ClinVar, filtered to germline classifications of Pathogenic or Likely pathogenic and variant type "single nucleotide variant," to ensure high-confidence, well-reviewed entries rather than the much larger pool of Uncertain Significance variants. The goal is a clean summary of variant counts, molecular consequences, and review-status confidence per gene, laying groundwork for later analysis (e.g. expanding to additional genes, VUS variants, or cross-referencing with GEO expression data).

**Explicitly out of scope:** all genomic data, all diabetes-associated genes, Uncertain Significance / Benign variants, and non-SNV variant types (deletions, duplications, indels) — these may be added as a future extension but are not part of this initial pass.

## Data Source

- **Database:** [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/) (NCBI)
- **Genes:** INS, HNF1A, CTLA4
- **Filters applied:**
  - Germline classification: Pathogenic, Likely pathogenic
  - Variation type: Single nucleotide variant
- **Retrieved:** [add date you downloaded the data]
- **Format:** CSV export via ClinVar's Download button

## Project Structure

```
├── data/               # Raw and filtered ClinVar CSV exports
├── notebooks/          # Exploratory analysis
├── scripts/            # Data cleaning / summary generation
├── README.md
```

## Output

A summary table of variants per gene, broken down by classification (Pathogenic vs. Likely pathogenic), molecular consequence (missense, nonsense, frameshift, etc.), and review status (star rating).

## Status

🚧 Early scoping stage — data collected, analysis not yet started.
