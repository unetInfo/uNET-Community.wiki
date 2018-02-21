###### This has been tested on 14.04LTS, 16.04LTS, and 17.04 Ubuntu.   17.04 is wobbly (even without the uNET extension) so 16.04LTS is the recommended host os.

## Acquire a uNET Address

First, you should request a new uNET address from Andy (andy@unet.technology).  It will likely be of the form:  _uNET-LAB.DTLA-somename_.  If you're eager to play around, you can use one of our generic lab names:

* uNET-LAB.DTLA-marsha
* uNET-LAB.DTLA-bob
* uNET-LAB.DTLA-enos
* uNET-LAB.DTLA-wanda

Since these names are provisioned to multiple entities, however, be careful not to duplicate them within your testing environment, and don't use them in an environment with connection to the open internet.  

For organized deployments of larger numbers of nodes, refer to this document: 
[Entity Names](https://github.com/unetInfo/uNET-Linux-Lab/wiki/Entity-Names)


## Virtual Box Settings

If you're installing onto a Virtual Box VM, create and launch a new VM in the usual way.  16.04LTS is the recommended OS, but others may work. [Here's a link](https://www.ubuntu.com/download/desktop) to download the 16.04LTS.iso.    

uNET itself has a very small footprint, but Ubuntu is a giant resource hog so we suggest configuring your VM to use 8gig of RAM and 20gig of disk space. 

Launch the VM.   Under the _Machine->Settings->Network_ menu, choose "_Network-Bridged Adapter_". This will allow you to launch multiple VMs and they'll share this virtual bridge. 

If you're making clones of snapshots, make sure the master image has its Network set to the default setting _Nat_.  Also choose the option to reinitialize the MAC Address of all network cards.

We recommend installing the latest "Guest Additions" provided by VirtualBox, and then within the VirtualBox "Devices" menu, choosing the "Bidirectional" option under "Shared Clipboards".  This will allow you to copy commands from this installation wiki and then paste them (Shift+Ctrl+V) into the VirtualBox Terminal window for execution.

Prior to installing uNET, we recommend the following optional steps to make the environment consistent with the ones here in the lab:

***

Remove an annoying 'Load Kernel Module Failed' console message by editting the file below, and commenting out the 3 lines at the bottom of the file.

```
sudo vi /etc/modules-loaded.d/cups-filters.conf
```

The file should look like this:

```
# Parallel printer driver modules loading for cups
# LOAD_LP_MODULE was 'yes' in /etc/default/cups
#lp
#ppdev
#parport_pc
```

***

Change the hostname (usually defaults to "template") to match your uNET name in two files:

```
sudo vi /etc/hosts
sudo vi /etc/hostname
```

***

Customize the tty prompt:

```
sudo vi /etc/bash.bashrc
```

and add the line:

```
unet-status -v
```

to the bottom of the file.

***

## Install the Linux kernel extension

```
wget tomandandy.com/unet-install.sh
chmod a+x unet-install.sh
sudo ./unet-install.sh
```

This will install a number of files. You'll eventually be prompted to reboot in order to continue the installation. After the reboot, check the status of uNET using.

```
dmesg | grep unet
```

You should see a log message indicating that uNET has been activated, and several happy-looking crypto messages. The main thing you're looking for is one that says "uNET activated."  If you see this, you can finally, run:

```
sudo unet-provision
```

You'll be prompted for the uNET address you requested / chose earlier.  If there are no error msgs, you're all set.  Check the uNET status with: 

```
unet-status -v
```

Congratulations!

Of course, there's not much you can do with only a single uNET node, so we suggest you repeat this process, choosing a new name and being careful to use the same "Bridged Adapater" settings above, so you'll have two uNET nodes that can see each other.   You can then proceed to the "Testing" section below.

## Testing

_unetdrive_ is the main testing application.

```
sudo unetdrive -h
Usage: unetdrive [options] <server-address>
Options: -[s:w:p:m:i:e:t:hvb]
  -s, --size <arg>     
	Size of packets (default is 1024)
  -w, --wait <arg>     
	Wait between packets (milliseconds, default is 4 - float)
  -p, --protocol <arg> 
	Protol (udp|tcp|ip-raw|unet|unet-raw) unet is default
  -m, --mt <arg>       
	Message type (default is 1200)
  -i, --id <arg>       
	Application id (default is app.chat)
  -e, --endpoint <arg> 
	Endpoint (ip address of server - udp only)
  -t, --target <arg>   
	Target total data to test (in mB)
  -h, --help           
	Print this help and exit
  -v, --version        
	Print version and exit
  -b, --bi-drectional  
	Bidirectional data gathering
```

The purpose of this app is to monitor the uNET network (displaying live entity status information), and to drive data among the uNET entities in several ways. The protocol can also be switched to UDP with the -p option for comparative testing.  Note that for udp, the client will need to provide the IP address of the server using the -e option.

Simply running 

```
unetdrive
```

will display status information about all visible uNET nodes, and their topology.   This information updates automatically as changes in the uNET network take place.


    uNET v 0.24 - ram: 6949.8

    parent: uNET-LAB.DTLA-lee

    #####   ####### #         ###                             ##                    #
     #   #     #    #        #   #                             #       #            #
     #    #    #    #       #     #                            #                    #
     #    #    #    #       #     #         # # ##   ####      #      ##     ####   #   #
     #    #    #    #       ####### ####### ## #  #      #     #       #    #    #  #  #
     #    #    #    #       #     #         #  #  #  #####     #       #    #       # #
     #    #    #    #       #     #         #  #  # #     #    #       #    #       ## #
     #   #     #    #       #     #         #  #  # #    ##    #       #    #    #  #   #
    #####      #    ####### #     #         #  #  #  #### #   ###     ###    ####   #    #
    
    
    
    +--------------------------------------+--------------------------------------+
    |uNET-LAB.DTLA-lee                     |uNET-LAB.DTLA-kubrik                  |
    |parent_connected             ref(186) |child_to_be                  ref(1)   |
    +--------------------------------------+--------------------------------------+
    uNET-LAB.DTLA-malick:app.unetdrive messageType: 52000 role: server peer: uNET-LAB.DTLA-lee:#.0
    pong:sdfsdf
    Listening for clients in 'uNET-LAB.DTLA-malick:app.unetdrive'
    p: ping an entity, e: toggle emissions, c/C: crypto, d/D: debugging, q: quit
    
        
    

You can also use unetdrive to test pushing data over the uNET network using standard linux sockets.   (See the helloworld project for some example code if you're interested in writing your own user space applications that use uNET).

If you launch:

```
unetdrive
```

on a machine with the uNET address _uNET-LAB.broderick_, and on some other machine you launch:

```
unetdrive uNET-LAB.broderick
```

unetdrive will open two-way socket communication between the machines. The first machine (_uNET-LAB.broderick_) is running in "server" mode, and the second is in "client" mode. You can "text chat" between them by typing.   

When two machines are connected in this way, you can initiate a load-test of the data connection, by typing "e" within either machine's running unetdrive instance. There are a variety of options you can adjust with respect to the size / speed / type / amount of data that will be driven. 



There a some other useful scripts located in /usr/local/bin:

```
unet-status
```
Displays version information about the kernel and about the lab tools. The "-v" options adds information about all known entities.

***



```
unet-disable / unet-enable
```
These turn off / on the uNET kernel service.


***


```
uNET-debug <0/1>
```
Turns on or off writing debug info to /var/log/kern.log.



***


```
unet-window-mon <optional-grep-string>
```
Opens up a new terminal window that displays the live output of the debugging console.   Also turns on debugging.  


***

## Updates

Periodically the uNET team will issue updates to the lab software or the kernel itself.  At each system boot, uNET checks for these updates.   The lab software will update itself, but if there's a change to the kernel extension, you'll be asked to manually update the kernel with:

```
sudo unet-install-kernel
sudo reboot
```

Note that when running from VMs (such as VirtualBox), you need to explicitly reboot to have the update checking performed.   Loading from a snapshot won't do this.
