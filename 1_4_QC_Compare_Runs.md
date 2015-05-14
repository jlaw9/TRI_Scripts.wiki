**Protocol 1.4 QC Multiple Runs of the Same Sample**

Jeff Law – jlaw@childhooddiseases.org

Özlem Yilmaz – oyilmaz@childhooddiseases.org

11/08/2014

***Goal:*** Generate the 3x3 QC table to determine whether 2 individual
runs should be merged or not.

To accomplish this goal, we will compare the HET (heterozygous) and HOM
(homozygous) calls in one run to see if they are to an almost exclusive
degree replicated in each successive run. If one run has an excess of
unique variants, this would suggest a compromise in the sequencing
quality for an individual run due to either a chemistry failure or a
contamination event anywhere along the process from sample preparation
to library preparation to emulsion PCR and would support the run being
eliminated.

The end product is a 3-row by 3-column contingency table displaying the
genotypes WT (wild type), HET and HOM for Run 1 in the rows and the
corresponding genotypes for Run 2 in the columns (See Table 1 for an
example). The cells are then populated with the values corresponding the
genotype overlaps. The goal is to have as many bases fall along the
diagonal, which indicates concordance between the individual runs.
Off-diagonal cells represent discordant genotypes and inform the level
of error between runs 1 and 2.

In the table 1 example, if Run1 were normal and Run2 were tumor, then
everything off diagonal on the normal side (shaded in gray) would be
considered error. In this case, the error count would be 2. If Run1 and
Run2 were the same type of run (i.e. both germline, normal-normal, or
tumor-tumor), then the error count would be everything off diagonal
(colored red). In this case, the error count would be 6.

  -----------------------------------------------------
  > **Run 1**   **Run 2**
                
  ------------- ----------- ------- ----- ----- -------
                

                WT
                

                HET
                

                HOM
                

                Sum:
                
  -----------------------------------------------------

  : Table 3

*Table 1 - Example 3x3 table comparing the variants of two runs.*

