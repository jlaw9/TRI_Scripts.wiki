**QCRunTransfer Plugin**

Jeff Law – jlaw@childhooddiseases.org

02/09/2015

<span id="part1_1" class="anchor"></span>***Plugin Overview***: The
purpose of the QCRunTransfer plugin is automatically QC all the
different runs of a sample, and then merge the passing runs. Because the
proton and pgm servers must be dedicated to handling the sequencing, the
actual QC scripts and analysis must be run on a separate analysis
server. This plugin will push and organize a selected run’s bam file
along with other [JSON](#JSON) files to a specified location on an
analysis server. A [cron](#cron) job on the analysis server will then
find the runs of each sample pushed to analysis server, and will run
*QC\_sample.py* on each sample found (See Protocol “[Automated
Pipeline](Automated_Scripts.docx)” for more information on this
automated process). After the QC process is finished, *QC\_sample.py*
will then merge the “passing” (see [protocol 1.3](1_3_QC_Run.docx)
“QC\_Run” for cutoffs) runs of a sample, generate an excel spreadsheet
for that sample, and finally will copy the QC spreadsheet back to the
plugin directory of each run. Figure 1 gives an outline of the process.

***Step 1***: Connect to the proton or PGM from a web browser (safari,
chrome, etc.) by typing the server’s IP address into the browser and
login (See [Appendix I](#AppendixI) of Protocol 1.0 for login and
connection help).

***Step 2***: Select a sequencing run found on the “Data” tab, then
“Completed Runs & Results” sub-tab.

![](media/image5.png)\
***Step 3***: Scroll down to the bottom of the selected run and click
the button “Select plugins to run.” There you will see a list of plugins
available for this server. If the run is archived, unfortunately the
plugin cannot be used. I have another script to push archived runs, but
it must be run separately.

![](media/image6.png)![](media/image7.png)

***Step 4***: Select the plugin “QCRunTransfer.” If you do not see it,
then the plugin has not yet been loaded onto your current server. See
[Appendix I](#Appendix_I) for instructions on how to download the
plugin.

![](media/image8.png)***Step 5***: Run the plugin. See the screenshot to
the right for instructions.

- If your project is not found, then the project JSON file has not yet
been made. I plan to add settings later on to set a project’s settings,
but for now, I (or your local bioinformatician) will have to handle
that.

- I am planning on adding an option to have the server email you when
the job is finished.

***Step 6***: Understand the plugin output. See A and B for screenshots
and descriptions of the output.

***Step 7***: Retrieve the output files. The *QC\_sample.py* script
running on the analysis server will copy the output excel file and log
file to the plugin output directory. I do not yet know how to show these
files in a “pretty fashion” with a nice download button. But here is the
method to retrieve the output files:

<span id="Appendix_I" class="anchor"></span>***\
***

***Appendix I - Download the QCRunTransfer Plugin to Proton or PGM
Server Using Github***:

To be finished.

