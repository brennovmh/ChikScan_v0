<p align="center">
  <img width="260" alt="ChikScan" src="assets/report/chikscan_logo.png" />
</p>

<p align="center">
  <a href="https://www.nextflow.io/"><img alt="Nextflow" src="https://img.shields.io/badge/Nextflow-DSL2-23aa62"></a>
  <img alt="Pipeline status" src="https://img.shields.io/badge/status-development-orange">
  <img alt="Container support" src="https://img.shields.io/badge/profiles-docker%20%7C%20conda%20%7C%20singularity%20%7C%20apptainer-blue">
  <img alt="License" src="https://img.shields.io/badge/license-TBD-lightgrey">
</p>

# ChikScan

**ChikScan** is a Nextflow DSL2 pipeline for chikungunya virus (CHIKV)
sequencing analysis. It takes raw FASTQ reads and produces quality-control
reports, alignments, coverage summaries, consensus sequences, variant tables,
nearest-reference genotype/source calls, phylogeny files, and batch HTML/PDF
reports.

The pipeline is built for reproducible CHIKV genomic surveillance workflows,
with sensible bundled reference assets and explicit options for curated local
reference panels.

## Pipeline Summary

ChikScan currently performs:

- samplesheet validation and optional lane merging
- raw and post-trim read QC with FastQC
- read trimming/filtering with fastp
- batch QC aggregation with MultiQC
- CHIKV reference-panel validation
- per-sample best-reference selection by read k-mer matching
- BWA-MEM alignment and SAMtools BAM statistics
- per-base depth, genome breadth, and GFF-derived gene/domain coverage
- masked consensus FASTA generation
- nucleotide variant tables and CDS-overlapping amino-acid mutation tables
- nearest-reference genotype, lineage, and wild/vaccine source assignment
- batch consensus distance matrix and UPGMA Newick tree
- batch HTML/PDF reports with coverage, genotyping, alerts, and phylogeny

## Subway Map

```mermaid
flowchart LR
    FASTQ["FASTQ reads"]:::input
    SHEET["samplesheet.csv"]:::input
    VALIDATE["Validate samplesheet"]:::qc
    MERGE["Merge lanes"]:::qc
    FQC1["FastQC\npre-trim"]:::qc
    FASTP["fastp\ntrim/filter"]:::qc
    FQC2["FastQC\npost-trim"]:::qc
    MQC["MultiQC"]:::qc
    REFPREP["Validate reference panel"]:::ref
    SELECT["Select best reference"]:::ref
    ALIGN["BWA-MEM alignment"]:::align
    BAM["Sorted BAM\nstats"]:::align
    DEPTH["Depth + genome coverage"]:::coverage
    GENE["Gene/domain coverage"]:::coverage
    CONS["Masked consensus"]:::variants
    VCF["VCF + variant tables"]:::variants
    AA["Amino-acid mutations"]:::variants
    GT["Genotype/source call"]:::interpret
    TREE["Batch phylogeny"]:::interpret
    SUMMARY["Sample + batch summaries"]:::report
    REPORT["HTML/PDF report"]:::report
    RESULTS["Results directory"]:::report

    SHEET --> VALIDATE
    FASTQ --> VALIDATE --> MERGE --> FQC1 --> FASTP --> FQC2 --> SELECT
    FQC1 --> MQC
    FASTP --> MQC
    FQC2 --> MQC
    REFPREP --> SELECT --> ALIGN --> BAM --> DEPTH
    DEPTH --> GENE
    DEPTH --> CONS --> VCF --> AA
    CONS --> GT
    CONS --> TREE
    BAM --> SUMMARY
    DEPTH --> SUMMARY
    GENE --> SUMMARY
    VCF --> SUMMARY
    SUMMARY --> REPORT
    GT --> REPORT
    TREE --> REPORT
    MQC --> RESULTS
    REPORT --> RESULTS

    classDef input fill:#f5f5f5,stroke:#555,color:#111;
    classDef qc fill:#e8f4ff,stroke:#2b6cb0,color:#111;
    classDef ref fill:#fff4d6,stroke:#b7791f,color:#111;
    classDef align fill:#efe8ff,stroke:#6b46c1,color:#111;
    classDef coverage fill:#e6fffa,stroke:#2c7a7b,color:#111;
    classDef variants fill:#ffe8ec,stroke:#c53030,color:#111;
    classDef interpret fill:#eafbea,stroke:#2f855a,color:#111;
    classDef report fill:#f0f0ff,stroke:#434190,color:#111;
```

## Quick Start

Run ChikScan with Docker:

```bash
nextflow run . \
  -profile docker \
  --input samplesheet.csv \
  --outdir results
```

Run the bundled lightweight test dataset:

```bash
nextflow run . -profile docker,test
```

Print the built-in help message:

```bash
nextflow run . --help
```

## Requirements

- Nextflow `>=24.04.0`
- One supported software environment:
  - Docker
  - Conda
  - Singularity
  - Apptainer

Docker is the recommended profile for routine local execution:

```bash
nextflow run . -profile docker --input samplesheet.csv --outdir results
```

## Input

ChikScan expects a CSV samplesheet with the following columns:

```csv
sample,fastq_1,fastq_2
sample_1,/path/sample_1_R1.fastq.gz,/path/sample_1_R2.fastq.gz
sample_2,/path/sample_2_R1.fastq.gz,/path/sample_2_R2.fastq.gz
```

For single-end data, leave `fastq_2` empty:

```csv
sample,fastq_1,fastq_2
sample_1,/path/sample_1.fastq.gz,
```

