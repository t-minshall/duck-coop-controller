--------------------------------------------------------------------------------------------------------------------------
--------------- Index  ---------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
Sec.	Line	Title																		Notes
0		 32		Starting a Do-Over
1		 46		Get Python running on laptop, run emulation program
2		 55		Board Build / Debug Plan
3		 76		Create the R-Pi Disk
4		 95		Opening a Shell, interacting w/ the R-Pi
5		104		Build/Run a simple program
6		123		Make a program that runs forever
7		149		Make a program that starts on boot-up
8		159		Instal Git-Hub on Pi, Clone a Repository
9		184		Flash LED's based on GPIO inputs
10		227		Write a batch-type script
11		242		Write a batch-type script
12		249		Make the R-Pi work/talk with the PC over USB (for when headless fails)
13 **	267		Creating a stable OS
14		307		Connecting to R-pi via Power-Shell (not Rasberry Connect)
15		324		Installing additional packages												ping, network share
16		352		Re-sizing a Pi Partition
17		371		Saving and restoring an image-file for the Pi-OS
18		388		Managing Network ID & IP
19		401		Managing Versions
20		418		Making a photo-Viewer
21		431		Making a program auto-restart if it crashes
22				
23				
24				
25				
--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 0:  Starting a Do-over  ------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
1) open Pi Imager, make new SD card per section-3 below (Creating the R-Pi Disk)
2) insert SD card, power pi, be patient ... takes 5 min or longer for initial boot-up.
3) open Pi-Connect, connect to a new shell (DOS window) per section-4
4) Update & Install Git per section-8 below (Install Git-Hub on Pi). Be sure to do the "upgrade" part too, which will take 30-60 min.
5) Get background blinker (GPIO-12) running per section-7 below (Make program that auto-starts on boot up)
6) Get batch-file/script running per section-10
7) future:  Update files per section-11
8) future:  doctor remote-connect so it doesn't crash so often (linger)
9) future: learn how to kill a crontab process
10) get T5 working correctly & soldered in

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 1:  Get Python running on laptop, run emulation program  ---------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
To get Python running on laptop, open a DOS-window in this directory, then type 
    'PY DOOR_LIFT.PY'      (or whatever other program you wish to run. DOS is NOT case sensitive, so upper-case was done just for emphasis.)
    
To get Python running on a Raspberry ...
IDK

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 2:  Board Build / Debug Plan  ------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
Steps:
x  1) Build program to blink a LED on GPIO-18 [blink18.py or blink-always.py using spare]
x  2) Test program on breadboard.
x  3) Build PCB to include power-supply (7805 & Caps), LED-10 & interconnect-header.  Verify 5/12 volts exist where expected
x  4) Connect Pi, verify Python can blink LED.
   5) Add X1 & X-pwr connectors, jump pins 3-4, verify 12V exists where expected (V-ctrl). Add LED-8 & verify it runs when X1-3 & 4 are jumpered.
