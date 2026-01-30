# RNA-Seq-Analysis-Galaxy-Workflow
RNA-Seq Analysis Workflow using Galaxy
1. Data Acquisition & Setup
Download Data: Datasets were sourced from Zenodo.
Upload to Galaxy: Imported the four raw datasets:
SRR1552444, SRR1552445, SRR1552446, SRR1552447
Organism: The analysis is performed on Mus musculus.
2. Quality Control (Tool: FastQC)
Search Tool: FastQC in the Galaxy toolbox.
Input: Upload the raw sequencing files.
Settings: Run with default options.
Outputs: Two files are generated: RAW DATA and WEBPAGE.
Analysis: The Webpage file provides the quality metrics for the specific dataset.
Results sequence_length_distribution, per_tile_quality, per_sequence_quality, per_sequence_gc_content, per_base_sequence_content, per_base_quality, per_base_n_content, duplication_levels,
adapter_content
3. Adapter Trimming (Tool: Trim Galore!)
Search Tool: Trim Galore! in the toolbox.

Input: Select the files previously processed by FastQC.

Settings: * Switch Trimming Settings to Full parameter list.

Enable the Generation of a report file.
Outputs: Two files are generated: REPORT FILE and TRIMMED READS.

Post-Trimming: Perform another FastQC check on the Trimmed Reads to verify improvement.

Results image

4. Read Mapping (Tool: Bowtie2)
Input: Use the Trimmed Reads.

Settings:

Write aligned reads: Yes
Reference Genome: Mouse: mm10
Analysis Mode: Full parameter list
Output SAM file: Yes
Suppress SAM header: Yes
Save mapping statistics: Yes
Outputs: Three files are generated: *ALIGNMENT READS, **ALIGNMENTS, and *MAPPING STATS.

Batch Processing: Repeat this procedure for all 4 raw datasets (using the multimedia option to upload multiple files).

Results image

5. Read Quantification (Tool: featureCounts)
Input: Results from the Bowtie2 alignment.
Settings:
Gene Annotation File: Use featureCounts built-in.
Advanced Options: Enable Include multimapping reads (-M) and Include overlapping reads (-O).
Outputs: Two files are generated: COUNTS and SUMMARY.
Batch Processing: Repeat for all 4 datasets to generate counts for each.
Results image
6. Differential Expression Analysis (Tool: DESeq2)
Factor Name: LUMINAL-CELLS-VIRGIN-18DP
Factor Level 1 (VIRGIN): Upload featureCounts results for SRR1552444 and SRR1552445.
Factor Level 2 (18DP): Upload featureCounts results for SRR1552446 and SRR1552447.
Advanced Options: * Go to Output Options -> Output Selector.
Check the box for Output normalized counts.
Outputs: Three files are generated: *RESULT FILE, **PLOTS, and *NORMALISED COUNTS FILE
Results image, image, image, image, image
Author : Rupali Choudhary
Btech Biotechnology Shoolini University
