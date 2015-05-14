**Protocol 1.1 Organize Sequencing Output Files**

Jeff Law – jlaw@childhooddiseases.org

11/22/2014

***Goal:*** Organize and de-convolute the important files output from a
sequencing run by copying them to another server dedicated to analysis.
Eventually the goal is to make a plugin to be part of the Torrent Suite
(TS) software for running these scripts.

***Script Overview:*** The script
[*start\_Push.sh*](https://github.com/jlaw9/Scripts/blob/master/Push/start_Push.sh)
takes as input a CSV (Comma Separated Value file) which has all of the
run or sample information necessary to push or copy sequencing files of
a sample from a Torrent Suite sequencing PGM or Proton to a specific
project/sample/run directory on another server. **Important note:** This
is simply a push script meaning only files where the script is located
and run can be copied to another location. **Script location**: On
Bonnie’s PGMs and on pluto and mercury, the push scripts are found in
the directory *\~/jeff/Push\_Data*.

Here is an example excel document from the Wales project used to push
the data from the Yale PGM to TRI’s triton:

  -------------------------------------------------------------------------------------------------------------
  **ID **   **Plate Name**   **Plate Cell **   **Case/Control **   **Run ID **   **Barcode No**   **Status **
                                                                                                  
  --------- ---------------- ----------------- ------------------- ------------- ---------------- -------------
  50890-3   case1            A01               1                   291           IonXpress\_001   Pass
                                                                                                  

  50930-3   case1            A02               1                   327           IonXpress\_002   Pass
                                                                                                  

  50201-3   case1            A03               1                   18            IonXpress\_003   Pass
                                                                                                  
  -------------------------------------------------------------------------------------------------------------

Here is that same file after exporting it as a CSV from excel:

ID ,Plate Name,Plate Cell ,Case/Control ,ROT ID ,Barcode No,Status

50890-3,Case1,A01,1,291,IonXpress\_001,Pass

50930-3,Case1,A02,1,327,IonXpress\_002,Pass

50201-3,Case1,A03,1,18,IonXpress\_003,Pass

This is the format of the input to *start\_Push.sh*. If no barcodes are
provided, then the script will adapt accordingly.

> ***Important Note:** If using a mac, excel will add a funny character
> to the end of the line on a CSV. This will cause linux to read the
> file incorrectly. To prep the CSV for linux, open the CSV in*
> [*vim*](#Vim) *and type the following two commands:*

*:set fileformat=unix*

*:%s/\\r/\\r/g*

***Server Information:*** For the IP addresses of the servers, see
[Appendix I](#AppendixI) of the protocol 1.0 *Protocols Overview*. If
you are pushing a large number of runs from one server to another, you
do not want to have to type in the password for every file that is
copied. See [Appendix I](#Appx1) for instructions on how to store an
ssh-key from one server to another to bypass having to enter a password.

***Step 1:*** Run *start\_Push.sh* giving the new server IP address, the
destination path where the files should be placed on the new server, the
CSV, and the log file. *start\_Push.sh* will run all of the next steps
automatically.

*USAGE: bash*
[*start\_Push.sh*](https://github.com/jlaw9/Scripts/blob/master/Push/start_Push.sh)
*\<ionadmin@ipaddress\> \</destination/path\> \<projectFile.csv\>
\<push\_results.csv\>*

*Example: bash start\_Push.sh ionadmin@192.168.200.131
/mnt/Despina/projects/Einstein Einstein\_Runs.csv
Einstein\_Runs\_Push\_Results.csv*

***Step 2:*** Parse the input file line by line and will store the info
of each column separated by a comma. *start\_Push.sh* will then call
*push\_Data.sh* for each line of the CSV to actually transfer the files.

*bash*
[*push\_Data.sh*](https://github.com/jlaw9/Scripts/blob/master/Push/push_Data.sh)

*--user\_server ionadmin@ipaddress*

*--project\_path /dest/path/on/new/server*

*--sample E0001*

*--run\_id 468 (the run ID from the CSV)*

*--run Run1*

*--proton\_name PLU (either PLU or MER)*

*--backup\_path \$BACKUP\_PATH*

*\>\> push\_results.csv \</dev/null &*

<span id="writeJson" class="anchor"></span>***Step 3:*** Generate a JSON
file containing this run’s info using *writeJson.py*. This JSON file
will be used throughout the pipeline to store important run metrics and
metadata. See the protocol
[*Automated\_Scripts.docx*](Automated_Scripts.docx) file for an
explanation of how the JSON file is used*.* Each of the metrics passed
into *writeJson.py* either from the CSV used as input or from the
settings used to call *start\_push.sh* will be added to the json file.

*python*
[*writeJson.py*](https://github.com/jlaw9/Scripts/blob/master/Push/writeJson.py)

*--bam E0001.bam*

*--run\_name Run1*

*--sample E0001*

*--proj\_path /dest/path/on/new/server*

*--orig\_path /path/where/bam/file/was/found*

*--proton PLU or MER*

*--ip\_address 192.168.200.42 (IP address of Triton)*

*--ts\_version 4.2 (TS version used to generate the BAM file. This
information is found in the version.txt file) *

*--json E0001\_Run1.json (JSON file to be made)*

An important note here is that if you are pushing this data to a new
server, the settings found in
[*writeJson.py*](https://github.com/jlaw9/Scripts/blob/master/Push/writeJson.py)
from line 38-45 will need to be edited to represent the correct new
paths to each file found on the new server.

***Step 4:*** Find the following files and prepare them to be copied. If
the rawlib.bam is found in the non-archived directory, the following
files will be copied from there. Otherwise, they will be copied from the
archived location on the server (for pluto: /mnt/Charon/archivedReports
for mercury: /mnt/Triton/archivedReports).

*rawlib.bam*

*rawlib.bam.bai*

*E0001\_Run1.json*

*E0001.amplicon.cov.xls (This will only be copied if Coverage Analysis
was run on the browser)*

*TSVC\_variants.vcf (This will only be copied if TVC was run on the
browser)*

*report.pdf (Contains the run metrics such as % polyclonality. Will be
parsed later in the process.)*

***Step 5:*** Copy (push) the files to the new server using
[rsync](#rsync). Files are copied one at a time to the new server. If
the file already exists on the new server, the file will not be
re-copied. If the copy is successful, the script prints a successful
message to the log file. If the file transfer is unsuccessful either
because of a lost connection or some other reason, the script will try
again in 30 seconds up to 10 times. After that, if the copy is still
unsuccessful, the script will print an error message to the log file and
continue copying the other files listed in the CSV.

*rsync -avz --progress E0001.bam \$Triton:/path/to/E0001/E0001.bam*

***Step 6:*** Check the log *push\_results.csv* file to ensure that all
of the files were copied correctly. If any files are not copied
properly, they might have to be manually copied using [*rsync*](#rsync)
or [*scp*](#scp).

<span id="Appx1" class="anchor"></span>***Appendix I: Password-less
SSH-KEYs.***

SSH stands for Secure Shell. In order to connect from one server to
another server over a network, authentication is required. Normally this
authentication would be a password, but a one time ssh-key “password”
can be generated on your machine and stored on the remote server to give
you “password-less” authenticated access from your machine to the
server. To generate and store this ssh-key, follow the steps below:

***Step 1:*** Generate the ssh-key on your machine (On a mac server or
laptop. I’m not sure how to set up ssh-key’s on windows machines.):

*ssh-keygen -t dsa*

This will ask you for a passphrase that you later given to ssh-add.  It
will create in your *\~/.ssh* directory:

-   id\_dsa - this contains your private key, to be kept secret

-   id\_dsa.pub - this contains your public key that you give to remote
    machines

You should only do the above step once, i.e. you use the same public key
for all remote machines.

***Step 2:*** Copy your private key from your workstation into the
*\~/.ssh* folder of the remote machine:

*scp \~/.ssh/id\_dsa.pub ionadmin@130.132.19.237:\~/.ssh/id\_dsa.pub.W*

Note the .W at the end of the scp command. If you do not append the .W
to the end of the file name, you could overwrite that server’s private
ssh-key.

***Step 3:*** Login to the remote server and append your copied public
ssh-key to that server’s authorized\_keys file:

*cat \~/.ssh/id\_dsa.pub.W \>\> \~/.ssh/authorized\_keys*

*rm \~/.ssh/id\_dsa.pub.W*