x  6a) Test both 18/23 on breadboard. see program blink-18-23.py
   6b) Add T5 & components to drive 1 leg of H-bridge (board only, no relay). Test to ensure PY can control T5's LED.
   7) Add relay, verify PCB/PY can blink one relay correctly.
   8) Build PY program to "blink" the full H-bridge and LED-10 together (about 2 seconds in one direction, then 2 seconds in reverse).
   9) Add balance of H-bridge relays, find a dummy 12V-dc motor, and verify system can spin motor forwards/backwards.
  10) Test H-bridge blinker on real hoist (set door mid-travel first). Make sure there's a way to easily cut power.
  11) write PY program to read various inputs & display status on LED-10 (OK to require recompile for each input).                                                           Ensure we can read 3-button controller, limit/torque switches ... 6 inputs in total.                                                                                   Extra credit if PY can read input, then blink "X" number of times, depending on which input it was.
  12) write PY program to read 3-button controller & blink LED-10 at 3 different speeds, depending on which button is pressed (off if none).
  13 Complete board build
  14) Write PY to control latch based on 3-button input (up=hard-latch, down=soft-latch).
  15) Write PY to control winch & latch, test, implement

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 3:  Create the R-Pi Disk  ----------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
Creating the R-Pi Disk // Creating an Image of the OS on an SD card:
1) open Raspberry Pi Imager
2) put SD card into computer slot (dismiss any Dropbox prompts, note drive letter)
2) select correct Pi (pi zero W)
3) select OS (PI OS Other, Pi OS Lite)
4) select drive, making sure it's what you saw when SD card inserted
5) provide computer-name for Pi (duckie-01)
6) Ensure city/timezone/keyboard selections are correct
7) Provide username & password (duckie, quack)
8) provide SSID & password for home network
9) enable SSH, select using password authentication
10) enable raspberry pi connect. press "open pi connect" button, then selet "create auth key and launch imager.
11) select "open rpi imager callback relay EXE"
12) change window back to Imager, verify a code exists in the authentication token box, then hit "Next"
13) Select "Write" to write a blank OS image to the SD card

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 4:  Opening a Shell, interacting w/ the R-Pi  --------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
Interacting with the R-pi once an image is created: getting a shell to open
1) remove SD card from computer (assuming it was just written per the section above)
2) insert SD card into R-pi, then power the PI.  Wait ~5 minutes until system fully booted.
3) open router home-page, look at connected devices, keep refreshing until "duckie" appears. Note: it may be necessary to refresh the R-pi connect chrome page ... not sure.
4) Go back to "connect" window in Chrome (https://connect.raspberrypi.com/devices), select the "connect" button for the R-pi

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 5:  Build/Run a simple program  ----------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
Create simple program to blink a LED on GPIO-18
1) with the R-pi connected per above, in the shell-screen, type the following
    sudo nano blink18.py (this opens the nano text editor, editing the Python file blink18.py)
    {enter password if req'd: quack}
    from gpiozero import LED
    import time
    led=LED(18)
    for _ in range(15):
        led.on()
        time.sleep(0.5)
        led.off()
        time.sleep(0.5)
    <Ctrl-S> <Ctrl-X>
2) put LED/resistor between pins 9 & 12 (Gnd & GPIO-18)
3) type "python blink18.py", observed LED blinks 15 times
    
--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 6:  Make a program that runs forever  ----------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
Make program that runs forever
1) type "sudo nano blink16-always.py"
    {enter password if req'd: quack}
    from gpiozero import LED
    import time
    led=LED(16)
    #while True:
    #    led.on()
    #    time.sleep(0.5)
    #    led.off()
    #    time.sleep(0.5)
    while True:
        for _ in range(3):
            led.on()
            time.sleep(0.3)
            led.off()
            time.sleep(0.2)
        time.sleep(0.8)
    <Ctrl-S> <Ctrl-X>
2) put LED/resistor between pins 9 & 36 (Gnd & GPIO-16)
3) type "python blink16-always.py", observed LED blinks and never stops.
4) press <Ctrl-C> to exit

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 7:  Make a program that starts on boot-up  -----------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
Make program that auto-starts on boot-up
1) get a program working. In this case, use blink16-always.py, from above
2) type "sudo crontab -e", then enter the line below ... (enter password "quack" if needed) (select option-1 to use nano, if needed)
3) down-arrow to the bottom of the page, add the line
@reboot python /home/duckie/duck-coop-controller/blink16-always.py &
<Ctrl-S> <Ctrl-X>

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 8:  Instal Git-Hub on Pi, Clone a Repository  --------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
Install Git-Hub on Pi, clone files from repository.  
Video Source:  https://www.youtube.com/watch?v=9CULlsc5BBU
Instructions:  Open shell, type:
    sudo apt update (enter password "quack" if needed)
    sudo apt upgrade (
                        this wasn't in initial source-instructions, but probably best if done ... 
                        Update fetches list of sw packages
                        Upgrade actually installs them    
                        Note: this will crash the shell and mess up future upgrades, fixed in following steps
                    )
Assuming the shell crashed and messed up the apt-install process ...
    type "sudo crontab -e" (open the crontab list, so we can fix the apt-installer during bootup ... not within a shell that will crash and kill the update)
    at the bottom of the file, add the line "@reboot sudo dpkg --configure -a"
    reboot the R-pi (power cycle, or type "sudo reboot")
    remove the line in crontab recently added (or comment with a "#" prefix)
Continue w/ Git installation
    sudo apt install git -y
    git clone https://github.com/t-minshall/duck-coop-controller
To update Pi-local files, cd to the clone-directory, then type
    git pull


--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 9:  Flash LED's based on GPIO inputs  ---------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
#Write program to read inputs & flash LED appropriately based on which input is detected
#Tutorial source:  gpiozero docs page (https://gpiozero.readthedocs.io/en/stable/recipes.html)
#Read input, flash light
from gpiozero import LED, Button
import time

#Define sub-routines
def Flash_LED():
    print("Button detected")
    
