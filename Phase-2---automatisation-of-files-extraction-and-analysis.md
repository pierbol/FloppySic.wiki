In the second phase of this forensic, we'd like to automatize the differents actions we decided to do.
Here are the actions :
* floppy mounting
* directories creation
* md5 of the floppy and store in the dedicated logs folder
* floppy listing and results storing in the dedicated logs folder
* floppy iso image
* image compress in read only mode
* iso files content listing
* fls files listing
* E01 file creation + md5 generation
* E01 files content listing
* CVS format conversion for timeline use
* new file,creation with the 2 md5 for comparison.
* floppy unmouinting


# 0 - Prequisites
sudo apt-get install sleuthkit <BR>
sudo apt-get install dc3dd <BR>
sudo apt-get install ewf-tools <BR>
sudo apt-get install mksquashfs <BR>

# 1 - Data acquisition

Floppy drive cloning using dc3dd
Forensic in progress.... <BR> <BR>
#!/bin/bash <BR>
#Mount floppy disk <BR>
sudo mount /media/floppy0  <BR>
#Create directories <BR>
sudo mkdir ~/forensic/floppy$1 <BR>
sudo mkdir ~/forensic/floppy$1/logs <BR>
#Make Md5 <BR>
sudo md5sum /dev/fd0 > ~ /forensic/floppy$1/logs/md5floppy$1.txt <BR>
 <BR> <BR>
#List files content <BR>
ls -lisa /media/floppy0 > ~ /forensic/floppy$1/logs/lslisafloppy$1.txt <BR>
ls /media/floppy0 > ~/forensic/floppy$1/logs/lsfloppy$1.txt <BR> <BR>
#Make image file <BR>
sudo dc3dd if=/dev/fd0 of=~/forensic/floppy$1/forensic$1.iso log=~/forensic/floppy$1/logs/logsforensic$1Iso.log.txt  <BR> <BR>
#Make read only file <BR>
sudo mksquashfs ~/forensic/floppy$1/forensic$1.iso ~/forensic/floppy$1/floppy$1squashfs.gzip <BR> <BR>
#List of iso files <BR> 
file ~/forensic/floppy$1/forensic$1.iso > ~/forensic/floppy$1/logs/logfile$1.txt <BR> <BR>
#Log fls <BR>
sudo fls ~/forensic/floppy$1/forensic$1.iso > ~/forensic/floppy$1/logs/logfls$1.txt <BR> <BR>
#Change directory <BR>
cd floppy$1 <BR> <BR>
#acquire file E01 <BR>
yes "" | sudo ewfacquire /dev/fd0 -D floppy$1 -e floppysic -C 1.1 -N floppy$1 -E $1 -D floppy$1 -t floppy$1 -l ~/forensic/floppy$1/logs/ewfacquire$1.txt -m removable -M physical -f encase6 -c deflate -o 0 -B 737280 -S 1.4 -P 512 -g 64 -b 64 -w <BR> <BR>
#List files and directories in disk image <BR>
sudo fls -r -m "/" -i ewf floppy$1.E01 >> ewf$1.txt <BR> <BR>
#Make timeline in csv format <BR>
sudo mactime -b ewf$1.txt -d > mactime$1.csv <BR> <BR>
#return in main directory <BR>
sudo touch /home/floppysic/forensic/floppy$1/logs/comparmd5$1.txt <BR> <BR>
#creatind md5 beafore and after comparaison file <BR>
sudo cat /home/floppysic/forensic/floppy$1/logs/md5floppy$1.txt /home/floppysic/forensic/floppy$1/logs/ewfacquire$1.txt > /home/floppysic/forensic/floppy$1/logs/comparmd5$1.txt <BR>
cd .. <BR>

#unmount floppy <BR>
sudo umount /media/floppy0 <BR> <BR>

# 2 - Data analysis <BR>