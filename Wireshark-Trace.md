# Requirements

* [Wireshark](https://www.wireshark.org/)
* [USBPcap](https://desowin.org/usbpcap/)

# Install Wireshark and USBPcap

After downloading the two installers, run them on your system to install Wireshark and USBPcap. After installation, be sure to reboot your system.

# Capture Trace

Run Wireshark as an Administrator. After it loads, choose `USBPcap1` (you may need `USBPcap2`, but I haven't encountered that). Click the configuration icon next to `USBPcap1`.

![Wireshark Interface List](https://github.com/mscreations/Alien-Macros/assets/1254904/5cc44927-eb85-48c5-b024-3765dcadf167)

The following window will open up and allow you to choose interface options. In my case I had trouble in the sense that it was extremely hard to figure out what device I had to choose. The keyboard didn't show up under any of the options so I had to initially select all devices to capture from and also check the `Capture from all devices connected` to make sure I was able to capture data from the builtin keyboard. Also make sure `Inject already connected devices descriptors into capture data` so that we can identify the VID/PID of the device later.

![Interface Options](https://github.com/mscreations/Alien-Macros/assets/1254904/bc949319-a14f-4dba-b9a7-b5874c700274)

Click Save and then double-click `USBPcap1` to start tracing the USB messaging. There will likely be a lot of traffic initially. The important thing is that when you click one of the macro keys, we are looking for several packets that say `URB_INTERRUPT in`:

![Packet Capture](https://github.com/mscreations/Alien-Macros/assets/1254904/795e467c-6964-4760-b32c-a449395f90ca)

In this case, I'm receiving this traffic from a device at 1.6.1. If I was capturing all data, I could reduce the traffic congestion by stopping the trace and re-configuring `USBPcap1` to only capture data from device 6 as shown in my Interface Options before. Also deselect the option to `capture from all devices`. This will reduce the traffic to pretty much only our device in question.

![Macro Key Capture](https://github.com/mscreations/Alien-Macros/assets/1254904/f36d7ea0-c89e-4c29-a81e-057fb4a36b6a)

We can verify what data is being sent on each macro key press by looking at the HID data when we press down on the macro keys. Keep in mind that you will receive two packets for Key down and then *another* two packets when you release the key. The first packet is from the device to the host, and the second is the acknowledgement where the host sends the same data back to the keyboard. In this particular case, you can see that there are 3 bytes being sent to the host on the macro key press. The first byte `0x02` tells the host that it's HID report 2. The second byte is the key scancode `0x4d` and then a final `0x00` byte to finish the transfer. On key up, the keyboard sends the bytes `0x02 0x00 0x00`.

Now that we are successfully reading the data from the keyboard, we need to get the VID/PID of the device to use for our program. To get that, we have to understand a little about the address field. The address 1.6.1 translates to bus.device.endpoint so in this case, the bus is 1, the device is 6, and the endpoint is 1. So in this case we want to look at the descriptor for device 1.6.0 which is the initial device endpoint for the device. Looking at the top of the trace, we will see these descriptors (this is because we selected the option `Inject already connected devices descriptors into capture data` earlier). We want to select the second packet which is the response from the keyboard that has the descriptor information.

![device descriptor](https://github.com/mscreations/Alien-Macros/assets/1254904/4bdf203e-6fa1-4ba7-9dc5-55d1ff640ea2)

Looking at the results from my laptop, we can see the VID (or Vendor ID) is `0x0d62`. The PID (or Product ID) is `0x1a1c`. These are what is necessary to be able to connect to the proper device for this program.

# Save Trace

After you capture a trace with you pressing all of the macro keys on your keyboard, you can save the trace which can then be shared. Click on File in Wireshark and then Save. This will save a *.pcap file which can be shared.

