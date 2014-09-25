* Download the client RPMs that are compatible with your system (Linux x86_64) for the client software from [IBM](https://www-304.ibm.com/support/docview.wss?uid=swg21239415). Create a directory to download the software to and navigate to it.

```
$ mkdir tsm

$ cd tsm

$ wget ftp://public.dhe.ibm.com/storage/tivoli-storage-management/maintenance/client/v7r1/Linux/LinuxX86/BA/v711/7.1.1.0-TIV-TSMBAC-LinuxX86.tar
```
* Download and install additional software that is required for the installation
```
$ sudo apt-get install ksh libstdc++5 alien
```
* Unpack the archive
```
$ tar xvf 7.1.1.0-TIV-TSMBAC-LinuxX86.tar
```
* Use alien to convert the RPM packages into debian versions. Example:
```
$ sudo alien -g TIVsm-API.i386.rpm
```
Run sudo alien -g xxx.rpm on the rest of the packages, i.e. TIVsm-API64.i386.rpm, TIVsm-BA.i386.rpm, gskcrypt32-8.0.13.4.linux.x86.rpm, gskcrypt64-8.0.13.4.linux.x8664.rpm, gskssl32-8.0.13.4.linux.x86.rpm, gskssl64-8.0.13.4.linux.x8664.rpm

* Change directory names from debian to DEBIAN for example:
```
$ sudo mv TIVsm-API-7.1.1/debian TIVsm-API-7.1.1/DEBIAN
```
Do this for rest of the packages, i.e. API64, BA, gskcrypt32, gskcrypt64, gskssl32, gskssl64

* Edit the control files in each of the packages, i.e. open the file with:
```
vim TIVsm-API-6.2.2/DEBIAN/control
```
Edit it to read as follows:
```
    remove blank line after "Maintainer:" line

    in "Architecture:" line change "i386" to "amd64"

    delete "${shlibs:Depends}" in "Depends:" line

    join the two "Description:" lines into one line

    insert line "Version: 7.1.1"

    delete last two lines " ." and " (Converted..."

    append an empty line as last line
```
Do this for the control file in each of the packages.

* Change the permissions of the postinst file to 775 in each of the packages, e.g:
```
$ sudo chmod 775 TIVsm-API-7.1.1/DEBIAN/postinst
```
* Create the .deb files for each of the packages.Example:
```
$ dpkg -b TIVsm-API-7.1.1
```
* Install the .deb file for each of the packages. Example:
```
$ sudo dpkg -i TIVsm-API-7.1.1.deb
```
* TSM is installed by default in the directory /opt/tivoli/tsm/. Navigate into the directory /opt/tivoli/tsm/client/ba/bin and create a file called dsm.opt and add to it the following line SErvername xxx-xxx-xxxx where xxx-xxx-xxx is the tsm server name where the backups will be kept.

* While still in the same directory, /opt/tivoli/tsm/client/ba/bin, create the file dsm.sys and edit it as follows:
```
SErvername xxx-xxx-xxx
COMMMethod TCPip
TCPPort 1500
TCPClientPort 1501
TCPServeraddress xxx-xxx-xxx.example.com
PASSWORDAccess generate
NODEName yourserver.example.com
Inclexcl /opt/tivoli/tsm/client/ba/bin/inclexcl.txt
SCHEDLOGNAME /var/log/tsm/dsmsched.log
ERRORLOGNAME /var/log/tsm/dsmerror.log
SCHEDLOGRETENTION 7 D
ERRORLOGRETENTION 7 D
schedmode prompted
managedservices schedule
```
Refer to the IBM TSM documentation website for what the options do.

* While still in the same directory, /opt/tivoli/tsm/client/ba/bin, create the file inclexcl.txt and add the directories or files that you do not want to backup.

* Navigate to the directory, /var/log/ and create a directory called tsm. Change the ownership and permissions as below with user changed as appropriate. This is where the TSM client will keep its log files.
```
$ cd /var/log/
$ sudo mkdir tsm
$ sudo chown -R user:root tsm
$ sudo chmod 755 tsm
```
* Run
```
$ ldd /usr/bin/dsmc
```
If it gives the error, not a dynamic executable, install the following:
```
$ sudo apt-get install ia32-libs
```
* Print shared dependency libraries using:
```
$ ldd /usr/bin/dsmc
```
If any is missing do the following:
```
$ sudo vim /etc/ld.so.conf.d/tsm.conf
```
Add the following lines to the file and then save it:
```
/opt/tivoli/tsm/client/api/bin/
/opt/tivoli/tsm/client/api/bin64/
/usr/local/ibm/gsk8_64/lib64/
/usr/local/ibm/gsk8/lib/
```
Create the necessary library links with the following command:
```
$ sudo ldconfig
```
* Navigate to /opt/tivoli/tsm/client/ba/bin and create a soft link as follows:
```
$ sudo ln -s /opt/tivoli/tsm/client/lang/EN_US
```
* Run
```
$ sudo dsmc
```
If everything is working as expected, tsm asks for your node user id. Ignore it by hitting Enter and it asks for the password. This is the password that was configured in the TSM Server. Enter it and you get a tsm terminal. Execute q sess and it should print out something. Run quit to exit the terminal. Run sudo dsmc again and this time it should not ask for your password since you have passwordaccess generate in your dsm.sys file. Quit the terminal.

* Run 
```
$ dsmc incremental
```
to do an initial backup of your entire server. This will take some time depending on the size of your system.

* Run 
```
$ sudo service dsmcad start
``` 
to start the TSM Scheduler. The script for automatically starting this deamon on reboot should have been written to /etc/init.d/dsmcad during installation. 
Run 
```
ps -e | grep dsmcad
``` 
to ensure that the TSM Scheduler process is running in the background.

* Navigate to /var/log/tsm and open the dsmsched.log file and check when the next scheduled back is to be done. If the scheduler is able to connect to the server, file will have a print of the next schedule that was configured in the TSM Server.

## Resources 
* [UF](https://open-systems.ufl.edu/ubuntu_client)
* [Azalea Says](http://azaleasays.com/2010/07/15/install-ibm-tsm-client-on-ubuntu-amd64/)
* [Shell Hacks](http://www.shellhacks.com/en/HowTo-Install-TSM-Client-on-CentOS-RHEL)
* [IBM](http://www-01.ibm.com/support/knowledgecenter/api/content/SSGSG7_7.1.1/com.ibm.itsm.client.doc/t_inst_linuxx86client.html#t_inst_linuxx86client)