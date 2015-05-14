<span id="Vim" class="anchor"></span>**Important Bioinformatics Terms**

Jeff Law – jlaw@childhooddiseases.org

02/09/2015

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  <span id="Amplicon" class="anchor"></span>Amplicon                       An amplicon is a piece of DNA or RNA that is the source and/or product of natural or artificial amplification or replication events. It can be formed using various methods including polymerase chain reactions (PCR), ligase chain reactions (LCR), or natural gene duplication.
                                                                           
  ------------------------------------------------------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  <span id="Ampliseq" class="anchor"></span>AmpliSeq                       One of Ion Torrent’s sequencing approaches using amplicons to target gene regions.
                                                                           

  Annovar                                                                  ANNOVAR is an efficient software tool to utilize update-to-date information to functionally annotate genetic variants detected from diverse genomes. Annovar can perform gene-based annotation, region-based annotation, and filter-based annotation. See [Protocol 2.1.2 Analyze Somatic Variants Appendix I](#Annovar_Install) for installation instructions.
                                                                           

  <span id="AO" class="anchor"></span>AO                                   Alternate allele observation count. See VCF file jargon for explanation.
                                                                           

  aw<span id="awk" class="anchor"></span>k                                 A command line tool to parse a file line by line and perform quick and simple text manipulations and calculations.
                                                                           

  <span id="BAM" class="anchor"></span>BAM file                            Binary [SAM](#SAM) or a compressed version of a SAM file. BAM files hold the information about the sequencing reads are generated automatically from the .wells using the Torrent Suite software.
                                                                           

  <span id="bash" class="anchor"></span>bash (.sh)                         Command line scripting language used to “wrap” together many other programs such as awk or samtools to be run automatically in the correct order.
                                                                           

  <span id="Bed_File_Merged" class="anchor"></span>Bed File - Merged       Overlapping Amplicons are “merged” together listing them as one, longer entry in the bed file.
                                                                           

  <span id="Bed_File_Unmerged" class="anchor"></span>Bed File - Unmerged   Overlapping Amplicons are not merged. They are left separate.
                                                                           

  <span id="cron" class="anchor"></span>Cron                               The software utility Cron is a time-based job scheduler in Unix-like computer operating systems to schedule jobs (commands or shell scripts) to run periodically at fixed times, dates, or intervals.
                                                                           

  CSV                                                                      Comma Separated Values File. Can be separated by commas or tabs.
                                                                           

  <span id="FAO" class="anchor"></span>FAO                                 Flow Evaluator Alternate allele observation count. See VCF file jargon for explanation.
                                                                           

  <span id="FRO" class="anchor"></span>FRO                                 Flow Evaluator Reference allele observation count. See VCF file jargon for explanation.
                                                                           

  <span id="Github" class="anchor"></span>GitHub                           Github is like an online cloud for storing and sharing code. We use it to sync all of the changes we make to different parts of the pipeline onto all of the different servers or locations where we run the code.
                                                                           

  <span id="Hotspot" class="anchor"></span>Hotspot file                    A special VCF file with variants or positions of interest listed. Giving TVC this extra input file known as a ‘hotspot’ file will force TVC to give the variant status of a sample at each position listed in the input hotspot file even if the location or variant was previously not considered a variant because of strand bias or not enough coverage. This allows us to do our own filtering.
                                                                           

  <span id="ionstats" class="anchor"></span>ionstats                       An Ion Torrent command line tool to generate statistics on a given bam file. We use it to calculate the median read length.
                                                                           

  <span id="JSON" class="anchor"></span>JSON                               JSON (JavaScript Object Notation) is a lightweight data-interchange format. It is easy for humans to read and write. It is easy for machines to parse and generate. We use it to store statistics and metadata of samples in a project.
                                                                           

  Picard Tools                                                             A set of Java command line tools used for manipulating (i.e., indexing, merging) BAM files.
                                                                           

  <span id="Primmer_Trimmed" class="anchor"></span>Primmer-Trimmed BAM     A BAM file that has all of the adapter/primer parts of each read trimmed in order to remove all (known as PTRIM for short). We use the PTRIM.bam file to attempt to more accurately obtain run metrics such as coverage at the + - 10 bp locations.
                                                                           

  PTRIM.bam                                                                Primmer-Trimmed BAM
                                                                           

  <span id="RO" class="anchor"></span>RO                                   Reference allele observation count. See VCF file jargon for explanation.
                                                                           

  <span id="rsync" class="anchor"></span>rsync                             Linux command to copy a file to another server over an ssh connection. Follows the same pattern as [scp](#scp), but has more functionality.
                                                                           

  <span id="SAM" class="anchor"></span>SAM file                            SAM (Sequence Alignment/Map) format is a generic format for storing large nucleotide sequence alignments. SAM is described in the [SAMtools project page](http://samtools.sourceforge.net/).
                                                                           

  SAMtools                                                                 A tool to manipulate BAM and SAM files. One example usage is to re-header the different BAM files of a sample so we can merge them. Another is to calculate the overlapping coverage of two different BAM files.
                                                                           

  <span id="sed" class="anchor"></span>sed                                 Linux command to search and replace in a file using regular expressions.
                                                                           

  <span id="scp" class="anchor"></span>scp                                 Linux command to copy a file to another server over an ssh connection. scp follows the following pattern:
                                                                           
                                                                           To push a file from your current machine to a server:
                                                                           
                                                                           *scp \<path/to/file\> ionadmin@ipaddress:\<\~/location/to/place/file\>*
                                                                           
                                                                           To pull a file from a server to your current machine:
                                                                           
                                                                           *scp ionadmin@ipaddress:\<\~/path/to/file\> \<\~/location/to/place/file\>*
                                                                           
                                                                           Note: the ‘:’ after the ip\_address of the server is required.
                                                                           

  <span id="ssh" class="anchor"></span>ssh                                 Command line tool to connect to a Linux server. Example: *ssh ionadmin@192.168.200.42* will connect you to the Pluto server if you have the password and if you have a connection to TRI’s VPN or are on their network at the building.
                                                                           

  TargetSeq                                                                Rather than target specific gene regions using amplicons, Ion Torrent’s TargetSeq is geared toward sequencing of specific genomic regions.
                                                                           

  TV<span id="TVC" class="anchor"></span>C                                 Torrent Variant Caller. TVC is a variant caller designed to call variants on Ion Torrent reads. TVC utilizes the flow space information specific to Ion Torrent reads.
                                                                           

  <span id="VCF" class="anchor"></span>VCF file                            Variant Call Format file. Universal file system to describe the variants of a sample.
                                                                           

  <span id="VCF_Jargon" class="anchor"></span>VCF file jargon              FAO and FRO (flow evaluator alternate and reference allele observation counts) are a measure of flow space allele counts. They are considered more accurate then AO and RO (alternate and reference allele observation counts).
                                                                           

  vim                                                                      Vim is a powerful Linux-based text editor. To open a file using vim, simply open the terminal and type *vim name\_of\_file.txt*. A quick introduction: vim automatically opens in “command mode” with commands used to navigate easily and quickly around the file.
                                                                           
                                                                           A few examples:
                                                                           
                                                                           *j* moves the cursor down
                                                                           
                                                                           *k* moves the cursor up.
                                                                           
                                                                           *l* moves left.
                                                                           
                                                                           *h* moves right.
                                                                           
                                                                           *w* moves to the beginning of the next word.
                                                                           
                                                                           *b* moves to the beginning of the previous word.
                                                                           
                                                                           *gg* moves to the top of the file.
                                                                           
                                                                           *G* moves to the end of the file.
                                                                           
                                                                           To start typing in a file:
                                                                           
                                                                           *i* *lets you type actual characters (i represents “insert mode”)*
                                                                           
                                                                           *ESC puts you back into command mode.*
                                                                           
                                                                           *:w will save the changes.*
                                                                           
                                                                           *:q will quit the file.*
                                                                           
                                                                           *:wq will save and quit the file.*
                                                                           
                                                                           For an vim introduction, open a terminal, type *vimtutor* and hit enter.
                                                                           
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


