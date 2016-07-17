Within the lab, we have a Networked Attached Server (NAS). This allows you to store large files for all your projects. We have about 24TB on ClifNAS and soon ~70TB on our new NAScar. Below are some tips for using the NAS in our lab.

1. The NAS is only accessible on STANFORD campus networks (Stanford Wifi, Stanford Ethernet, Chairbot). If you need access from home, either on the cesspool of Stanford Residences or off campus you need to connect through VPN. Instructions for setting up VPN here: https://uit.stanford.edu/service/vpn (see "getting started”)

2. The NAS has a Gigabit ethernet connection in our lab. At best you will get 100MB/s transfer speeds. These are usually only achievable when you are physically in CDR and connected to Ethernet. I recommend using Ethernet for most NAS work.

3. You can connect to the NAS through 3 methods:

        1. SAMBA - windows file sharing - smb://clifnas.stanford.edu
                This is the preferred way to connect to the NAS. For ClifNAS, it is only accessible inside of CDR. On a Mac, use smb://nascar.stanford.edu or smb://clifnas.stanford.edu. On Windows use \\nascar.stanford.edu or \\clifnas.stanford.edu

	2. WebDAV - https://clifnas.stanford.edu:5006 (note the https)
		This is the most accessible connection and is available on all connections (Wifi, Ethernet, VPN)


	3. AFP - apple file protocol - afp://clifnas.stanford.edu
		This is only accessible inside of CDR. Allows easy connection to Mac computers.

4. Remember your passwords. The only way to reset passwords is to email me and have me reset it. I am looking into a way to reset your own passwords now, but for the time being, please remember your passwords!

5. Don’t use spaces in file names. This can cause problems later on when trying to access files programmatically. Do this: “DriverCam”, Not this: “Driver Cam"

6. Give descriptive names to your file folders. This makes it easier to find things later. For example, with all the GoPro data, I recommend a file structure of “DriverCam”, “RoadCam”, “OBDData”