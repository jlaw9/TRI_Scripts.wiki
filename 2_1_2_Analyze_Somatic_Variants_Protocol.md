**Analyze Somatic Variants Protocol**

Özlem Yilmaz – oyilmaz@childhooddiseases.org

07/24/14

***Goal:*** After performing “QC” and “Merge multiple runs” pipelines,
one will have merged normal and/or merged tumor data available. The aim
of this protocol is to outline steps of filtering before/after
annotation to reach a final list of true somatic variants. Part 1
applies to cases where we have matched normal-tumor run data. Part 2
applies to cases where we have only tumor data available.

***Part 1: Matching Normal Data Available***

***Step 1:*** Install [Annovar](#Annovar) and download required
databases from <http://www.openbioinformatics.org/annovar/> (see
[Appendix I](#Annovar_Install)).

***Step 2:*** Identify the somatic variants using merged normal-tumor
data following “QC\_Multiple\_Runs” protocol. The genotype seen in tumor
sample will be HET while the genotype observed in matched normal sample
will be WT.

***Step 3:*** Evaluate the somatic variants found according to run and
strand bias. Eliminate any variants that are found only in one run (as
long as runs have enough coverage). If the variant is found only in
forward or reverse orientation, but does not show run bias, the variant
call will need to be eliminated.

\*\* this step is currently under discussion\*\* the step can be moved
to perform the check visually from the IGV viewer.

***Step 4:*** Convert the vcf file format that includes filtered in
variants, so that we can run Annovar.

*convert2annovar.pl --snpqual 0.0 --format vcf4old somatic\_input.vcf \>
somatic.avinput*

***Step 5:*** Run Annovar using dbSNP, COSMIC and non-synonymous
variants databases (including SIFT, Polyphen).

*table\_annovar.pl somatic.avinput path\_to\_hg19\_database*

*--outfile somatic\_table *

*--buildver hg19 *

*--protocol refGene,esp6500si\_all,1000g2012apr\_all,snp129NonFlagged,
snp137NonFlagged, cosmic68,ljb23\_all*

*--operation g,f,f,f,f,f,f*

*--nastring . *

*--remove*

***Step 6:*** Eliminate variants that are either intronic or
exonic-synonymous (i.e. keep only non-synonymous, splice site, indel,
stogain variants).

***Step 7:*** Apply post-processing script to format the Annovar output.

***\
***

***Step 8:*** Create a summary including normal and tumor
genotype/frequency info together with formatted Annovar output (from
Step 6). Example output:

  ----------------------------------------------------------------------------------------------------------------------------------------
  chr     pos        Ref   Alt   Normal GT   Normal AF   Tumor GT   Tumor AF   Variant Function   Variant Exonic Function   Variant Gene
                                                                                                                            
  ------- ---------- ----- ----- ----------- ----------- ---------- ---------- ------------------ ------------------------- --------------
  chr3    89521693   T     C     WT          0.19        HET        0.27       exonic             nonsynonymous SNV         EPHA3
                                                                                                                            

  chr12   25380275   TT    AC    WT          0           HET        0.19       exonic             nonsynonymous SNV         KRAS
                                                                                                                            
  ----------------------------------------------------------------------------------------------------------------------------------------

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  AA/CDS change   snp129Flag   snp137Flag   cosmic38Flag                                                                                                                                                                                    SIFT\_score   SIFT\_pred    Polyphen2 HDIV\_score   Polyphen2 HDIV\_pred   Polyphen2     Polyphen2 HVAR\_pred
                                                                                                                                                                                                                                                                                                                                     
                                                                                                                                                                                                                                                                                                                       HVAR\_score   
                                                                                                                                                                                                                                                                                                                                     
  --------------- ------------ ------------ ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ------------- ------------- ----------------------- ---------------------- ------------- ----------------------
  W924R           rs35124509   rs35124509   .                                                                                                                                                                                               .             .             0                       Benign                 0             Benign
                                                                                                                                                                                                                                                                                                                                     

  Q61R            .            .            ID=COSM555,COSM1146992;OCCURENCE=1(breast),1(stomach),2(haematopoietic\_and\_lymphoid\_tissue),3(soft\_tissue),2(pancreas),3(liver),17(lung),2(cervix),31(large\_intestine),2(biliary\_tract)   0.01          Deleterious   0.411                   Benign                 0.151         Benign
                                                                                                                                                                                                                                                                                                                                     
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

***Step 9:*** Eliminate any variant that has dbSNP entry. If normal
allele frequency is not a perfect zero or the difference between normal
and tumor allele frequency is \<0.2, the variant again needs to be
eliminated.

In the example above, one would eliminate EPHA3 variant since it has a
dbsnp entry. Also, the normal and tumor allele frequencies observed are
close to each other (making the different genotype assignment
questionable).

***Part 2: Only Tumor Data Available***

***Step 1:*** Install Annovar and required databases from
<http://www.openbioinformatics.org/annovar/> (see Appendix A).

***Step 2:*** Run Torrent Variant Caller on merged tumor data.

***Step 3:*** Run Coverage Analysis plugin and calculate the median
coverage. Median reads should be \>=100.

***Step 4:*** Create a BED file capturing only Amplicons that have met
30x.

***Step 5:*** Intersect the variants list (from Step 2) with the BED
file created in Step 4.

***Step 6:*** Eliminate duplicate entries in the variant call file.

***Step 7:*** Eliminate multi-allelic calls in the variant call file.

***Step 8:*** Eliminate variants whose total depth \<30 or allele
frequency \< 0.1.

***Step 9:*** Eliminate any variants that are found only in one run (as
long as runs used in merging have enough coverage). If the variant is
found only in forward or reverse orientation, but does not show run
bias, the variant call will need to be eliminated.

\*\* this step is currently under discussion\*\* the step can be moved
to perform the check visually from the IGV viewer.

***Step 10:*** Convert the vcf file format so that we can run Annovar.

*convert2annovar.pl --snpqual 0.0 --format vcf4old somatic\_input.vcf \>
somatic.avinput*

***Step 11:*** Run Annovar using dbSNP, COSMIC and non-synonymous
variants databases (including SIFT, Polyphen).

*table\_annovar.pl somatic.avinput path\_to\_hg19\_database*

*--outfile somatic\_table *

*--buildver hg19 *

*--protocol refGene,esp6500si\_all,1000g2012apr\_all,snp129NonFlagged,
snp137NonFlagged, cosmic68,ljb23\_all*

*--operation g,f,f,f,f,f,f*

*--nastring . *

*--remove*

***Step 12:*** Eliminate variants that are either intronic or
exonic-synonymous (i.e. keep only non-synonymous, splice site, indel,
stogain variants).

***Step 13:*** Eliminate any variant that has an entry in dbSNP, 1000
Genomes or Exome Sequencing Project from NHBLI

<span id="Annovar_Install" class="anchor"></span>***\
***

***Appendix I:*** **How to install Annovar. **

Obtain a copy of Annovar from
<http://www.openbioinformatics.org/annovar/> and install following the
instructions.

***Step 1:*** Change directory into the Annovar folder from the terminal
window and create a sub-folder to store the databases that will be
downloaded.

*mkdir DATABASE\_DIR\_NAME*

***Step 2:*** Apply the following commands sequentially to download the
required database files.

*./annotate\_variation.pl -downdb --webfrom ucsc --buildver hg19 refGene
DATABASE\_DIR\_NAME /*

*./annotate\_variation.pl -downdb --webfrom ucsc --buildver hg19
ljb23\_all DATABASE\_DIR\_NAME /*

*./annotate\_variation.pl -downdb --webfrom annovar --buildver hg19
cosmic68 DATABASE\_DIR\_NAME /*

*./annotate\_variation.pl -downdb --webfrom annovar --buildver hg19
snp129NonFlagged DATABASE\_DIR\_NAME /*

*./annotate\_variation.pl -downdb --webfrom annovar --buildver hg19
snp137NonFlagged DATABASE\_DIR\_NAME /*

*./annotate\_variation.pl -downdb --webfrom annovar --buildver hg19
esp6500\_all* *DATABASE\_DIR\_NAME /*

*./annotate\_variation.pl -downdb --webfrom ucsc --buildver hg19
1000g2012aprDATABASE\_DIR\_NAME /*

