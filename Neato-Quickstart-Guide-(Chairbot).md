##Hardware List##
1. MacMini1 - main computer, coordinates communication between joystick and robot
1. White Monitor - see inside computer
1. Mouse - control computer
1. Keyboard - control computer
1. ASUS Router - wireless communications
1. Cat-5 Cable - connects Router to MacMini
1. Robot (Neato + Raspberry Pi + External Battery) - the star of the show
1. Robot Charger - star's gotta eat
1. Playstation Controller - for sending motion commands
1. USB Cable - connects Controller to MacMini

##Computer Setup##
+ Connect items 1-6
+ Turn Computer On

##Robot Setup##
+ Turn on robot's internal power switch
+ Hold down home button until robot turns on
+ Fiddle with Dust Pan button to avoid beeping
+ Confirm Robot's Raspberry Pi ("Robot Pi") is connected to Neato
+ Connect Robot Pi to either battery power (or MacMini in a pinch)
+ Turn battery on
+ Wait until red and green batteries blinking on Robot Pi and Blue wifi light fluttering

##Connect to Robot Pi##
+ Open Terminal on MacMini
+ ssh pi@neato-**02**.local  <-- modify bolded hostname number to match robot you're seeking to connect to
+ pw: raspberry

##Launch Robot Pi Communications##
+ Go to Robot Pi Terminal
+ cd ~/node-neato/
+ node neato-server.js  <-- to run
+ if successful: robot will display TESTMODE, terminal will print "Neato ready"

##Controller Setup##
+ connect cable (item 10) between controller and Macmini
+ power controller on

##Launch Controller Communications##
+ Open new Terminal on MacMini
+ cd ~/GitRepos/node-neato-ps3controller
+ nano neato-ps3controller.js <-- open for editing
+ update hostname variable on third line of file to current robot id number, if necessary
+ node neato-ps3controller.js
+ if successful: robot will twitch, terminal will print motion commands
+ joystick enabled

##Using Joystick Controller##
+ Left nub = fwd/back
+ Right nub = rotate
+ Buttons control speed: square = 100%, triangle = 75%, circle = 50%, X = 25%

##Shut Down Procedure##
+ Ctrl-C in Controller Terminal <-- ends controller communications
+ Unplug controller
+ Ctrl-C in Robot Pi Terminal <-- ends pi communications
+ sudo halt in Robot Pi Terminal <-- turns off Robot Pi
+ wait for Robot Pi lights to stop blinking, blue wifi to turn off
+ when only red light is on (no blinks), unplug cable or power off battery

##Charging Procedure##
+ Charge Neato on Neato Charger (item8)
+ Charge External Battery (used with Pi) using mini-USB cable




