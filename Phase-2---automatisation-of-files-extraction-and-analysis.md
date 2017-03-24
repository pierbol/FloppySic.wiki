# 0 - Prequisites
sudo apt-get install sleuthkit
sudo apt-get install dc3dd
sudo apt-get install ewf-tools
sudo apt-get install mksquashfs

# 1 - Data acquisition

Floppy drive cloning using dc3dd
Forensic in progress....




#!/bin/bash <BR>
sudo mount /media/floppy0 <BR>
sudo dc3dd if=/dev/fd0 of=~/forensic$1.iso log=forensic$1.log.txt _// The DoD Cyber Crime Center tool dc3dd_<BR>

sudo umount /media/floppy0 <BR>

./open.sh numberfloppy

#2 - Data analysis