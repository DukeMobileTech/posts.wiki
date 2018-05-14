* Download the client DEB files compatible with your system (Linux x86_64) using the steps below.

```
$ mkdir tsm

$ cd tsm

$ wget ftp://ftp.software.ibm.com/storage/tivoli-storage-management/maintenance/client/v8r1/Linux/LinuxX86_DEB/BA/v814/8.1.4.0-TIV-TSMBAC-LinuxX86_DEB.tar
```
* Unpack the archive
```
$ tar xvf 8.1.4.0-TIV-TSMBAC-LinuxX86_DEB.tar
```
* Install the 64-bit GSKit packages, the API, and the backup client.
```
$ sudo dpkg -i gskcrypt64_8.1.4.linux.x86_64.deb gskssl64_8.1.4.linux.x86_64.deb
$ sudo dpkg -i tivsm-api64.amd64.deb
$ sudo dpkg -i tivsm-ba.amd64.deb
```
* TSM is installed by default in the directory /opt/tivoli/tsm/. Navigate into the directory /opt/tivoli/tsm/client/ba/bin and create a file called dsm.opt and add to it the following line ```SErvername xxx-xxx-xxxx``` where xxx-xxx-xxx is the tsm server name where the backups will be kept.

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
$ sudo dsmc
```
If everything is working as expected, tsm asks for your node user id. Ignore it by hitting Enter and it asks for the password. This is the password that was configured in the TSM Server. Enter it and you get a tsm terminal. Execute ```q sess``` and it should print out something. Run ```quit``` to exit the terminal. Run ```sudo dsmc``` again and this time it should not ask for your password since you have passwordaccess generate in your dsm.sys file. Quit the terminal.

* Run the below command to do an initial backup of your entire server. This will take some time depending on the size of your system.
```
$ dsmc incremental
```
* Copy the init script (dsmcad.service) to systemd
```
$ sudo cp /opt/tivoli/tsm/client/ba/bin/dsmcad.service /etc/systemd/system
```
* Enable the dsmcad service so that it can be automatically started at boot.
```
$ sudo systemctl enable dsmcad.service
```
* Start the service using the command 
```
$ sudo systemctl start dsmcad.service
``` 
To ensure that the TSM Scheduler process is running in the background, run the command.
```
ps -e | grep dsmcad
``` 

* Navigate to /var/log/tsm and open the dsmsched.log file and check when the next scheduled back is to be done. If the scheduler is able to connect to the server, the file will have a print of the next schedule that was configured in the TSM Server.

## Resources
* [UF](https://open-systems.ufl.edu/ubuntu_client)
* [Azalea Says](http://azaleasays.com/2010/07/15/install-ibm-tsm-client-on-ubuntu-amd64/)
* [Shell Hacks](http://www.shellhacks.com/en/HowTo-Install-TSM-Client-on-CentOS-RHEL)
* [IBM](https://www.ibm.com/support/knowledgecenter/SSEQVQ_8.1.0/client/t_inst_ubuntu_x86_64client.html)
* [IBM](ftp://ftp.software.ibm.com/storage/tivoli-storage-management/maintenance/client/)
* [DO](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units)