# Smart Mutation Analyzer and Protein Impact Visualizer

This project is a Python-based pipeline for analyzing genomic variants and exploring their possible impact on genes and proteins, with a focus on BRCA1-related mutations associated with breast cancer.

The idea behind the project was to build a more transparent and interpretable workflow that follows the biological process from DNA → RNA → Protein instead of relying only on ready-made annotation tools.

---

## What the project does

* Reads aligned genomic variants
* Maps variants to coding regions (CDS)
* Performs DNA to RNA transcription
* Translates RNA into protein sequence
* Compares reference and mutated proteins
* Classifies mutation types and severity
* Visualizes mutations at gene and protein levels

## Mutation Types Detected

The pipeline identifies:

* Synonymous mutations
* Missense mutations
* Nonsense mutations
* Frameshift mutations

It also estimates mutation severity and predicts potential clinical risk based on the affected region and mutation type.

## Input Files

The pipeline requires:

* Reference chromosome FASTA file
* GTF annotation file
* Variant alignment TSV file

For this project:

* Chromosome 17 was used
* GRCh38 annotation was used
* Variant alignment data was obtained from UCSC Genome Browser tools

## Visualization

The project includes visualization for both gene-level and protein-level mutation mapping.

### Gene-Level Visualization

* Shows mutation positions within coding regions
* Repeated mutations are highlighted as hotspots
* Marker size reflects mutation severity

### Protein-Level Visualization

* Maps amino acid changes on the protein sequence
* Highlights clustered mutations and hotspot regions
* Helps visualize possible functional impact

## Main Concepts Used

* Python
* Computational Biology
* Genomics
* Variant Annotation
* DNA/RNA/Protein modeling
* Data visualization

## Notes

This project was developed mainly for learning and exploration purposes. One of the main goals was to better understand how mutations can affect proteins and how genomic variants can be interpreted computationally.

Instead of depending completely on external annotation tools, several steps such as transcription, translation, and mutation classification were implemented manually to make the pipeline easier to understand and follow.

## Possible Future Improvements

* Support for more chromosomes
* Integration with disease databases
* Protein domain annotation
* Machine learning-based pathogenicity prediction
* Improved interactive visualization
Protein-level visualization
HTML interactive reports