#Define all IO ports
led=LED(18)
buzzer=LED(25)
btn_open=Button(5)
btn_close=Button(6)
btn_stop=Button(13)
sw_open=Button(19)
sw_close=Button(26)
sw_torque=Button(20)
sw_latch=Button(21)
H_PL=LED(17)
H_PR=LED(27)
H_NL=LED(22)
H_NR=LED(23)

#main program
btn_open.when_pressed = Flash_LED
btn_close.when_pressed = Flash_LED
btn_stop.when_pressed = Flash_LED
sw_open.when_pressed = Flash_LED
sw_close.when_pressed = Flash_LED
sw_torque.when_pressed = Flash_LED
sw_latch.when_pressed = Flash_LED

#hang program, let "when_pressed" interrupts execute
#not sure how to debounce
#not sure how to prevent alternate inputs from interfering
#not sure how to pass an argument to "Flash_LED" so it can be more uniquely responsive
pause()

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 10:  Write a batch-type script  ----------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
Create a batch-type script
from shell window, create text-file (with .sh extension) ... eg
    sudo nano dc.sh (or copy from repository into root)
    enter appropriate command-line commands ... eg
        cd ./duck-coop-controller
        pwd
        ls
    make it executable ... type
        chmod +x dc.sh
    run the script/batch-file, preceeding the file-name with ". " (to "source" the script)
        . dc.sh (or type "source dc.sh")

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 11:  Write a batch-type script  ----------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
From root-shell type:
    sudo apt update
    sudo apt upgrade

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 12:  Make the R-Pi work/talk with the PC over USB (for when headless fails)  -------------------------
--------------------------------------------------------------------------------------------------------------------------
************ did not work for me ... crap!
Source video:  https://www.youtube.com/watch?v=DtscCh6bv3Q
Install Notepad-plus-plus from https://notepad-plus-plus.org/
Burn Pi image, but don't remove SD card yet
Launch Notepad++
    edit file "cmdline.txt", insert the following at the very end (space after last existing character)
        modules-load=dwc2,g_ether (no extra CR's, just 1 long line, with space on either side of inserted code)
    edit file "config.txt", and add the following line to the bottom (under the [all] section)
        dtoverlay=dwc2
Remove SD card, insert into R-pi.  Power R-pi through the power-connector, give it ~5 min to fully boot for 1st time.
Test that SSH works correctly via wi-fi (or using connect.raspberrypi.com)
remove power, connect R-pi with data-cable to data-port (make sure power-port was unplugged)

data-port with correct USB-cable.

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 13:  Creating a stable OS  ---------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
1) Create a new SD card
2) launch a shell
3) type sudo apt update
4) type sudo crontab -e
5) scroll all the way down, add the lines:
    @reboot echo "cd duck-coop-controller" > /home/duckie/dc.sh && echo "ls" >> /home/duckie/dc.sh && chmod +x /home/duckie/dc.sh &
    @reboot sudo apt update > /home/duckie/update.txt && sudo apt upgrade -y > /home/duckie/upgrade.txt &
    #@reboot sudo dpkg --configure -a > /home/duckie/dpkg.txt &
	#rpi-connect restart
    #@reboot python /home/duckie/duck-coop-controller/blink-always.py &
    #@reboot python /home/duckie/duck-coop-controller/blink-all.py &
	ctrl-s & ctrl-x to save/exit
6) reboot the Pi (type "sudo reboot", password "quack") and go away for 1 hr (while upgrade happens)
	6.1) watch the upgrade.txt file, make sure it stops appending for a bit before rebooting (man upgrade.txt)
7) open shell, verify dc.sh file exists. Re-run "sudo apt update" again, verify it shows only 1-4 files.  If it still shows dozens, reboot again.
8) edit crontab to comment out the first 2 added lines (create dc.sh, perform iupdate/upgrade) & uncomment #4 (python)
    note: if step-9 fails, execute steps 8.1 - 8.3, then re-try step 9. 
    8.1) edit crontab to comment out the first 2 added lines (create dc.sh, perform update/upgrade) & uncomment #3 (dpkg)
    8.2) reboot again, but only wait 5 minutes
    8.3) edit crontab to comment out the dpkg line and un-comment the rpi-connect & python lines (this one I keep for now)
9-experimental ... setup the PI with a static IP address
	9.1) type sudo nmtui
	9.2) move selection-line with arrows, select with CR.  Select Edit a Connection.
	9.3) Select the appropriate line under WiFi
	9.4) down-arrow to IPv4 configuration, change from Auto to Manual.
	9.5) Right arrow to "show".  Add address as 192.168.1.205/24, set gateway as 192.168.1.1 and DNS as 192.168.1.1
	9.6) arrow-down to select OK
