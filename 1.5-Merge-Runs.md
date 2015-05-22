Protocol 1.5 Merge All Runs of a Sample
=======================================

Jeff Law – jlaw@childhooddiseases.org

10/25/2014

## Goal
Merge all of the runs in a sample that passed the QC process
to represent the sample not as separate runs, but as a single BAM file
containing all of the sequencing information for that sample. Different
runs of the same sample are generated in order to reach the 30x coverage
at 90% of all amplicons threshold required for quality data. Sometimes
two runs of the same sample cover the same parts of the genome, so if
even after merging the threshold is not met, more sequencing will need
to be performed to reach the 30x coverage at 90% threshold.

1.  The merged.bam file will get a corresponding JSON file with a
    ‘json_type’ of ‘merged’ where the run status will be stored.

    a.  For germline only studies, the script will next merge the
        passing runs (if there are more than one) and then repeat steps
        1 and 2. If the % amplicons covered is > 90%, then we’re done!
        Otherwise the sample will need to be resequenced and then merged
        again.

    b.  For tumor/normal studies, the script will merge the passing
        normal runs, then the passing tumor runs, and then repeat steps
        1-3. If the % available bases metric (measuring the percentage
        of bases that are covered > 30x in both the tumor merged bam
        file and the normal merged bam file) is > 90%, then we’re done!
        Otherwise the tumor or normal sample will need to be resequenced
        and then merged again.

### Script Overview 
The script
[		merger.sh*](https://github.com/jlaw9/Scripts/blob/master/Merge/merger.sh)
takes as input a list of runs to merge of a sample, and an output
folder. The BAM files of the different runs are merged, then the sample
header line of each run’s BAM file in the merged BAM file is replaced
for the sample’s name using the [		samtools*](#SAMTools) *reheader* tool.
If the header lines are not fixed, TVC and other programs will fail with
an error when run on the merged BAM file.

[Protocols 1.1 -1.4](#Overview) should have been completed before this
step to ensure that only runs with quality data are being merged.

**		Step 1:*** Merge all of the BAM files from different runs of the same
sample using [Picard Tools](#Picard_Tools).

		java -jar /opt/picard/picard-tools-current/MergeSamFiles.jar INPUT=Run1.bam INPUT=Run2.bam INPUT=Run3.bam OUTPUT=merged_badHeader.bam

**		Step 2:*** Fix the headers of the merged.bam file. After the bam
files are merged, the different sample tags from the original run bam
files will remain. We need to fix those unmatching header of the merged
BAM file otherwise TVC will give an error.

First, because [BAM](#BAM) files are compressed and binary, we need to
convert/extract the header of the BAM file to its human readable
[SAM](#SAM) format.

		samtools view -H merged_badHeader.bam > merged.header.sam

Replace all of the old SM (sample) tags with the sample name using
[sed](#sed).

		sed "s/SM:[a-zA-Z0-9_&/-]*/SM:${sample_name}/" merged.header.sam > merged.headerCorrected.sam

Now write the new header to merged.bam

		samtools reheader merged.headerCorrected.sam merged_badHeader.bam > merged.bam

merged.bam is now ready for TVC, Coverage Analysis, and all of the other
analyses we need to do.

