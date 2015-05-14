**Automated Pipeline - JSON Files**

Jeff Law – jlaw@childhooddiseases.org

02/09/2015

***Overview:*** The many germline and somatic projects we work on can
have anywhere from 10 samples to 1,000 samples each with many sequencing
runs. Manually pushing each run and each sample of each project
individually through the QC and analysis pipeline would be an extremely
tedious process and is prone to human error. We (Jeff Law, Matt Dyer and
Ozlem Yilmaz) developed an automated pipeline that uses [JSON](#JSON)
files to automatically and efficiently run each of the scripts in the
pipeline and store the output for easy access later (see [Appendix
I](#appx1) for a description of the JSON files we use).

We created the plugin “[QCRunTransfer](QCRunTransfer_Plugin.docx)” to
push all of the runs of a sample to the same location on the analysis
server. A [cron](#cron) job will then automatically run the script
*tri\_driver.py* to find and run (or queue up) all of the samples that
have runs to be QC’d. All of the JSON files necessary to run the QC
pipeline (described below) will be automatically created when the plugin
is used.

***Scripts Overview:*** We created a python suite that will 1) find all
of the json files in each sample and sequencing run, 2) run the next
script specified in the json file and 3) store the statistics and
metadata output by the scripts in that json file. The script
[*tri\_driver.py*](https://github.com/dyermd/legos/blob/master/scripts/jeff_edit_tri_driver.py)
finds and runs json files in the specified project folder. Each step of
the protocol stores the output metrics in their respective JSON file.
See the table 1: [Json Variable Descriptions](#json_var_desc) below for
a description of the variables stored in the json files.

***Sample call***: Sample call of the tri\_driver. It will look
recursively for any json file in the */rawdata/projects/Einstein* folder
and will run *run\_TVC\_COV.sh* for every json file it finds that has a
status of *pending* and an analysis type of *qc\_sample*.

*python2.7*
[*tri\_driver.py*](https://github.com/dyermd/legos/blob/master/scripts/tri_driver.py)

*--sample\_dir /rawdata/projects/Einstein*

*--job\_filters ‘qc\_sample’ *

Available job\_filters so far are *qc\_tvc,* *qc\_compare*, and
*qc\_sample* which are described [here](#qc_sample). *qc\_tvc* and
*qc\_compare* are both handled by *qc\_sample* so they’re not super
useful anymore.

If a project’s directory such as “Wales” or “PNET” is specified for the
*--sample\_dir* option, the script will recursively search through the
project directory and find all of the sequencing runs with a status of
*pending* and an analysis type of *qc\_tvc*. Each run’s job will be
queued on the server. If a sample such as “Wales/case01/A01” is
specified for the *--sample\_dir* option, the script will only look for
jobs within that sample.

Other options available for running *tri\_driver.py* are the --rerun
and --requeue options.

The --rerun option can be used to run jobs found with a
[status](#status) other than *pending* (for example, running python
jeff\_edit\_tri\_driver.py with the --rerun “failed” option specified
will rerun all the analyses of json files with a staus of *failed* and
the job filter specified.

The --requeue option can be used to submit or re-submit jobs to a new
specified [queue](#queue). The only jobs submitted or re-submitted are
those found with either a *pending* status, or a status specified by
the --rerun option.

***\
***

***Through the Pipeline***

Call the *tri\_driver.py* script with the *--job\_filters ‘qc\_sample’*
option specified to start each sample in the QC process. A
*QC\_sample.py* job will be queued up on the server from the json file
of each run found in the “sample\_dir” specified with a status of
*pending* and an analysis type of *qc\_sample*. *QC\_sample.py* will
push all of the runs of the sample through the QC process using the
settings found in the samples JSON file. ([Step 3](#writeJson) from
[Protocol 1.1](1_1_Organize_Sequencing_Files.docx) “Orgainze Sequencing
Files” outlines how the run level and sample level json files are
generated with settings to run TVC and Coverage Analysis on the new
server.)

*python*
[*tri\_driver.py*](https://github.com/dyermd/legos/blob/master/scripts/jeff_edit_tri_driver.py)
*--sample\_dir /rawdata/projects/project --software\_dir
/rawdata/legos --job\_filters ‘qc\_sample’*

*QC\_sample.py* will perform the following steps:

***Step 1:*** Run TVC and coverage analysis (see [protocol
1.2](1_2_TVC_and_Coverage_Analysis.docx)) on each of the runs pushed to
the new server.

***Step 2:*** Gather the run metrics (see [protocol
1.3](1_3_QC_Run.docx) “QC Individual Sequencing Runs”) and place the
results in each run’s json file (see [Appendix II](#appx1) for an
example json file). The *pass/fail* status of each run will be set
according to the cutoffs specified in the sample’s JSON file.

***Step 3:*** Generate the 3x3 comparison tables for all of the runs
with a ‘pass\_fail\_status’ of ‘pass’ (see [protocol
1.4](1_4_QC_Compare_Runs.docx) “QC Multiple Runs of the Same Sample ”)
and store the output in a QC level json file (see [Appendix IV](#appx4)
for an example QC json file).

The ‘pass\_fail\_3x3\_status’ of each run will be set according to the
error rate specified in the sample’s JSON file. If there are 3x3 table
comparisons with a failing error rate, both runs will be set as ‘fail’
and the script will stop before continuing to allow the user to decide
which runs really are the failing runs. The user will then have to set
each run’s ‘pass\_fail\_3x3\_status’ (found in the run’s json file)
manually according to which runs are the problematic or error-causing
runs. The user will also have to set the ‘sample\_status’ in the sample
JSON file to ‘pending\_merge’ and then re-run *tri\_driver.py*. It will
resume the sample in the QC process where it last left off (probably to
merge the runs of the sample).

***Step 4:*** Merge the passing runs (see [protocol
1.5](1_5_Merge_Runs.docx) “Merge All Runs of a Sample”). The merged.bam
file will get a corresponding JSON file with a ‘json\_type’ of ‘merged’
where the run status will be stored.

For germline only studies, the script will next merge the passing runs
(if there are more than one) and then repeat steps 1 and 2. If the %
amplicons covered is \> 90%, then we’re done! Otherwise the sample will
need to be resequenced and then merged again.

For tumor/normal studies, the script will merge the passing normal runs,
then the passing tumor runs, and then repeat steps 1-3. If the %
available bases metric (measuring the percentage of bases that are
covered \> 30x in both the tumor merged bam file and the normal merged
bam file) is \> 90%, then we’re done! Otherwise the tumor or normal
sample will need to be resequenced and then merged again.

***Step 5:*** Generate the master QC spreadsheet. The metrics stored in
each run and qc json file of the sample will be gathered by
[*QC\_generateSheets.py*](https://github.com/dyermd/legos/blob/master/scripts/QC/QC_generateSheets.py).

*python2.7*
[*QC\_generateSheets.py*](https://github.com/dyermd/legos/blob/master/scripts/QC/QC_generateSheets.py)
*--project\_path /rawdata/projects/project/sample*

The script will then attempt to copy the generated sample\_QC.xlsx file
back to each run’s original plugin dir where the QCRunTransfer plugin
was originally run. If the ssh-keys have not been set, then this script
will be unable to copy the QC spreadsheet and log file back to the
plugin (See [Appendix I](#Appx1) of Protocol 1.1 for how to generate the
ssh-keys).

The user can also generate a master QC spreadsheet for all of the
samples and runs in a project by running QC\_generateSheets.py
specifying a project’s directory for the *--project\_path* option rather
than a sample. Use the -h or --help option for more options. Both run
data and the 3x3 tables will be generated by default.
*--run\_info\_only* will tell *QC\_generateSheets.py* to ignore the 3x3
tables and only generate a spreadsheet with the the run data.
*--qc\_info\_only* will tell *QC\_generateSheets.py* to ignore the run
data and only generate a spreadsheet with the 3x3 tables.

Metrics from [Part 1 step 1](#part1_1) of protocol 1.3 such as the
library concentration are not stored in the json file or anywhere in the
process and will have to be added by hand.

***Step 6:*** Run Annovar and perform some actual variant analyses.
Further discussion is needed about the automation of this step.

***What Remains to Be Done:***

-   Automate running Annovar.

-   Automate running other germline or somatic analyses.

<span id="json_var_desc" class="anchor"></span>

***\
***

***Appendix I: Json Variable Descriptions Table***

We currently use json files at three different levels of the process;
one for each individual run and one for each sample.

The run level json file contains the settings needed to run
*run\_TVC\_COV.sh* (see [protocol
1.2](1_2_TVC_and_Coverage_Analysis.docx)) and is also used to store
individual run QC metrics generated from [protocol 1.3](1_3_QC_Run.docx)
“QC Individual Sequencing Runs”. Those stored QC metrics will be
gathered by *QC\_generateSheets.py* to generate the master QC
spreadsheet (see [Appendix II](#appx1) for an example run level json
file).

The sample level json file contains the settings needed to run
*QC\_sample.sh* (see [Appendix III](#appx2) for an example sample level
json file).

The QC metrics json file is used to store all of the different QC
combinations generated by *QC\_2Runs.sh* from [protocol
1.4](1_4_QC_Compare_Runs.docx) “QC Multiple Runs of the Same Sample”.
Those stored QC metrics will be gathered by *QC\_generateSheets.py* to
generate the 3x3 tables and error metrics for the master QC spreadsheet
(see [Appendix IV](#appx4) for an example QC combination json file).

Almost all variables we use in the json files are explained in Table 1
below. Some of the more obvious variables are not explained here (for
example: polyclonality represents the % polyclonality for a run). The
JSON files used as a sample for the plugin can be found at these links:
[Einstein.json](https://github.com/jlaw9/QCRunTransfer/blob/master/scripts/Einstein.json),
[PNET.json](https://github.com/jlaw9/QCRunTransfer/blob/master/scripts/PNET.json).

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  analyze\_all\_chromosomes                                 ‘true’ will include all of the chromosomal data in the QC process. ‘false’ will set the pipeline to analyze only chr1 data (for exomes).
                                                            
  --------------------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  capture\_type                                             Tells the scripts to run either AmpliSeq or TargetSeq settings. TargetSeq option is only available for Protocol 1.2 - Run TVC and Coverage Analysis. We haven’t had enough need to adjust the rest of the pipeline to accommodate TargetSeq data.
                                                            

  email                                                     not yet implemented. Could be to send an email after the job finishes.
                                                            

  mark\_dups                                                ‘false’ for AmpliSeq so duplicates will be unmarked. ‘true’ for TargetSeq so duplicates will be marked.
                                                            

  min\_amplicon\_coverage                                   The minimum coverage required for an amplicon.
                                                            

  min\_base\_coverage                                       The minimum coverage required at the base level. Used for filtering variants.
                                                            

  name                                                      This field is used as the name of the folder the ouput files are put in.
                                                            

  priority                                                  Doesn’t work. Supposed to give certain jobs priority over others. To give priority to a couple of runs, you can change the queue to an empty or somewhat empty queue such as *plugin.q*
                                                            

  project                                                   The project the sample belongs to.
                                                            

  proton                                                    The proton or PGM the sequencing was done on.
                                                            

  <span id="qc_sample" class="anchor"></span>*qc\_sample*   The analysis type instructing *tri\_driver.py* to run the *QC\_sample.py* script.
                                                            

  *qc\_tvc*                                                 The analysis type instructing *tri\_driver.py* to run *run\_TVC\_COV.sh*
                                                            

  <span id="queue" class="anchor"></span>queue              The queue to submit the job to. The available queues on Triton are: *all.q plugin.q thumbnail.q tl.q*. We use mainly all.q. To give a job priority, it can be submitted to the plugin.q. That was it will run alongside the jobs in all.q instead of being put on the back of the pack.
                                                            

  run\_data                                                 Statistics about the run or sample such as % polyclonality
                                                            

  sample or sample\_name                                    The name of the sample.
                                                            

  sample\_folder                                            The location of the folder this sample’s info is stored in.
                                                            

  <span id="status" class="anchor"></span>status            The different statuses are: *pending*, *queued*, *running*, *finished*, and *failed*. *tri\_driver.py* by default will submit the analysis found in a json file to the server’s queue for all json files with a status of *pending*. The status will automatically be updated as the job goes from being queued, to running, to either finished, or failed.
                                                            

  torrent\_suite\_link                                      The link to a run’s page on the TS web application.
                                                            

  tvc\_version                                              The version of TVC used to generate the VCF file.
                                                            

  ts\_version                                               The version of TS used to generate the BAM file.
                                                            

  tvc\_bed                                                  The bed file for running TVC.
                                                            

  tvc\_parameter\_json                                      Input JSON file for TVC.
                                                            

  <span id="type" class="anchor"></span>analysis: type      The type of the script to run. So far we only have two set up. *qc\_tvc: run\_TVC\_COV.sh; qc\_sample*: *QC\_sample.sh*
                                                            

  analysis: settings: type                                  For qc\_sample. Either germline or somatic.
                                                            
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

<span id="appx1" class="anchor"></span>

***Appendix II:* Run level example json file.**

E0268\_Run1’s JSON File:

*{*

*"analysis": {*

*"files": [*

*"rawlib.bam"*

*], *

*"json\_file":
"/mnt/Despina/projects/Einstein/E0268/Run1/E0268\_Run1.json",*

*"json\_type": "run", *

*"run\_id": "MER-206"*

*"run\_num": "1",*

*"run\_type": "germline",*

*"orig\_path":
"/results/analysis/output/Home/Auto\_user\_MER-206-Einstein\_E0268\_Run1\_E16\_B\_594\_1160",*

*"output\_folder": "/mnt/Despina/projects/Einstein/E0268/Run1",*

*"orig\_filepath\_plugin\_dir":
"/results/analysis/output/Home/Auto\_user\_MER-206-Einstein\_E0268\_Run1\_E16\_B\_594\_1160/plugin\_out/QCRunTransfer.3244"*

*"pass\_fail\_status": "pass",*

*"pass\_fail\_3x3\_status": "pass",*

*"pass\_fail\_merged\_status": "pass",*

*"project": "Einstein",*

*"proton": "MER",*

*"run\_data": {*

*"barcoded": false,*

*"begin\_amp\_cov": 0.87964396416504764,*

*"end\_amp\_cov": 0.72737263655015427,*

*"het\_hom": 1.5623712774839966,*

*"mean\_read\_length": "",*

*"median\_coverage\_overall": 186.0,*

*"median\_read\_length": "179",*

*"perc\_exp\_median\_read\_length": .96985,*

*"num\_het": 28068,*

*"num\_hom": 17965,*

*"polyclonality": 36.799999999999997,*

*"pools\_between\_10\_and\_50": 0,*

*"pools\_between\_50\_and\_75": 0,*

*"pools\_less\_than\_10": 0,*

*"pools\_pass": 12,*

*"pools\_total": 12,*

*"run\_date": "08/29/2014",*

*"total\_bases": 1190.0,*

*"total\_vars": 46033,*

*"ts\_tv": 2.5699999999999998,*

*"30x\_cov": .8998*

*}, *

*"sample": "E0268",*

*"sample\_folder": "/mnt/Despina/projects/Einstein/E0268",*

*"server\_ip": "192.168.200.42"*

*"torrent\_suite\_link": "http://192.168.200.42/report/1160",*

*"ts\_version": "4.2"*

*}*

<span id="appx2" class="anchor"></span>***Appendix III:* Sample level
example json file.**

PNET Sample 25:

*{*

*"analysis": {*

*"settings": {*

*"beg\_bed": "/rawdata/support\_files/BED/startLoci\_Ampliseq.bed", *

*"capture\_type": "AmpliSeq", *

*"chromosomes\_to\_analyze": [*

*"chr1",*

*“chr2”*

*], *

*"chromosomes\_to\_analyze\_merged": [*

*"all"*

*], *

*"cleanup": true, *

*"cutoffs": {*

*"error\_rate": 3.0e-5,*

*"exp\_median\_read\_length": 196,*

*"perc\_exp\_median\_read\_length": 0.70,*

*"begin\_end\_amp\_cov": 0.5,*

*"run\_amp\_cov": 0.5,*

*"merged\_amp\_cov": 0.9*

*},*

*"end\_bed": "/rawdata/support\_files/BED/endLoci\_Ampliseq.bed",*

*"mark\_dups": false, *

*"min\_amplicon\_coverage": "30", *

*"normal\_hom\_cutoff": ".8", *

*"normal\_min\_base\_coverage": "30", *

*"normal\_tvc\_json":
"/rawdata/support\_files/parameter\_sets/ampliseqexome\_germline\_highstringency\_p1\_4.0\_20130920\_parameters.json",
*

*"normal\_wt\_cutoff": ".2", *

*"pool\_dropout": true, *

*"priority": "1", *

*"project\_bed": "/rawdata/support\_files/BED/AmpliSeq-Exome.bed", *

*"qc\_merged\_bed":
"/rawdata/support\_files/BED/AmpliSeq-Exome\_merged.bed", *

*"qc\_unmerged\_bed":
"/rawdata/support\_files/BED/AmpliSeq-Exome\_unmerged.bed", *

*"queue": "all.q", *

*"tumor\_hom\_cutoff": ".7", *

*"tumor\_min\_base\_coverage": "30", *

*"tumor\_tvc\_json":
"/rawdata/support\_files/parameter\_sets/ampliseqexome\_somatic\_highstringency\_p1\_4.0\_20130920\_parameters.json",
*

*"tumor\_wt\_cutoff": ".1", *

*"type": "all\_tumor\_normal"*

*}, *

*"type": "qc\_sample"*

*}, *

*"emails": [*

*"test123@me.com"*

*], *

*"final\_normal\_json":
"/rawdata/projects/PNET/25/Normal/N-1/25\_N-1.json",*

*"final\_tumor\_json":
"/rawdata/projects/PNET/25/Tumor/T-2/25\_T-2.json", *

*"json\_file": "/rawdata/projects/PNET/25/25.json", *

*"json\_type": "sample", *

*"merged\_normal\_json": "/path/to/normal/Merged",*

*"merged\_tumor\_jsonr": "/path/to/tumor/Merged",*

*"qc\_folder": "/rawdata/projects/PNET/25/QC", *

*"results\_qc\_json": "/rawdata/projects/PNET/25/QC/results\_QC.json",*

*"project": "PNET", *

*"runs": [*

*"/rawdata/projects/PNET/25/Normal/N-1/25\_N-1.json", *

*"/rawdata/projects/PNET/25/Normal/N-2/25\_N-2.json", *

*"/rawdata/projects/PNET/25/Tumor/T-2/25\_T-2.json", *

*"/rawdata/projects/PNET/25/Tumor/T-1/25\_T-1.json"*

*], *

*"sample\_folder": "/rawdata/projects/PNET/25", *

*"sample\_name": "25", *

*"sample\_status": "merged", *

*"sample\_type": "tumor\_normal", *

*"sge\_job\_id": 5550, *

*"status": "finished"*

*}*

<span id="appx4" class="anchor"></span>***Appendix IV: 3x3 Table QC JSON
file sample***

{

"QC\_comparisons": {

"all": {

"normal\_tumor": {

"Normal\_MergedvsTumor\_Merged": { … },

}

},

"chr1": {

"normal\_normal": {

"N-1vsN-2": {

"HET\_HET": 2713,

"HET\_HOM": 8,

"HET\_WT": 8,

"HOM\_HET": 9,

"HOM\_HOM": 1938,

"HOM\_WT": 0,

"WT\_HET": 22,

"WT\_HOM": 0,

"WT\_WT": 5246893.0,

"error\_count": 47,

"error\_rate": 8.9496687765669491e-06,

"perc\_avail\_bases": 0.8956217535020139,

"run1\_type": "normal",

"run2\_type": "normal",

"total\_eligible\_bases": 5251591.0

}

},

"normal\_tumor": {

"N-1vsT-1": { … },

"N-1vsT-2": { … },

"N-2vsT-1": { … },

"N-2vsT-2": { … },

},

"tumor\_tumor": {

"T-1vsT-2": { … },

}

}

},

"sample": "25"

}