10) open shell, install GIT per section-8, starting with the install git step
	10.1) sudo apt install git -y
	10.2) git clone https://github.com/t-minshall/duck-coop-controller
11) make sure OS is update and clean
	sudo apt update		# creates upgrade-list
	sudo apt upgrade	# installs upgrade packages
	sudo apt autoremove # removes obsolete packages
12) untested ... ensure rpi-connect doesn't timeout - enable linger
 	loginctl enable-linger

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 14:  Connecting to R-pi via Power-Shell (not Rasberry Connect)  --------------------------------------
--------------------------------------------------------------------------------------------------------------------------
connecting w/o R-Pi-connect
1) open a dos powershell window (search for "powershell")
2) enter "ssh duckie@duckie-01"
3) accept unknown fingerprint by entering "yes"
4) enter password "quack"

if that fails, may need to avoid figerprint checking
1) from power-shell, enter "notepad $HOME\.ssh\config (note slash-direction, allow system to create file if needed)
2) Enter the following lines (including indentation)
Host duckie-*
	StrictHostKeyChecking no
	UserKnownHostsFile NUL
(these lines will prevent fingerprint-checking on all hosts named duckie-*)

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 15:  Installing additional packages  -----------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
Enable pi to ping outside network:
	sudo apt install iputils-ping

Enable pi to reach network shares:
	sudo apt install sshfs -y
	cd /mnt && sudo mkdir share1		#	create a mount-point within the /mnt directory
	sudo nano /etc/fuse.conf
		un-comment out the line that allows others
	sudo chown duckie /mnt/share1																		# make duckie the mount-point owner (not root)
	sudo chmod 750 /mnt/share1																			# set appropriate user-permissions
   #sshfs ted@192.168.1.210:/mnt/drive3 /mnt/share1 -o allow_other										# connect to external share-drive
	echo Silvia_1989 | sshfs ted@192.168.1.210:/mnt/drive3 /mnt/share1 -o allow_other,password_stdin	# connect to external share-drive
	ls -l /mnt/share1																					# verify that remote-drive contents are listed

Once all this is done once, most is unnecessary (only need the sshfs line), so I wrote a script
	cd ~																									# change to home directory
	nano net-share.sh																						# create a script
		echo Silvia_1989 | sshfs ted@192.168.1.210:/mnt/drive3 /mnt/share1 -o allow_other,password_stdin	# same line as above
		ctrl-s ctrl-x																						# save and exit
	chmod +x net-share.sh																					# make script executable
	. net-share.sh																							# executes the script, works from 
																											#   command shell post-power-up

Enable pi to send me messages if it errors (or when operated)
	????????

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 16:  Re-sizing a Pi Partition  -----------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
For a non-boot and non-root partition, this is supposed to be easy ... haven't tried.
Pi Imager creates 2 partitions:  a boot and a root ... neither can be re-sized while operating
Instead:
	map the pi-zero to a network share where a Pi image is stored, then "cd" to that directory
	make a copy of the image
		cp pi_image_original.img pi_image_shrink.img
	download appropriate packages
		sudo apt update && sudo apt install -y wget parted gzip pigz xz-utils udev e2fsprogs
	download the pishrink script
		wget https://raw.githubusercontent.com/Drewsif/PiShrink/master/pishrink.sh
	prepare the script for execution
		chmod +x pishrink.sh
		sudo mv pishrink.sh /usr/local/bin
	run the script on the appropriate image (note: image will be altered - make a copy next time)
		sudo pishrink.sh pi_image_shrink.img

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 17:  Saving and restoring an image-file for the Pi-OS  -----------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
To create an image-file:
	open Win32 Disk Imager. Note: this program is super finicky - may need to re-boot just prior to launch.
	insert SD card, verify it comes up as drive in "device"
	define file-name for new image (using downloads as temporary location). Make sure extension is ".img". Using convention "dcc_2026-09-16_03.img"	
	make sure "read only allocated partitions" box is checked
	Press "Read" to read from SD-card and create image
	Move image-file to suitable location/name (K:backups\duck-coop-controller)

To write an image-file to an SD-card:
	open Balena Etcher
	select flash from file, then nav-to/select appropriate image file
	insert SD card, select target, & pick SD-card (D-drive). Select.
	Flash (note: might need to use local-copy of img-file ... seems to hang if flashing from NAS)

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 18:  Managing Network ID & IP  -----------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
To change host-name:
	1) verify hostname is what you think it is:  type "hostname"
	2) change name: type "sudo hostnamectl set-hostname duckie-00"
	3) change file: type "sudo nano /etc/hosts" and change name at the 127.0.1.1 line
	4) sudo reboot

