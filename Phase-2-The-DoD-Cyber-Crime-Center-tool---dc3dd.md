# 1- Floppy drive cloning using dc3dd
Forensic in progress....

sudo mount /media/floppy0 <BR>
sudo dc3dd if=/dev/fd0 of=~/forensic.name.iso log=forensic.log.txt <BR>
sudo umount /media/floppy0