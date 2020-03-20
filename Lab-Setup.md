To enter the Testbed, you have to ssh into school, with school credentials, don't use the school gateway/router to run any code. More information can be found [here](http://computing.help.inf.ed.ac.uk/external-login)

Then, you have to ssh into terra -- will provide IP information soon, with school credentials, DO NOT USE terra to run any code.

At that point you can ssh into any machine. You can check the status of every machine via IPMI, you can reboot any machine via IPMI, you can connect to each machine serial line from terra, using minicom.

# Current Hardware Testbed
![](hardware/Picture1.png)

# Future Hardware Testbed
![](hardware/Picture2.png)

## terra 
* Role: Entry Box/Gateway
* Product: Dell PowerEdge R240
* Processor#0: Intel E?
* RAM: 16GB
* Disk#0: 
* Disk#1:
* Disk#2:
* Network#0:
* Network#1:

## pluto
* Role: Load generator
* Product: Dell PowerEdge R440
* Processor#0: Intel E?
* RAM: 64GB
* Disk#0: 1TB
* Disk#1: 1TB
* Network#0:
* Network#1:
* Network#2: Broadcom smartNIC 25GbE

## luna
* Role: large x86 machine
* Product: Dell PowerEdge R7425
* Processor#0: AMD EPYC 7501 2.0GHz/2.6GHz, 32C/64T, 64M Cache
* Processor#1: AMD EPYC 7501 2.0GHz/2.6GHz, 32C/64T, 64M Cache
* RAM: 256GB
* Disk#0: 
* Disk#1: 
* Network#0: 1GbE x2
* Network#1: 10GbE x2
* Network#2: 100GbE x2
* Other#0: Dolphin NTB 16x PCIe gen3

## sole
* Role: large ARM machine
* Product: Gigabyte R181-T92 
* Processor#0: Cavium ThunderX2 32cores, 128threads
* Processor#1: Cavium ThunderX2 32cores, 128threads
* RAM: 256GB
* Disk#0:
* Disk#1:
* Network#0: 1GbE x2 ?
* Network#1: 10GbE x2 ?
* Other#0: Dolphin NTB 16x PCIe gen3

# Administration
## Finding IPs

On terra, run following command to list IPs:
cat  /var/lib/dhcp/dhcpd.leases

A machine has multiple IP addresses. Usually, in the latest servers, the IP for the machine, the one that you use to ssh to it, is different from the one that you use for IPMI. IPMI has its own IP. For the current servers the IPMI IP is the one that in the leases shows as “iDRAC …” or “GIGABYTE …”. The user/password s of IPMI are different based on the machine.

## Check Status, Start and Stop
Use IPMI to turn check status and on/off machines.

To ceck status
 
antonio@terra:~$ ipmitool -I lanplus -H 192.168.1.20 -U admin -P password chassis power status
Chassis Power is off

To turn it on, just do

antonio@terra:~$ ipmitool -I lanplus -H 192.168.1.20 -U admin -P password chassis power on
Chassis Power Control: Up/On

And off, do
antonio@terra:~$ ipmitool -I lanplus -H 192.168.1.20 -U admin -P password chassis power off
Chassis Power Control: Down/Off

## Serial Connections

 

About the serial connection. There is no /dev/ttyS3 – I never wrote that.

 

On terra you can minicom to

/dev/ttyUSB0 à Broadcom smartNIC (installed in pluto) <<< DO NOT TOUCH THIS AT THE MOMENT

/dev/ttyUSB1 -> luna

/dev/ttyUSB2 -> pluto

/dev/ttyUSB3 -> sole

Please be aware of the connections

Terra /dev/ttyUSB1 ---connected to--- Luna /dev/ttyS1 <<< THERE IS A COSOLE ON THIS, THUS DON’T PLAY WITH IT

Terra /dev/ttyUSB2 ---connected to--- Pluto /dev/ttyS1 <<< THERE IS A COSOLE ON THIS, THUS DON’T PLAY WITH IT

Terra /dev/ttyUSB3 ---connected to--- Sole /dev/ttyAMA0 <<< THERE IS A COSOLE ON THIS, THUS DON’T PLAY WITH IT

## Credentails

USR aman PWD aman
USR amir PWD amir
For pluto the USR is root, the PWD is calvin.

## Notes 
* please do not turn on/off terra. (at the moment you shouldn’t be able to.) If you do so, someone have to go to the Univ… check the wiki for examples but for sole
* PLEASE, TURN OFF COMPUTERs THAT ARE NOT USED – they are in my office, the temperature may go up uncontrollably
Another point from your emails

 

NEVER CONNECT TO SERVER WITH ROOT

 

First connect to machines with your user name/password, then do sudo

 

Please DO NOT CHANGE this

 

root/calvin is for IPMI only

 

admin/password is for IPMI only

 

If you are not familiar with IPMI please study it. Be careful when you change things via IPMI we may lost the access to servers. It is very possible that I cannot go to the university to fix them for quite some time. BE CAREFUL, IF YOU ARE UNSURE DON’T DO OR ASK ME BEFORE DOING.