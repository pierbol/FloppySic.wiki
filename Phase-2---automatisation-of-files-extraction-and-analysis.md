# 0 - Prequisites
sudo apt-get install sleuthkit <BR>
sudo apt-get install dc3dd <BR>
sudo apt-get install ewf-tools <BR>
sudo apt-get install mksquashfs <BR>

# 1 - Data acquisition

Floppy drive cloning using dc3dd
Forensic in progress....




#!/bin/bash <BR>
sudo mount /media/floppy0 <BR>
sudo dc3dd if=/dev/fd0 of=~/forensic$1.iso log=forensic$1.log.txt _// The DoD Cyber Crime Center tool dc3dd_<BR>

sudo umount /media/floppy0 <BR>

./open.sh numberfloppy

# 2 - Data analysis