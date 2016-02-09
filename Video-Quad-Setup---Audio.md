# Video Quad Setup

To configure the video quad, use the Ethernet port built into the unit.

The Quad has it's own webserver and has a graphical control pannel accessible via a web browser.

## Connecting the the Quad using a Macbook Pro
To connect to the webserver, you can use the [Thunderbolt to Ethernet Adapter](http://www.amazon.com/Thunderbolt-to-Gigabit-Ethernet-Adapter/dp/B008ALA6DW) (there should be one in the VW kit, or you can buy your own at the bookstore). Once connected, go to System Preferences > Network

Here, select the Thunderbolt interface (it may be named "Broadcom").

Select "Configure IPv4: Manually"

Use the following settings:

    IP Address: 192.168.1.10

    Subnet Mask: 255.255.0.0

With these settings, you should see that the interface changes to green in the sidebar and and say "Connected"

## Changing Quad Settings
With the computer connected to the Quad's server, you can go to the following web address to access the control panel:

    http://192.168.1.76

You will need to log in with the following:

    Username: admin

    Password: 000000 

Once logged in you may need to change the language from Chinese to English in the upper right.

From here, you can move screens around, add or remove screens, and add on screen displays such as clocks and audio levels.

I recommend that you keep the standard quad view.

## Setting up audio
The quad can output on channel of audio through to the single multiview output.

On the right sidebard, there is a selector named drop down for "Audio Output Select"

Select the Audio output you would like to pass through to the multiview output. For example, setting "A1" will use the audio from "HDMI IN 1" on the quad inputs.

## Other settings
There are a number of other settings on the quad like clocks or `video frozen` messages. You can turn these off by disabling them on each channel. The checkboxes to turn these off should be in the right side options.