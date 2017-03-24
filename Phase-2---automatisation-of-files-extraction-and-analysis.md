# 1- Mounting

Floppy drive cloning using dc3dd
Forensic in progress....

#!/bin/bash <BR>
sudo mount /media/floppy0 <BR>
sudo dc3dd if=/dev/fd0 of=~/forensic$1.iso log=forensic$1.log.txt _// The DoD Cyber Crime Center tool dc3dd_<BR>

sudo umount /media/floppy0 <BR>

./open.sh numberfloppy