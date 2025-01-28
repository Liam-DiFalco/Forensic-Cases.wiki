### Volume Shadow Copy


### Fixing drives


### NTFS Forensics
MFTECmd.exe -f 'path/to/%J --csv D:\output\ -csvf usnjournal1.csv

filter for **deleted**

filter for **newname and oldname**, and look for entry number and see which file and what they have been renamed too as they have the same entry number

when you download a file off file off the internet it will create a zone identifier, it will create an ads, alternative data stream. Use filter **NamedateExtended and StreamChange**


When looking for if a file has been ran or deleted, look for a name change, for example if you had a file named hello.txt, and if you use sdelete it will uniquely identify when a file is deleted with a bunch of As

if you see a file that has alot of A-Zs based on the mft entry 

Crypt and Decrypt and Sdelete are used alot

**Carving**

These images mounted with windows systembypass include an Unallocated space file.

use qphotorec

Select the drive with the unallocated file

select [UNALLOCATED]

Select file format that you want to retrieve or ignore

letter eat
(also you can check the file slack file as well) 

Arsenal Image mounter is based as heck

# STAY WITHIN SCOPE FOR THESE ASSIGNMENTS DUMBASS
- FOCUS ON THIS USER AND THEIR ISSUE