***Protocol Overview:*** **(Part 1)** Begin with the variant (VCF) files
of two runs of the same sample. In order to correctly compare the
variants of the two samples, any positions that don’t pass the 30x
cutoffs for [amplicon](#Amplicon) coverage and bp depth of coverage are
filtered out of each [VCF](#VCF) file. The filtered VCF files of the two
runs are then merged to generate a [hotspot](#Hotspot) file.

**(Part 2)** Use the hotspot file to re-run TVC on both run’s
[BAM](#BAM) files, and then compare the genotypes at each variant listed
in the hotspot file. This method ensures that only eligible bases, or
bases that have sufficient coverage in both BAM files, will be compared.
Compare the two new VCF files from the common hotspot and generate the
3x3 table.

**(Part 3)** After generating the different Assess the quality of a run
by comparing whether the 3x3 table generated has a passing See Figure 1
for a flow chart of this process.

***Script overview:*** The script
[*QC\_2Runs.sh*](https://github.com/dyermd/legos/blob/master/scripts/QC/QC_2Runs.sh)
takes as input two runs of the same sample, outputs the 3x3 table
metrics described above.
[*QC\_Sample.sh*](https://github.com/dyermd/legos/blob/master/scripts/QC/QC_sample.sh)
(described in protocol 1.3) finds all of the different runs of a sample
and calls *QC\_2Runs.sh* for every combination of runs in the sample.
The steps outlined in [protocol 1.1](1_1_Organize_Sequencing_Files.docx)
“Organize the Data” and [protocol
1.2](1_2_TVC_and_Coverage_Analysis.docx) “Run TVC and Coverage Analysis”
should have already been completed before beginning the QC protocols or
scripts.

All of the QC scripts can be found on [GitHub](#Github) at
<https://github.com/dyermd/legos/tree/master/scripts/QC>. GitHub
contains the most up-to-date versions of the scripts.

**Sample Call: Use the -h or --help option to display help and a
description of each option.**

*bash QC\_2Runs.sh *

*--run\_dirs sample1/run1 sample1/run2*

*--output\_dir sample1/QC*

*--json\_out sample1/QC/QC.json*

*--project\_bed project.bed*

*--amp\_cov\_cutoff 30*

*--json\_paras tvc\_germline\_parameters.json
tvc\_germline\_parameters.json*

*--depth\_cutoff 30 30 *

*--gt\_cutoffs .2 .8 .2 .8 (if both runs are germline) *

***Part 1: Filter Low Coverage From Runs and Generate the Hotspot
File***

***Optional Exome Step:*** If the BAM files are full exome data, you may
want to analyze only the chromosome 1 data to save time and space. To
extract the chromosome 1 data only from the bam file, use samtools view.
To extract the chromosome 1 variants from the vcf file output by TVC in
step 2, use grep. To extract chromosome 1 amplicons or positions from
the project’s BED file, use grep.

*samtools view -b Sample.bam "chr1" \> chr1\_Sample.bam*

*grep -v "\^\#" Sample.vcf | grep -P "\^chr1\\t" \> chr1\_Sample.vcf*

*grep -P "\^\$chr1\\t" Project.bed \> chr1\_Ampliseq\_Exome.bed*

These files containing only chromosome 1 data would then be used for the
rest of the protocol.

***Step 1:*** Filter the VCF files from both runs by removing the
following: multi-allelic variant positions (i.e. reference allele is G,
and two alternate alleles C,T are found at that position. These are
dismissed as sequencing artifacts); duplicate variants (i.e. the same
variant listed twice); variants where the total number of reads covering
the position is \< 30. If flow based depth scores are available,
*QC\_Filter.py* will use those as they are considered more accurate by
TS. Otherwise filter using the base space depths.

*python QC\_Filter.py Run1.vcf Depth\_Cutoff=30 \> Run1\_filtered.vcf*

*python QC\_Filter.py Run2.vcf Depth\_Cutoff=30 \> Run2\_filtered.vcf*

***Step 2:*** Merge the two filtered VCF files using vcf-merge. The
merged vcf file will be used to create the hotspot file after we remove
variants in amplicons that don’t meet the 30x cutoff.

*vcf-merge Run1\_filtered.vcf Run2\_filtered.vcf --remove-duplicates \>
filtered\_merged.vcf*

***Step 3:*** Filter out any amplicons with \< 30x coverage in either
run using [awk](#awk). If an amplicon of either run does not meet the
30x coverage then it will be removed from the run comparison.

\#COVERAGE\_CUTOFF=30

*awk 'BEGIN{FS=OFS="\\t";} {if (\$10 \>= 30) {
printf("%s\\t%s\\t%s\\t%s\\t%s\\n", \$1, \$2 - 1, \$3, \$4, \$5); }}'
Run1.amplicon.cov.xls \> run1\_subset.bed*

> *awk 'BEGIN{FS=OFS="\\t";} {if (\$10 \>= 30) {
> printf("%s\\t%s\\t%s\\t%s\\t%s\\n", \$1, \$2 - 1, \$3, \$4, \$5); }}'
> Run2.amplicon.cov.xls \> run2\_subset.bed*
>
> *bedtools intersect -a run1\_subset.bed -b run2\_subset.bed -u -f
> 0.99 \> Overlap\_subset.bed*

***Step 4:*** Subset out any unwanted bases or genes from the project
BED file (A and B). Then merge the amplicons of the resulting BED file
to calculate the total possible bases available (C). The total possible
bases will be used later (part 2, step 10) to calculate the % of
available bases for this run comparison.

A.  Intersect the CDS bed file (optional).

*bedtools intersect -a Ampliseq\_Exome.bed -b CDS.bed \> CDS\_
Ampliseq\_Exome.bed*

-f .99 option is not used here because the begin and end pos of the CDS
region will not match up with the project bed file (it has intronic
regions)

A.  Intersect another bed file with certain genes removed (optional).
    For example, in the Radiogenomics study, we removed the MUC16 and
    ZNF717 genes.

    *bedtools intersect -a Radiogenomics.bed -b
    Subset\_file\_excluding\_MUC16\_ZNF717.bed -u -f 0.99\>
    Radiogenomics\_without\_MUC16\_ZNF717.bed *

B.  Sort and merge the bed file (after A and B) because some amplicons
    have overlapping areas that would be counted twice otherwise. Add up
    the all of the end positions of each amplicon and subtract the start
    positions to get the total number of bases listed in the BED file.

    *bedtools sort -i Ampliseq\_Exome.bed | bedtools merge -i \>
    sorted\_merged\_Ampliseq\_Exome.bed*

*total\_possible\_bases = \`awk -F'\\t' 'BEGIN{SUM=0}{ SUM+=\$3-\$2
}END{print SUM}' sorted\_merged\_Ampliseq\_Exome.bed\`*

***Step 5:*** Intersect the Overlap\_subset.bed from part 1 step 3 with
the bed file resulting from part 1 step 4 to ensure that if any bases or
genes were removed in step 4, they will not be considered as part of the
3x3 table.

*bedtools intersect -a Overlap\_subset.bed -b intersected.bed \>
Overlap\_intersected\_subset.bed*

***Step 6:*** Intersect the Overlap\_intersecteted\_subset bed file with
the merged vcf file to get only variants from amplicons that have \>=
30x coverage.

*bedtools intersect -a filtered\_merged.vcf -b
Overlap\_intersected\_subset.bed \> filtered\_merged\_intersect.vcf*

***Step 7:*** Create the hotspot file by running tvcutils using the
prepare\_hotspots option on the filtered merged vcf file that has the
variants found in at least one of the runs.

> *tvcutils prepare\_hotspots -v filtered\_merged\_intersect.vcf -o
> Hotspot.vcf -r hg19.fasta -s on -a on*

***Part 2: Run TVC and Samtools Depth to Generate the 3x3 Table***

***Step 1:*** Run TVC on each run’s BAM file using as input the hotspot
file from part 1, step 7. TVC will give the variant status at each
position listed in the input hotspot file even if the variant was
previously filtered because of strand bias or not enough coverage.

> */results/plugins/variantCaller/variant\_caller\_pipeline.py \\*
>
> *--input-bam bam\_file1.bam \\*
>
> *--reference hg19.fasta \\*
>
> *--output-dir vcf1\_tvc\_out \\*
>
> *--region-bed \$PROJECT\_BED \\*
>
> *--parameters-file germline\_high\_stringency\_pgm.json \\*
>
> *--hotspot-vcf final\_Hotspot.vcf.gz \\*
>
> *--primer-trim-bed \$PROJECT\_BED \\ (for Ampliseq only)*
>
> *--primer-trim-bam=vcf1\_tvc\_out/PTRIM.bam \\ (for Ampliseq only)*
>
> *--bin-dir /results/plugins/variantCaller \\*
>
> *\> vcf1\_tvc\_out/log.out *

*/results/plugins/variantCaller/variant\_caller\_pipeline.py \\*

> *--input-bam bam\_file2.bam \\*
>
> *--reference hg19.fasta \\*
>
> *--output-dir vcf2\_tvc\_out \\*
>
> *--region-bed \$PROJECT\_BED \\*
>
> *--parameters-file germline\_high\_stringency\_pgm.json \\*
>
> *--hotspot-vcf final\_Hotspot.vcf.gz \\*
>
> *--primer-trim-bed \${PROJECT\_BED} \\ (for Ampliseq only)*
>
> *--primer-trim-bam=vcf2\_tvc\_out/PTRIM.bam \\ (for Ampliseq only)*
>
> *--bin-dir /results/plugins/variantCaller \\*
>
> *\> vcf2\_tvc\_out/log.out*

***Step 2:*** Intersect the hotspot file from part 1, step 7 with the
generated vcf files using vcf-isec to ensure only the variants that are
listed in the hotspot file will be used.

> *vcf-isec -f VCF1\_from\_Hotspot.vcf.gz final\_Hotspot.vcf.gz \>
> VCF1\_Intersect\_Hotspot.vcf*
>
> *vcf-isec -f VCF2\_from\_Hotspot.vcf.gz final\_Hotspot.vcf.gz \>
> VCF2\_Intersect\_Hotspot.vcf*

***Step 3:*** Remove the duplicate variants and variants with not enough
coverage using the same method described in part 1, step 1 from the VCF
files of part 2, step 2. The VCF files are now ready to be compared.

> *python QC\_Filter.py VCF1\_Intersect\_Hotspot.vcf Depth\_Cutoff=30 \>
> VCF1\_Final.vcf *
>
> *python QC\_Filter.py VCF2\_Intersect\_Hotspot.vcf Depth\_Cutoff=30 \>
> VCF2\_Final.vcf*

***Step 4:*** Calculate the total number of eligible bases available
from both of the runs. We will use the total eligible bases to find the
error rate (error count / total eligible bases) as well as the %
available bases (total eligible bases / total possible bases) for this
3x3 comparison. The % available bases and the error rate will give us a
way to compare the QC tables with each other.

Run *samtools depth* using the Overlap\_intersected\_subset.bed file
(from part 1, step 5) and the primer trimmed bam file (from Part 1, Step
3) in order to find the depth of coverage for each base in the overlap
subset (Will be used to find the total number of eligible bases).

*echo "Run1\_PTRIM.bam" \> depths\_files *

*echo "Run2\_PTRIM.bam" \>\> depths\_files *

*samtools depth -f depths\_files -b Overlap\_intersected\_subset.bed \>
Both\_Runs\_depths*

*Total eligible bases = \` awk '{ if (\$3 \>= 30 && \$4 \>= 30) printf
‘.’}' Both\_Runs\_depths | wc -c\` *

***Step 5:*** Compare the genotypes of the variants of both VCF files
using the following thresholds:

> *python QC\_Compare\_VCFs.py \\*
>
> *--vcfs \$VCF1 \$VCF2 \\*
>
> *--jsons Run1.json Run2.json \\*
>
> *--gt\_cutoffs wt\_cutoff1 wt\_cutoff1 wt\_cutoff2 wt\_cutoff2 \\*
>
> *--bases \$total\_elibigle\_bases \$total\_possible\_bases \\*
>
> *--out\_csv matched\_variants.csv \\*
>
> *--json\_out results\_QC.json*

Tumor: \< 0.1 WT

[0.1, 0.7) HET

\>=0.7 HOM

Normal / Germline: \< 0.2 WT

[0.2,0.8) HET

\>= 0.8 HOM

Variants with an alternate allele frequency (i.e. alt depth / ref depth)
below 0.2 (0.1 Tumor) are labeled as wild type, above 0.8 (0.7 Tumor) as
the homozygous, and between 0.2 and 0.8 as heterozygous.

Store the genotype information of each variant in the
matched\_variants.csv file and store the totals of each genotype change
(i.e. Het changed to Hom, WT changed to Hom etc.) in the each sample’s
QC JSON file (results\_QC.json).

***Step 6:*** Finally, generate the QC spreadsheet containing a 3x3
table using the GT totals listed in each sample’s QC JSON file. (See
Table 1 for an example 3x3 table).

> *python2.7 QC\_generateSheets.py -q -p /path/to/project/dir*

The script *QC\_generateSheets.py* searches through the project
directory given and finds all of the QC JSON files containing the 3x3
table metrics for each sample in the project. The 3x3 tables are then
printed in the correct format to an XLSX spreadsheet.

***Part 3: Interpret the 3x3 Table Error Metrics ***

***Part 3 Overview:*** The 3x3 table error metrics become more helpful
and

The error rate facilitates the comparison of different 3x3 table for a
project because the ratio of error count / total bases evaluated will
account for runs which have lower bases sequenced, and therefore lower
error counts. As more samples are sequencing and more 3x3 tables are
generated, you will gain a better understanding of what a normal error
rate is, and which error rates are beyond acceptable.

Using the generated tables, we can now assess if both of the runs are
good. Because the two bam files were generated from sequencing runs of
the same sample, technically, the only differences in variants should be
from sequencing errors. The error rate, or the total number of bases off
of the diagonal (i.e. HET to WT) divided by the total number of bases,
will give us a good idea of how well the two runs match up.

If the error rate is within an acceptable range, the bam files can be
merged and treated as a single run. If the error rate is high, examine
the individual vcf files to see how different the allelic frequencies
are or if there are many variants found in one vcf file that were
filtered out of the other because of not enough depth coverage.

The following metrics will be added to the QC spreadsheet to compare QC
error metrics with the other QC metrics to more easily adjudicate the
quality of a run.

1.  3x3 Run Pair

2.  Total bases evaluated, (\>=30x in both runs)

3.  % Available Bases

4.  3x3 QC observed error counts

5.  3x3 QC error rate

6.  Z-score error rate

***Step 1:*** For each run of a sample, decide which combination to
display in the QC table, use the following method:

-   Generate all normal-normal, tumor-tumor and normal-tumor
    combinations

-   Among all normal-tumor (N-T) runs, identify the combination that has
    the lowest error rate

-   Check the total available bases from the QC table. The combination
    passes if total the total available bases is at least 50%.

-   Check individual run metrics from the N-T pair to see if they pass
    (metrics such as; median read coverage, TsTv and Het/Hom ratios)

-   If the best normal-tumor pair identified also passes individual run
    criteria, assign the normal and tumor runs from this pair as REF

-   If not, look at the second best normal-tumor pair and repeat the
    steps

    *QC\_stats.py* script will go through each sample and run directory
    to match each run’s QC metrics with their 3x3 table error rate
    metrics.

    An example scenario, where we have 2 normal and 3 tumor runs from a
    sample, is provided below. According to Table 2, the best N-T pair
    is Run2 vs Run4. However, the total available bases is low for this
    combination (compared to the other combinations). Also, Run 4 has
    very low median read coverage in Table 1. Therefore, we cannot
    designate Run4 as REF tumor run.

    The min accepted median read coverage is 100 (both for normal and
    tumor data). The min no of bases required to pass a run is 60% of
    the total available bases (see step 2-a in Part 2)

    The next best N-T pair in Table 2 is Run2 vs Run3. This pair has
    high no of available bases reported in Table 2. Also, the metrics
    reported for Run 2 and Run 4 in Table 1 are also passing. Therefore,
    we can proceed with assigning Run2 as Normal REF and Run4 as Tumor
    REF.

  ------------------------------------------------------------------------------------------------
  Runs of a sample   Normal (N) vs Tumor (T)   Median read coverage overall   TsTv   \#HET/\#HOM
                                                                                     
  ------------------ ------------------------- ------------------------------ ------ -------------
  Run 1              N                         85                             2.21   2.78
                                                                                     

  Run 2              N                         124                            2.3    2.70
                                                                                     

  Run 3              T                         126                            2.13   2.69
                                                                                     

  Run 4              T                         8                              2.49   1.51
                                                                                     

  Run 5              T                         9                              2.5    1.55
                                                                                     
  ------------------------------------------------------------------------------------------------

*Table 1*

  ---------------------------------------------------------------------------------------------------------------------------------
  **3x3 N-T pair**   **Normal (N) vs Tumor (T)**   **Total available bases**   **Observed error count**   **Observed error rate**
                                                                                                          
  ------------------ ----------------------------- --------------------------- -------------------------- -------------------------
  Run1 vs Run2       N-N                           321,299                     3                          9.34E-04
                                                                                                          

  Run1 vs Run3       N-T                           313,798                     4                          1.27E-03
                                                                                                          

  Run1 vs Run4       N-T                           136,689                     1                          7.32E-04
                                                                                                          

  Run1 vs Run5       N-T                           135,868                     1                          7.36E-04
                                                                                                          

  Run2 vs Run3       N-T                           357,084                     3                          8.40E-04
                                                                                                          

  Run2 vs Run4       N-T                           197,596                     0                          0
                                                                                                          

  Run2 vs Run5       N-T                           197,511                     2                          1.01E-03
                                                                                                          

  Run3 vs Run4       T-T                           184,651                     4                          2.17E-03
                                                                                                          

  Run3 vs Run5       T-T                           184,325                     6                          3.26E-03
                                                                                                          

  Run4 vs Run5       T-T                           215,253                     3                          1.39E-03
                                                                                                          
  ---------------------------------------------------------------------------------------------------------------------------------

*Table 2*

***Step 2:*** Total bases evaluated - See part 2 step 4.

A subset BED file will be created for each run to include Amplicons that
have at least 30 reads assigned to them. The last two columns in
amplicon.cov.xls/target.cov.xls file (from coverage analysis plugin
output) are forward and reverse reads assigned. These two columns will
be added to obtain the total no of reads assigned to each
Amplicon/target. Any interval whose total read count is equal to or
greater than 30 will be written into the subset BED file.

*samtools depth* will then be applied to count the \# of bases
evaluated.

*samtools depth –b subset.bed run1.bam \> run1\_depths*

*samtools depth –b subset.bed run2.bam \> run2\_depths*

Now find the number of bases that have a depth of \>= 30 (for normal and
tumor) at each position listed in the subset.bed file.

*Total bases evaluated = paste run1\_depths run2\_depths | awk '{ if
(\$2 \>= 30 && \$6 \>= 30) printf ‘.’ }' | wc -c*

***Step 3:*** Calculate the % Available Bases (See Part 2, Step 1 for
calculating the total expected bases).

*% Available Bases = total bases evaluated / total expected bases*

The % available bases metric gives a better perspective to the 3x3
table. If the % available bases is too low (i.e. \< 50%), then one of
the run’s being compared was likely a failed run, and the 3x3 table will
be less helpful. If the % available bases is high,

***Step 4:*** Calculate the 3x3 QC observed error counts.

If Run1 and Run2 are the same type of run (i.e. both germline,
normal-normal, or tumor-tumor), then the error count would be everything
off diagonal (colored red). In this case, the error rate would be 6. If
Run1 is normal and Run2 is tumor, then everything off diagonal on the
normal side (shaded in gray) is considered error. In this case, the
error count would be 2.

  -----------------------------------------------------
  > **Run 1**   **Run 2**
                
  ------------- ----------- ------- ----- ----- -------
                

                WT
                

                HET
                

                HOM
                

                Sum:
                
  -----------------------------------------------------

  : Table 3

*Table 1 - Example 3x3 table comparing the variants of two runs.*

***Step 5:*** Calculate the 3x3 QC error rate.

*Error rate = error count / total bases evaluated*

The error rate facilitates the comparison of different 3x3 table for a
project because the ratio of error count / total bases evaluated will
account for runs which have lower bases sequenced, and therefore lower
error counts. As more samples are sequencing and more 3x3 tables are
generated, you will gain a better understanding of what a normal error
rate is, and which error rates are beyond acceptable.

Choose a cutoff value for the Error Rate. For Einstein, a run fails if
the err rate is \< 3e-5. For Radiogenomics, the cutoff is 2e-4.

***Step 6:*** Calculate the Z-Score error rate.

*z-score = (err rate - mean error rate) / standard deviation *

The Z-Score is a score based on standard deviation that basically tells
us how different this error rate is from the other error rates observed.
QC\_stats.py calculates it by taking the current comparison’s error
rate, subtracting the mean error rate of all of the same type of run
comparisons (i.e. if the current comparison is tumor-normal, then the
tumor-normal mean error rate), and dividing by the standard deviation of
the error rates of the same type of run comparison.

Choose a cutoff value for the Z-score.

