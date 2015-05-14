**Analyze Germline Variants Protocol**

Jeff Law – jlaw@childhooddiseases.org

07/23/14

***Goal:*** Pool all of the variants of each sample to find common
variants among them. Then run different analyses such as finding the
non-synonymous or disease causing mutations. *The “QC” and “Merge
multiple runs” protocols should already have been completed before this
step.*

***Part 1***

***Overview:*** Pool all the variants using a higher stringency. Then,
in order to find if there were samples that had a variant but just
missed the stringency cutoff, generate a hotspot vcf file which we will
use to re-run TVC on all of the samples. After re-running TVC, pool all
of the genotypes of each position listed in the hotspot file using a
lower stringency to get a real understanding of the variants found in
your dataset.

***Step 1:*** First, filter each vcf file using the following filters.

1.  Filter by base depth to ensure quality variants by keeping only the
    variants with reference allele flow space depth plus the alternate
    allele flow space depth greater than 30 (FRO + FAO \> = 30).

2.  Filter multi-allelic calls as they are most likely sequencing
    artifacts.

3.  Filter variants in amplicons that don’t have at least 30x coverage.

***Step 2:***

***Step 3:*** Pool all of the variants listed in each sample’s vcf file.

1.  Load all of the variants in each sample’s vcf file into a set
    containing the chromosome, position, ref allele, and alternate
    allele (for example: chr1\_19232\_A\_G).

***Step 4:*** Write a vcf file containing the set of all variants in the
project.

***Step 5:*** Generate a hotspot vcf file using tvcutils
prepare\_hotspots tool using the vcf file containing the set of all
variants as input.

*tvcutils prepare\_hotspots -v all\_variants.vcf -o
all\_variants\_Hotspot.vcf -r hg19.fasta -s on -a on*

***Step 6:*** Annotate the variants using annovar on the output
‘all\_variants.vcf’ output file from step 6.

*table\_annovar.pl \\*

*4.2\_TSVC\_variants.vcf \\*

*/home/ionadmin/software/annovar/humandb\_ucsc/ *

*--outfile vcfinputtest --buildver hg19 \\*

*--vcfinput \\*

*--protocol
refGene,1000g2012apr\_all,ljb23\_all,snp129NonFlagged,snp137NonFlagged
\\*

*--operation g,f,f,f,f \\*

*--remove*

***Step :***

***Step :***