To change from static IP to DHCP
	1) verify current IP address, type "ip a" (or "ip addr"). Note the identifying name for the network adapter (eg wlan0).
	2) edit the netplan config file, type "sudo nano /etc/netplan/00-installer-config.yaml"

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 19:  Managing Versions  ------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
Image				SSID				IP				Hostname	User	Password	AutoStart			Notes
-----------------	---------------		-------------	---------	------	--------	---------			---------------------------------------------
dcc_2026-09-??_01	Minshall-outside	192.168.1.206	duckie-03	duckie	quack		door-ctrl-03.py		Includes pishrink script, ping, file-share w/ "lynx"
																						blink-always.py
---------------
dcc_2026-09-22_01	minshall			192.168.1.206	duckie-02	duckie	quack		door-ctrl-03.py		.
																						blink-always.py
---------------
dcc_2026-09-20_01	Minshall			DHCP			duckie-01	duckie	quack		door-ctrl-03.py		.
																						blink-always.py
---------------
photos_2026-09-30	Minshall			192.168.1.207	photo-1		ted		kodak		?					pulls photos from //tiger:jaguar in slideshow sub-dir
---------------

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 20:  Making a photo-Viewer  --------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
Source info from:
1-primary) https://github.com/tdamdouni/Raspberry-Pi-DIY-Projects/blob/master/_WebArticles/how-to-display-images-on-raspbian-command-line-with-fbi.md
2-alt) https://raspberrypihobbyist.blogspot.com/2013/02/jumbo-digital-picture-frame.html

1) create clean disk (pi imager, 32-bit OS lite)
2) make headless with static IP (...207) on Minshall network
3) add access to file-shares (specifically jaguar on tiger-server)
4) sudo apt -y install fbi
build off:           fbi -a -u -t 4 *.jpg

--------------------------------------------------------------------------------------------------------------------------
--------------- Sec 21:  Making a program automatically restart if it crashes  -------------------------------------------
--------------------------------------------------------------------------------------------------------------------------
Code generated from Claude, with the command prompt 
"write a linux script that will run on a raspberry pi zero to check to see if python-script door-ctrl-04.py is running, and to re-start it if it's not", then 
"yes" (to use a systemd service instead of a shell), then
"update for a python script located at /home/duckie/duck-coop-controller"

note:  step-0 can be skipped, since this file has already been created in the git-hub.  You just need to make sure to cd to the correct directory before executing step-1 (type ". dc.sh")
0) type "sudo nano door-ctrl.service", then enter the following lines:
# door-ctrl.service - runs the duck coop controller at boot and restarts it if it dies.
#
# INSTALL
#   sudo cp door-ctrl.service /etc/systemd/system/door-ctrl.service
#   sudo systemctl daemon-reload
#   sudo systemctl enable --now door-ctrl.service
#
# USEFUL COMMANDS
#   sudo systemctl status door-ctrl      # is it running?
#   journalctl -u door-ctrl -f           # live log (print output + errors)
#   sudo systemctl restart door-ctrl     # restart manually
#   sudo systemctl stop door-ctrl        # stop it (won't auto-restart)
#   sudo systemctl disable door-ctrl     # don't start at boot
#
# If you previously set up the cron watchdog, remove it so the two don't fight:
#   crontab -e   (delete the door-ctrl-watchdog.sh line)

[Unit]
Description=Duck coop door controller
After=network-online.target
Wants=network-online.target
# Never give up retrying, even if it crashes repeatedly
StartLimitIntervalSec=0

[Service]
Type=simple
# For GPIO, a normal user in the "gpio" group usually works. If your script
# needs root, delete the User= line.
User=duckie
WorkingDirectory=/home/duckie/duck-coop-controller
# ASSUMPTION: the script is door-ctrl-04.py inside the duck-coop-controller folder.
# If /home/duckie/duck-coop-controller is itself the script file, use:
#   ExecStart=/usr/bin/python3 -u /home/duckie/duck-coop-controller
# and set WorkingDirectory=/home/duckie
ExecStart=/usr/bin/python3 -u /home/duckie/duck-coop-controller/door-ctrl-04.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target

1) type the following lines at the command prompt:
	sudo cp door-ctrl.service /etc/systemd/system/
	sudo systemctl daemon-reload
	sudo systemctl enable --now door-ctrl.service

2) verify service is running by EITHER of these 2 lines:
	sudo systemctl status door-ctrl
	journalctl -u door-ctrl -f
