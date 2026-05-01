Project: Smart Mutation Analyzer & Protein Impact Visualizer
📌 Description

This project analyzes genomic variants to assess their functional impact on genes and proteins. It uses a TSV file extracted from the UCSC Genome Browser (aligned to GRCh38) as input data.

The pipeline is divided into two main components:

Variant Annotation (Esraa’s module):
Processes genomic variants and extracts key information such as mutation severity, clinical significance, amino acid changes, and genomic regions.
Protein & Gene Impact Analysis (Menatalla’s module):
Builds on the annotated data to analyze how mutations affect protein and gene-level chemical properties. The results are visualized through interactive HTML outputs, including gene and protein maps.

This project demonstrates an integrated understanding of the central dogma (DNA → RNA → protein) and the biological consequences of genetic mutations.

Requirements
Python
Plotly
OS 

Install Plotly using:
pip install plotly

Usage
Ensure all required input files are in the same directory.
Run the combined pipeline (both Esraa’s and Menatalla’s modules).
Note:
Esraa’s module can run independently.
Menatalla’s module requires the output from Esraa’s module.

Output
Annotated mutation data
Gene-level visualization
Protein-level visualization
HTML interactive reports