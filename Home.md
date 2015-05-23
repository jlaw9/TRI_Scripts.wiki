Protocol 1.0 Bioinformatics Pipeline Overview
=============================================

Jeff Law – jlaw@childhooddiseases.org

11/22/2014

## Goal
Find significant variants from a cohort with a similar
phenotype.

![](https://github.com/jlaw9/TRI_Scripts/wiki/media/sample_workflow.png)

![](https://github.com/jlaw9/TRI_Scripts/wiki/media/project_workflow.png)

**Steps / Scripts / Status**

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Step**                                        **Description**                                                                                                                                                                                 **Status**   **Inputs / Outputs**                                                       **Needs**
                                                                                                                                                                                                                                                                                                                                          
  ----------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ------------ -------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------
  1) QCRunTransfer Plugin                        Protocol 1.1 - This plugin manages pushing runs from Proton servers to analysis servers and setting up project directory folder structure                                                       100%         Input: Single run                                                          
                                                                                                                                                                                                                                                                                                                                          
  QC_samle.py                                                                                                                                                                                                                                                 Output: Data copied to proper location and is started in the QC process.   
                                                                                                                                                                                                                                                                                                                                          

  2) runTVC_Cov.sh                              Protocol 1.2 - This script runs variant caller and Coverage Analysis plugin on a BAM file. Run automatically by Step 3.                                                                         100%         Input: BAM                                                                 
                                                                                                                                                                                                                                                                                                                                          
                                                                                                                                                                                                                                                               Output: VCF / XLS                                                          
                                                                                                                                                                                                                                                                                                                                          

  3) QC_merge_sample.sh                        Protocols 1.3 & 1.4 - These scripts generate QC metrics for each run in a sample and does all the pairwise comparisons between runs.                                                            90%          Input: Sample folder                                                       Need to incorporate test if variant is found in multiple runs.
                                                                                                                                                                                                                                                                                                                                          
  QC_generateSheets.py                                                                                                                                                                                                                                        Output: QC stats / XLS 3x3 tables                                          
                                                                                                                                                                                                                                                                                                                                          

  4) merger.py                                   Protocol 1.5 - These scripts manage merging a set of passing runs, rerunning TVC / Cov analysis and then generating per run variant coverage info using hotspot. Run automatically by Step 3.   80%          Input: list of runs                                                        The “hotspot” script should be able to work at the run or sample level.
                                                                                                                                                                                                                                                                                                                                          
  cleanup.py                                                                                                                                                                                                                                                   Output: Merged data with coverage, QC, and coverage information            
                                                                                                                                                                                                                                                                                                                                          
  false_positive_check.sh                                                                                                                                                                                                                                                                                                               
                                                                                                                                                                                                                                                                                                                                          

  5) generate_Master_HS.py                     > Protocol 2.1 - This script takes the final sample data and prepares the data matrix for the project                                                                                           > 50%        > Input: list of samples                                                   We need to have this script work at sample and project levels. Currently runs on Wales data. Would need to automate for all datasets.
                                                                                                                                                                                                                                                               >                                                                          
  runTVC_w_HS.sh                                                                                                                                                                                                                                             > Output: Matrix                                                           
                                                                                                                                                                                                                                                                                                                                          
  generate_Datamatrix.py                                                                                                                                                                                                                                                                                                                 
                                                                                                                                                                                                                                                                                                                                          

  6) filter_and_annovar.sh                     > Protocol 2.1 - This script takes the variants lists and provides [Annovar](#Annovar) annotations                                                                                              > 50%        > Input: list of samples                                                   Currently runs on Wales data. Would need to automate for all datasets.
                                                                                                                                                                                                                                                               >                                                                          
                                                                                                                                                                                                                                                               > Output: summary statistics / variant lists                               
                                                                                                                                                                                                                                                                                                                                          

  Additional downstream filtering / annotation.
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Protocols Overview

Protocols 1.1 - 1.5 describe the what, how, and why of each script and
step in preparing samples for analysis and contain some simple examples
of how to run each script. The protocol “Automated Pipeline” describes
how protocols 1.1 - 1.5 are automated and includes instructions of how
to run the automated scripts.

See [Appendix I](#AppendixI) for the IP addresses of each server.

All protocols are listed below with a link and a short description.

[QCRunTransfer Plugin](QCRunTransfer_Plugin.docx): **Organize and QC the
Runs of a Sample**

[**Bioinformatics Glossary:**](Bioinformatics_Glossary.docx) **Important
Bioinformatics Terms** - Description of important bioinformatics tools
and terms. Many of the terms such as [amplicon](#Amplicon) have a short
description (if you hover your mouse over them) and have a link to their
description.

[**Automated Pipeline**](Automated_Scripts.docx)***:*** **JSON File
Usage Overview** - Description of how the JSON files are used to
automate running protocols 1.1-1.5 and how to run the automated scripts
for protocols 1.2 - 1.4. Also includes instructions of how to generate
the master QC spreadsheet (see [step 4](#step4)).

[**Protocol 1.1:**](1_1_Organize_Sequencing_Files.docx) **Organize
Sequencing Output Files** - De-convolute the sequencing data. Start here
to transfer sequencing runs from the proton or pgm server to an
analysis-devoted server. The files are then ready for the automated
pipeline.

[**Protocol 1.2**](1_2_TVC_and_Coverage_Analysis.docx)***:*** **Run TVC
and Coverage Analysis -** In preparation for the quality control.

[**Protocol 1.3:**](1_3_QC_Run.docx) **QC Individual Sequencing Runs** -
Quality control the sequencing output to ensure the quality of
individual sequencing runs.

[**Protocol 1.4:**](1_4_QC_Compare_Runs.docx) **QC Multiple Runs of the
Same Sample** - Compare the sequencing runs of the same sample to each
other by generating a 3x3 variant comparison table.

[**Protocol 1.5:**](1_5_Merge_Runs.docx) **Merge All Runs of a
Sample** - Merge all of the quality or ‘passing’ runs of a sample. This
step must be done manually.

[**Protocol 2.1.1:**](Analyze_Germline_Variants_Protocol.docx) **Analyze
Germline Variants Protocol** - Pool all of the variants of each sample
to find common variants among them. Then run different analyses such as
finding the non-synonymous or disease causing mutations. (30% finished)

[**Protocol 2.1.2:**](Analyze_Somatic_Variants_Protocol.docx) **Analyze
Somatic Variants Protocol** - Filtering before/after annotation to reach
a final list of true somatic variants. Part 1 applies to cases where we
have matched normal-tumor run data. Part 2 applies to cases where we
have only tumor data available.