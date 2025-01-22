## File System Forensics

Start with Arsenal Recon to mount the evidence file 

* Use Kape to target the freshly mounted drive (whatever drive letter it may be)
* Set one drive part in Kape as a target and find a target destination on your computer.
* Select SANS Triage collection
* Select Process VSCs
---
* Use module options (allows for speedier forensics)
* You can leave module source blank as it will use the same evidence as source for the modules
* **TARGETS ARE FOR COLLECTING THE EVIDENCE MODULES ARE FOR ANALYZING EVIDENCE**
* Select Hayabusa
* Download hayabusa from github for the current version of your windows machine
* Put hayabusa zip into Kape/bin/hayabusa
* Extract zip into Hayabusa folder, rename .exe to hayabusa.exe, and remove zip folder
*Then set a module destination and select ignore FTK warnings 
* **HIT EXECUTE!**

---

### Using MFTecmd [file system only forensics]

* In a windows command prompt:
~~~ 
mftecmd -f ..\file\to\evidence\$mft --body .\ --body namewhatyouwant.body --blf --bdl C: 
~~~

  * run this from the directory where you would like to store the .body file
  * a body file is a intermediate file formate for metadata and a timeline.

---

### Using Mactime [LINUX]
* -b - specifies body files
* -d - output in csv
* -z - specify timezone
  * try to use UTC always to save yourself a headache in the future
* eg:
~~~ 
mactime -d -b mfttimelinefile.body -z UTC > mft1.csv
~~~
~~~
sudo sed -i 's/\//\\/g' mft1.csv                 #this is to fix the backwards directory slashes /\
~~~
* to narrow down your search to a time frame add a time section in the generation of the .csv. EG:
~~~ 
mactime -d -b mfttimelinefile.body -z UTC 2023-11-01..2023-12-31 > mft2.csv
~~~

## Dump your freshly minted CSV into Eric Zimmermans Timeline Explorer!

* We will want to lower the amount of things we are looking that to further reduce our workload, such as signature blacklisting or using a
database of well known executables that you can blacklist. 
  * NSRL Database of known good executable hashes
    * it is 70 terabytes but has a smaller version that is 2 terabytes in size


### Log2timeline.py [filesystem and process timeline]
* --parsers
  * the artifacts to be analyzed
  * can reach from win7 to iOS for specific artifact types to use (jumplist, powershell, recyclebin, etc)
  * you can use a variety of different parsers together using commas, you can exlude a feature of a parser with an ! and you can create your own custom parser selection by putting all the parsers and modules that you would like into a text file. The flag for your own custom file is -f

EG:
~~~
log2timeline.py --timezone UTC --parsers 'win7'--storage-file --storage-file kape.plaso /mnt/d/for480/kape/target/e/ #Everything on the machine

log2timeline.py --parsers 'mactime' --storage-file kape.plaso mft.body #Everything off the mft.body file

psort.py --output-time-zone 'UTC' -o l2tcsv -w supertimeline.csv kape.plaso "(date >= DATETIME('2023-11-01T00:00:00.000') AND date <= DATETIME('2023-12-31T00:00:00.000'))" #everything process and FS related narrowed down to a time between a certain date and time
~~~

---

## Dump your freshly minted CSV into Eric Zimmermans Timeline Explorer!

* **Supertimelines can show specific categories of data in timeline explorer, including but not limited too**
  * File opening
  * Web History
  * Deleted Data
  * Execution
  * Device or USB Usage
  * Folder Opening
  * Logfile

* **timeline explorer can show hostname and username, neither of which are useful when analyzing windows systems, but are really useful in linux**

* **timeline explorer can filter out quite alot by using the funnel and selecting does not contain "X" and if you do edit filter you can add as many filters as you want like scratch coding**

* **Inode in timeline explorer shows the MFT record number on windows and on linux its INODE**
* **macb in timeline explorer stands for Modified, Accessed, MFTRecordChange, Born(file/directorycreation)**
  * If a malware drops a new file on the system one of the only macb entries will be is b or maybe M,c,B which would be within fractions of seconds apart from eachother
  * theres alot of logic around macb so think think think think!

---

**Bad summary**
Aquire your evidence
get a timeline for your MFT - if just inerested in file activity put in mactime
after aquiring thru Kape target point your target at your Kape results
you can mount your evidence and point your supertimeline towards the evidence