For multiple sequencing lanes, add one row per lane with the same `sample`
name. ChikScan merges lanes before downstream analysis.

## Reference Assets

ChikScan ships with default CHIKV reference files:

- `assets/reference/NC_004162.2.fasta`
- `assets/reference/NC_004162.2.gff`
- `assets/reference/chikv_genotype_references.fasta`
- `assets/reference/chikv_phylogeny_dataset.fasta`

Override references when using a curated local panel:

```bash
nextflow run . \
  -profile docker \
  --input samplesheet.csv \
  --outdir results \
  --reference_fasta references/chikv_panel.fasta \
  --reference_gff references/chikv_panel.gff \
  --genotype_references references/chikv_genotype_panel.fasta \
  --phylogeny_references references/chikv_phylogeny_panel.fasta
```

Genotype reference headers may include machine-readable metadata:

```text
accession|genotype=ECSA|lineage=IOL|source=wild|country=Brazil|year=2024
```

See [Reference Panel](docs/reference_panel.md) for panel contents and
interpretation notes.

## Outputs

The main output directory is organized by batch-level reports, pipeline
metadata, reference-panel outputs, and per-sample result folders:

```text
results/
├── batch_qc/
│   └── multiqc/
├── batch_reports/
│   └── phylogeny/
├── pipeline_info/
├── reference_panel/
└── <sample_id>/
    ├── assembly/
    ├── bam/
    ├── coverage/
    ├── fastq/
    ├── genotyping/
    ├── qc/
    ├── reference_selection/
    ├── summary/
    └── variant_calling/
```

Key files include:

- `batch_reports/chikscan_report.html`
- `batch_reports/chikscan_report.pdf`
- `batch_reports/sample_summary.csv`
- `batch_reports/chikscan_phylogeny.svg`
- `<sample_id>/assembly/*.consensus.fasta`
- `<sample_id>/coverage/*.coverage_summary.csv`
- `<sample_id>/coverage/*.gene_coverage.csv`
- `<sample_id>/genotyping/*.genotype.csv`
- `<sample_id>/variant_calling/*.variants.csv`
- `<sample_id>/variant_calling/*.aa_mutations.csv`
- `batch_qc/multiqc/multiqc_report.html`
- `pipeline_info/execution_report.html`
- `pipeline_info/execution_timeline.html`
- `pipeline_info/software_versions.yml`

See [Output Documentation](docs/output.md) for the full output structure.

## Parameters

### Required

| Parameter | Description |
| --- | --- |
| `--input` | CSV samplesheet with `sample`, `fastq_1`, and `fastq_2` columns. |
| `--outdir` | Output directory. |

### Reference Options

| Parameter | Default | Description |
| --- | --- | --- |
| `--reference_fasta` | `assets/reference/NC_004162.2.fasta` | FASTA reference panel used by downstream CHIKV modules. |
| `--reference_gff` | `assets/reference/NC_004162.2.gff` | GFF annotation used for gene/domain coverage and amino-acid mutation annotation. |
| `--genotype_references` | `assets/reference/chikv_genotype_references.fasta` | Curated FASTA used for nearest-reference genotype assignment. |
| `--phylogeny_references` | `assets/reference/chikv_phylogeny_dataset.fasta` | Reference dataset used for batch phylogeny. |

### Workflow Options

| Parameter | Default | Description |
| --- | --- | --- |
| `--skip_fastqc` | `false` | Skip FastQC before and after trimming. |
| `--skip_fastp` | `false` | Skip fastp trimming/filtering. |
| `--skip_multiqc` | `false` | Skip MultiQC aggregation. |
| `--skip_reference_prep` | `false` | Skip reference panel validation. |
| `--skip_alignment` | `false` | Skip BWA-MEM alignment and BAM processing. |
| `--skip_coverage` | `false` | Skip per-base depth and coverage summary. |
| `--skip_consensus` | `false` | Skip variant calling and consensus FASTA generation. |
| `--skip_genotyping` | `false` | Skip nearest-reference genotype/source assignment. |
| `--skip_phylogeny` | `false` | Skip batch distance-tree generation. |
| `--skip_report` | `false` | Skip final batch HTML/PDF report generation. |
| `--min_consensus_depth` | `10` | Minimum depth required to keep a consensus base unmasked. |
| `--min_phylogeny_breadth_1x` | `0.8` | Minimum 1x genome breadth required to include a sample in phylogeny. |

## Profiles

| Profile | Use case |
| --- | --- |
| `docker` | Recommended local/containerized execution. |
| `conda` | Conda-based execution. |
| `singularity` | Singularity execution on HPC systems. |
| `apptainer` | Apptainer execution on HPC systems. |
| `test` | Uses the bundled samplesheet and test FASTQ files. |

Profiles can be combined:

```bash
nextflow run . -profile docker,test
```

## Documentation

- [Architecture](docs/architecture.md)
- [Output Documentation](docs/output.md)
- [Reference Panel](docs/reference_panel.md)
- [Development Notes](docs/development.md)
- [Changelog](CHANGELOG.md)
- [Citations](CITATIONS.md)

## Current Status

ChikScan is an executable development pipeline. Genotype and source assignment
are implemented as nearest-reference comparisons and depend on the supplied
curated reference FASTA. Phylogeny generation uses the bundled curated CHIKV
dataset by default and excludes low-coverage sample consensuses according to
`--min_phylogeny_breadth_1x`.

## Citation

Please cite ChikScan and the underlying tools used in your analysis. Tool-level
citations are tracked in [CITATIONS.md](CITATIONS.md) and will be expanded as
modules and software versions are finalized.
