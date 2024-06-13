
# Connection Issues

## General

If all else fails, try rebooting everything.


## macOS

**Problem: Fails to connect with EHOSTUNREACH**

Full error message: `Failed to connect to ev3dev: connect EHOSTUNREACH fdc5:f7b4:b130::210:60ff:fedd:3845:22 - Local (:::49165)`

Solution: Reconfigure IPv6 on your network interface.

1. Go to _System Preferences_ > _Networking_.
2. Select the network connection you are trying to use, e.g. _Wi-Fi_.
3. Select _Advanced..._.
4. Switch to the _TCP/IP_ tab.
5. Change _Configure IPv6_ to _Local-link only_.
6. Click _OK_.
7. Click the _Apply_ button.
8. Click _Advanced..._ again.
9. Switch to the _TCP/IP_ tab again.
10. Change _Configure IPv6_ back to _Automatically_.
11. Click _OK_ again.
12. Click the _Apply_ button again.


## Linux

**Problem: The list of devices does not appear when trying to connect to a device**

Solution: Make sure `avahi-daemon` is installed and running.


**Problem: USB Connection disconnects after a few minutes**

Solution: NetworkManager will disable the IPv6 interface when no IPv4 connection is made. Either disable IPv4 in Network Manager or setup an IPv4 connection in Brickman.

## Windows

**Problem: Device will not connect via bluetooth**

Solution: Enter the IP address directly into VS Code

1. Ensure you have renamed your EV3 device or you know the default name
2. On VS Code, in the 'EV3 Device Browser' tab, click on connect to device
3. A drop-down appears that searches for your device
4. If you don't see your device, enter your device name manually
5. Then, enter the IP address. You can get it from the top of the EV3 screen
6. It should connect.

In case after some days of programming, it doesn't connect to your device, repeat the process. 
I don't know why VS Code does this.


