**Protocol 1.3 QC Individual Sequencing Runs**

Jeff Law – jlaw@childhooddiseases.org

Özlem Yilmaz – oyilmaz@childhooddiseases.org

01/28/15

***Goal:*** Assess the quality of a sequencing run by gathering or
generating important run metrics about that run (Parts 1 & 2
respectively). All of the metrics listed in this protocol are useful to
assess the quality of a run, not just the hard cutoffs we use. For that
reason, the goal is to generate a spreadsheet containing all of the
necessary or useful information about a run to be compared and analyzed
together.

***Protocol Overview:*** Here we outline the metrics used to determine
the quality of a sequencing run and the methods and process of how to
compute them. The main metric cutoffs we use to indicate a failed run
are 1) % expected median read length \< 85% for PGM runs or \< 70% for
Proton runs (Part 2, step [4](#Part2_pool)), 2) the % of amplicons at +-
10 bp with \< 50% 30x coverage (Part 2, step [2](#expRL)) and 3) any
pool found with \< 50% median 30x coverage (Part 2, step
[6](#ampCov10)). If the run passes all of those cutoffs, we can further
assess a run’s quality by comparing it with other the sequencing runs of
the same sample (If there are any; [Protocol
1.4](1_4_QC_Compare_Runs.docx) “QC Compare Runs”, where applicable).
Figure 1 gives an outline of the pass/fail process for the whole QC
process.

In this protocol, we also discuss many other important metrics that will
serve as a reference or a guide to help us understand where in the
sequencing process things could’ve gone wrong (i.e., library prep, PCR,
sequencing, etc.).

***Script Overview:***
[*QC\_getRunInfo.sh*](https://github.com/dyermd/legos/blob/master/scripts/QC/QC_getRunInfo.sh)
gathers the sequencing info from the pdf (Part 1, Step 2, option 2), and
generates the run metrics (Part 2). All of the metrics collected or
generated are stored in each run’s [JSON](#JSON) file (See
[Automated\_Scripts.docx](Automated_Scripts.docx) for a description of
our use of JSON files to automate the pipeline). An excel spreadsheet
containing the run metrics of every run that has been pushed through the

QC pipeline up to this point can be generated using the python script
[QC\_generateSheets.py](https://github.com/dyermd/legos/blob/master/scripts/QC/QC_generateSheets.py).

***Background:*** The Torrent Suite (TS) report gives various coverage
metrics such as amplicon coverage, total bp generated from the run, mean
read length, and amplicon coverage per pool. These coverage metrics are
necessary to assess whether or not the sequencing performed by the PGM
or Proton was successful or not; however, these metrics are incomplete
as they provide only a snapshot of how well the sample was covered
without considering other stages or important factors.

A sequencing run could be barcoded or not, but for the sake of this
barcoded, a ‘run’ will refer to either the barcode of a run, or if the
run has no barcodes, the entire run.

***Part 1: Collect the sequencing information***

<span id="part1_1" class="anchor"></span>***Step 1:*** Collect the
following pre-sequencing information:

1.  Library Prep Date - Date the library was prepared. Can be used to
    tell which sequencing runs were prepared using the same library and
    to detect a possible contamination at the library prep stage.

2.  Barcode (where applicable)

3.  Library Concentration

4.  Sample \#

5.  Run \#

6.  Run ID - Assigned at the time of starting the sequencing run. Used
    to match the sequencing run to the sample.

7.  Sequencing Temperature - Should be the same for all sequencing runs.

8.  Sequencing Relative Humidity - Should be the same for all sequencing
    runs.

Above information will have to be compiled by lab team. The data can be
entered into Excel and then converted into a csv file. Downstream
processing will require the input data in csv format.

***Step 2:*** Collect the following sequencing run information from the
sequencing report:

1.  Run Date - Date the sequencing run occurred.

2.  % Polyclonal - An Ion Sphere Particle is clonal if all of its DNA
    fragments are copied from a single original template. Polyclonality
    occurs when multiple templates attach to a particle and hence give
    unclear reads. % polyclonal is the % of reads discarded from a
    sequencing run because of polyclonality. The higher the
    polyclonality, the lower the quality of the run.

3.  Total MB (Million bases) sequenced - Should be about the same for
    sequencing runs on the same machine using the same type of chip. If
    barcodes are used, the total MB should be evenly distributed among
    the different barcodes used.

4.  Mean or Median Read Length - Mean or median read length is
    calculated using all of the accepted and mapped reads of a run.

Above information can be gathered either 1) parsed from the report pdf,
2) collected by using the TS run generated files from a Proton or PGM
server or 3) by hand (See [Appendix I](#Appx1)). Option 1 is not able to
collect the median read length of a barcoded run. To calculate the
median read length of a run, see Part 2 Step 2a.

*Option 1:* Parse the run metrics from the report pdf.

*QC\_parse\_TS\_PDF.py is called by QC\_getRunInfo.py on line 310.*

*python*
[*QC\_parse\_TS\_PDF.py*](https://github.com/dyermd/legos/blob/master/scripts/QC/QC_parse_TS_PDF.py)
*--pdf reportPDF.pdf --json\_out run\_stats.json*

1.  Run Date – Use the Run Name (usually on pg. 3) and parse the date
    out of that.

2.  % Polyclonal – Get the percentage from the Filtered: Polyclonal
    line. If the percentage is not available, add up the three Filtered
    items, and the Final Library ISPs to get the total Library ISPs.
    Then divide the Filtered: Polyclonal by that total.

3.  Total MB –

    a.  Non-Barcoded: use the “Total Bases” in the top right of the
        first page.

    b.  Barcoded: get each barcode’s total MB.

4.  Mean Read length –

    a.  Non-Barcoded mean and median read lengths: located on the top
        left of the pdf.

    b.  Barcoded mean read length: located next to each barcoded run.

    c.  Barcoded median read length: not found in the report or backup
        pdf.

*Option 2:* See [Appendix I](#Appx1).

***Part 2: Generate the run metrics***

**Generate or calculate the following metrics for each run: **

**The steps** following this list outline **how** each metric is
calculated**.** The *why* of each metric is listed after the how.

1.  [% expected MB](#expMB)

2.  [% expected read length](#expRL)

3.  [Median Read Coverage Overall](#medCovOver)

4.  [Pools \< 50% coverage at bp n+10](#Part2_pool)

5.  [% amplicons \>= 30x covered at bp n+10](#ampCov)

6.  [% amplicons \>= 30x covered at bp n-10](#ampCov10)

7.  [Ts/Tv ratio](#tstv)

8.  [\# HET (single allele variants)](#het)

9.  [\# HOM (single allele variants)](#hom)

10. [\# HET / HOM (single allele variants)](#het_hom_ratio)

<span id="expMB" class="anchor"></span>***Step 1:*** Calculate the %
expected MB. Divide the total MB sequenced of the run (or barcode where
applicable) by the total expected MB for a run (For barcoded runs, see
1a).

Total expected MB for a project is determined according to the
instrument and chip type. A few of the highest throughput sequencing run
reports are examined. The “Total Bases” from each run is used to derive
an ideal expected MB count. In the QC table, % expected MB is reported
by dividing the total bases for an individual run with the expected
throughput.

***Step 1a:*** Calculate total expected MB of a barcoded run using the
following method:

*Total MB of a barcode / [(Total expected MB for a run – MB of phantom
barcodes) / number of barcodes for the run]*

When running multiple barcoded samples on the same chip, the total
expected MB for the run of the entire chip should be comparable to all
other runs. To ensure each barcode is appropriately represented, we will
divide the total amount of raw MB and the total expected MB by the
number of barcodes on the run to give a more comparable metric. For
example, assume the total expected MB for a run were 120 MB and we had a
certain run with 100 MB total and 3 barcodes. Each barcode would be
expected to be assigned about 1/3 of the total. The total expected MB
for the barcodes of this run should be the total expected MB for a run /
the number of barcodes for the run which would be 120 / 3. Therefore
each barcode of this run would receive around a 33/40 or 82.5% for the %
expected MB.

Torrent Suite software version 4.0 and earlier can generate phantom
barcodes. The actual barcodes used for labeling samples will be reported
together with RUN ID in a text or csv file (see Part 1). The barcode
info will then be provided as input to the script. In some cases, “None”
gets assigned instead of the actual barcode. The final input csv/txt
file is expected to reflect the correct barcode-run assignment.

The script will extract the total number of bases reported in the run
report (\*html or \*.pdf format). Similarly the bases reported for each
barcode will be parsed through the script. Phantom barcodes found other
than the actual barcode on a run will be subtracted from the total
amount.

*Why:* The % expected MB gives us an easy method to compare the amount
of raw MB sequenced on this run compared to the other runs. Using a %
also allows us to compensate for the fact that we treat each barcode as
their own run even though the MB of a barcoded run are evenly split
between a barcode.

<span id="expRL" class="anchor"></span>***Step 2:*** Calculate the %
expected read length. The run fails if the % expected read length is \<
85% for PGM runs and \< 70% for Proton runs. Expected read lengths are
105 for PGM runs and 196 for Proton runs (See Part 2 Step 2b below for
the calculation).

*% expected read length = mean or median read length / expected read
length.*

Mean or median read length for an individual run is parsed from the run
report (See Part 1 Step 2).

***Step 2a:*** Calculate the median read length using
[*ionstats*](#ionstats).

*python*
[*alignment\_stats.py*](https://github.com/dyermd/legos/blob/master/scripts/QC/alignment_stats.py)
*-i rawlib.bam -j run.json*

*ionstats* is called by alignment\_stats.py. It generates a histogram of
all read lengths. I then use that to calculate the median read length,
and it is added to the json file.

***Step 2b:*** Calculate the expected read length using two methods:

1.  The expected read length for a project is determined according to
    the instrument and chip type. A few of the highest throughput
    sequencing runs are examined. The “mean read length” from each run
    is used to derive an ideal expected mean read length.

2.  Each project has a design BED file, the first three columns in the
    BED file reports the chr name, start position for the interval
    (0-based index) and end position of the interval. Total \# of
    amplicons can be determined by counting the lines in the project BED
    file (excluding the header). First merge and sort the intervals
    found in the BED file to prevent counting the same position twice
    (due to overlapping amplicons that may be found)

*bedtools merge –i project\_design.bed \> project\_merged.bed *

*bedtools sort –i project\_merged.bed \> project\_sorted.bed *

Sum the difference among each start position (column 2) from each end
position (column 3) to find the number of bases listed in the project
bed file.

*Total possible bases = awk -F'\\t' 'BEGIN{SUM=0}{ SUM+=\$3-\$2
}END{print SUM}' project\_design.bed*

*Expected read length = Total possible bases / total \# of amplicons*

*Why:* The % expected read length compared to the +-10 bp coverage of
amplicons will help us understand if the reads are being truncated
either because of the sequencing instrument or if something went wrong
in the PCR or library prep stage.

<span id="medCovOver" class="anchor"></span>***Step 3:*** Calculate the
median read coverage over all amplicons. The required input for the
calculation of median read coverage from the command line is
“*amplicon.cov.xls*” for AmpliSeq data and “*target.cov.xls*” for
TargetSeq data (See [protocol 1.2](#Cov) “TVC and Coverage Analysis” to
generate these files). The following command uses [awk](#awk) to first
add the 11^th^ (\# of forward reads) and 12^th^ (\# of reverse reads)
columns of the coverage file and then finds the median of the total \#
of reads covering amplicons.

*awk '{ print (\$11 + \$12) }' coverage\_out.xls | awk '{ count[NR] =
\$1; } END { if (NR % 2) { print count[(NR + 1) / 2]; } else { print
(count[(NR / 2)] + count[(NR / 2) + 1]) /2.0; }}'*

*Why:* The median read coverage over all amplicons will show the halfway
point of how well amplicons are covered for this run. We normally want
to see around 100x for the median read coverage showing that many of our
amplicons are being covered well about the 30x cutoff.

<span id="Part2_pool" class="anchor"></span>***Step 4:*** Calculate the
% amplicon coverage for each pool of a sequencing run. The run fails if
the median amplicon coverage in any pool is \< 50%.

*python*
[*pool\_dropout.py*](https://github.com/dyermd/legos/blob/master/scripts/QC/pool_dropout.py)
*--coverage reverse\_beg\_depths --coverage forward\_beg\_depths --json
run.json --output Sample\_Folder*

*--bed project.bed --position 10*

You can feed it whatever set of your +/- 10 coverage files that you want
and this script will take care of aggregating the coverage at the
amplicon level. It will aggregate the data for each amplicon and then
find the median coverage in each pool and across all pools. It then
places each pool into a bucket, \< 10% of median across all, between 10%
and 50%, between 50% and 75%, or \>75%.

*Why:* This pool coverage statistic allows us to identify poor or failed
amplicon pools. Each pool has a set of amplicons. If any pool has a
median amplicon coverage \< than 50% of the median amplicon coverage
overall, then the amplicons in that pool are under-represented.

<span id="ampCov" class="anchor"></span>***Step 5:*** Calculate the % of
amplicons covered by forward reads at the 10^th^ position of each
amplicon and reverse reads at the 10^th^ position from the end each
amplicon to determine the coverage at the beginning of reads of both
sides of the amplicons. The run fails if the % 30x coverage at the
beginning of each amplicon or the +10^th^ position is \< 50%.

*bash*
[*QC\_getRunInfo.sh*](https://github.com/dyermd/legos/blob/master/scripts/QC/QC_getRunInfo.sh)
*–r run\_dir –-amp\_cov\_cutoff 30 --depth\_cutoff 30 --wt\_hot\_cutoff
0.2, 0.8 (Tumor: 0.1, 0.7)*

*--beg\_bed /path/to/startLoci.bed --end\_bed /path/to/endLoci.bed*

QC\_getRunInfo.sh takes the [PTRIM.bam](#Primmer_Trimmed) generated from
running TVC (before this protocol) and finds the base depths at bp +10
of the forward reads and at bp -10 of the reverse reads using samtools.
Then find the number of bases that have a depth \>= 30x in either depths
file, add the totals, and divide by 2.

*samtools depth -b startLoci.bed -G 0x10 PTRIM.bam \>
forward\_beginning\_depths*

*samtools depth -b endLoci.bed -g 0x10 PTRIM.bam \> reverse\_ beginning
\_depths*

*forward\_begbpCov = awk -v '{ if(\$3 \>= AMP\_COV\_CUTOFF) printf "."}'
forward\_beginning\_depths | wc -c*

*reverse\_begbpCov = awk -v '{ if(\$3 \>= AMP\_COV\_CUTOFF) printf "."}’
reverse\_ beginning \_depths | wc -c*

*begin\_amp\_cov= (forward\_begbpCov + reverse\_begbpCov) / 2*

*% amplicons covered at +10 bp = begin\_amp\_cov /
total\_number\_amplicons*

***Step 5a:*** Generate a bed file with only the 10^th^ position of each
amplicon. The project design BED file reports the start and end position
of each amplicon. The script below will take project design BED file as
input. After determining the +10^th^ position in each amplicon interval,
only 1bp length intervals will be written into the output BED file:
(column 2 from input BED file + 10 -1) followed by (column 2 from input
BED file + 10).

*\*\*Perl version of the script is available, Ozlem is going to convert
this into Python\*\**

<span id="ampCov10" class="anchor"></span>***Step 6:*** Calculate the %
of amplicons covered by forward and reverse reads at n-10^th^ position
of each amplicon to determine the coverage at the end of the amplicons.
The run fails if the % 30x coverage at the n-10^th^ position of the
amplicon is \< 50%.

QC\_getRunInfo.sh takes the PTRIM.bam generated from running TVC (before
this protocol) and finds the base depths at bp +10 of the forward reads
and at bp -10 of the reverse reads using samtools. Then find the number
of bases that have a depth \>= 30x in either depths file, add the
totals, and divide by 2.

*samtools depth -b startLoci.bed -g 0x10 PTRIM.bam \> reverse\_end
\_depths *

*samtools depth -b endLoci.bed -G 0x10 PTRIM.bam \>
forward\_end\_depths*

*reverse\_endbpCov = awk -v '{ if(\$3 \>= AMP\_COV\_CUTOFF) printf "."}'
reverse\_end\_depths | wc -c*

*forward\_endbpCov = awk -v '{ if(\$3 \>= AMP\_COV\_CUTOFF) printf "."}’
forward\_end\_depths | wc -c*

*end\_amp\_cov= (reverse\_endgbpCov + forward\_endbpCov) / 2*

*% amplicons covered at n-10 bp = end\_amp\_cov /
total\_number\_amplicons*

***Step 6a:*** Generate a bed file with only the n-10^th^ position of
each amplicon.

The project design BED file reports the start and end position of each
amplicon. The script below will take project design BED file as input.
After determining the 10^th^ position from the end of each amplicon,
only 1bp length intervals will be written into the output BED file:
(column 3 from input BED file -10) followed by (column 3 from input BED
file -10+1)

*\*\*Perl version of the script is available, Ozlem is going to convert
this into Python\*\**

*Why:* Zooming in on the coverage at the beginning and end of the
amplicon really gives us a feel for if the amplicons of a run really are
covered well across the whole amplicon or if we’re getting a lot of
truncated reads.

<span id="tstv" class="anchor"></span>***Step 7:*** Calculate the ratio
of transition (pyrimidine-pyrimidine or purine-purine nucleotide
changes) to transversion (pyrimidine –purine or purine-pyrimidine
nucleotide changes). *vcftools* will be used to extract the TsTv ratio
from the VCF file.

*cat VCF\_file | vcf-tstv | grep -Po "\\d+\\.\\d+”*

*Why:* Papers have shown that the ts/tv ratio for exome data should be
around 2.8 - 3.0 or higher. A lower ts/tv ratio than that could suggest
a problem with sequencing. The ideal ts/tv ratios for smaller PGM panels
are not as well known and are not as helpful, but an ideal ratio could
be found over time of sequencing.

<span id="het" class="anchor"></span>***Step 8:*** Calculate the \# of
heterozygous variants found excluding the multi-allelic calls.

*python*
[*QC\_getVarInfo.py*](https://github.com/dyermd/legos/blob/master/scripts/QC/QC_getVarInfo.py)
*--filtered\_vcf \$OUTPUT\_DIR/filtered.vcf --json \$JSON --metrics
"\$metrics" --gt\_cutoffs .2 .8*

*QC\_getVarInfo.py* script will calculate a genotype (either WT, HET or
HOM) using the specified cutoffs for each variant in a VCF file. For
instance, the WT to HET threshold is 0.2 for germline data while HET to
HOM threshold is 0.8. The script will assign a genotype to each variant
using the depths reported in the VCF file (using the Ref allele and Alt
allele observations). The genotype assignment will be performed only for
single-allele calls (i.e. multi-allelic calls will not be considered).
The number of HET assignments will be stored in the run’s JSON file.

<span id="hom" class="anchor"></span>***Step 9:*** Calculate the \# of
homozygous variants found excluding the multi-allelic calls.

Similar to step 7 above, the number of HOM assignments will be stored in
the run’s JSON file.

*Why:* Comparing the total \# of variants across samples is what led us
originally to choose the sample coverage requirement of 90%. When we
graphed the total \# of variants vs amplicon coverage, we discovered
that below 90% coverage, there is a strong correlation between the total
number of variants found and % coverage. Above 90% coverage, the graph
looked like a ‘buckshot’ meaning there was no correlation between total
number of variants found and % coverage above 90% coverage, which is
what we want.

We were also able to correlate higher polyclonality levels with a lower
total \# of variants. We need to keep the polyclonality low!

<span id="het_hom_ratio" class="anchor"></span>***Step 10:*** Calculate
the ratio of heterozygous to homozygous variants (step 8 output divided
by step 9 output).

The HET/HOM ratio together with HET/Total Variants, HOM/Total Variants
ratios can be calculated using the output from steps 8 and 9.

*Why:* Should be around 1.4 - 1.6 in exome samples. For PGM runs, an
ideal het/hom ratio can be found overtime.\
<span id="Appx1" class="anchor"></span>***Appendix I:* Gather the
following sequencing run information from the sequencing report.**

1.  Run Date

2.  Total MB (Million bases) sequenced

3.  % Polyclonal

4.  Mean or Median Read Length

This example can be found at this link:
<http://130.132.19.237/report/443/>

1\. Get the Run Date from the name of the run summary. *06/06/2014*

![](media/image1.jpeg)

2\. Get the % Polyclonal from the ISP Summary. *43.2%*

> ![](media/image2.jpeg)
>
> 3\. Get the Total MB for either a) the run, or b) a barcode of a run.

a.  ![](media/image3.jpeg)Non-Barcoded: *480 M*

b.  Barcoded: *131,413,108*

![](media/image4.jpeg)

4\. Get the mean or median read length for either a) the run, or b) a
barcode of a run.

a.  Non-Barcoded: *Mean: 101bp, Median 103 bp*

> ![](media/image5.jpeg)

a.  ![](media/image4.jpeg)Barcoded: *Mean Read Length: 103 bp*


