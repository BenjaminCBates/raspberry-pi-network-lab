# Raspberry Pi 3 Network & Remote Desktop Lab

## Project Overview
This personal IT homelab project involved configuring a Raspberry Pi 3 running Raspbian GNU/Linux 9 (Stretch) for remote desktop access from a Windows laptop. The goal was to use the Raspberry Pi without a dedicated external monitor while gaining hands-on experience with Linux networking and troubleshooting.

## Technical Environment
- Raspberry Pi 3
- Raspbian GNU/Linux 9 (Stretch)
- Windows 11 laptop
- RealVNC Server and TigerVNC Viewer
- Linux Terminal, Windows Command Prompt, and PowerShell

## The Challenge
After enabling VNC and connecting the Raspberry Pi to Wi-Fi, remote desktop attempts failed. Ping tests showed packet loss, and a TCP connectivity test to port 5900 failed.

## Troubleshooting Process

### 1. Verified IP Addresses and Connectivity
Used `hostname -I` and `ip -4 addr show wlan0` to identify the Raspberry Pi's Wi-Fi address. Tested connectivity using `ping` and PowerShell's `Test-NetConnection`.

### 2. Checked the VNC Service
Identified the operating system using `cat /etc/os-release`, then confirmed that RealVNC Server was active using `sudo systemctl status vncserver-x11-serviced`. Used `sudo netstat -tlnp | grep 5900` to verify that the server was listening on TCP port 5900.

### 3. Investigated Network Routing
Used `ip route` and `ip route get` to inspect network paths. Discovered that Linux was selecting the disconnected Ethernet interface (`eth0`) rather than the active Wi-Fi interface (`wlan0`) for local traffic.

### 4. Tested Wi-Fi Directly
Ran `ping -I wlan0 -c 4 192.168.1.1` and received four successful replies with 0% packet loss, confirming Wi-Fi connectivity to the router.

### 5. Applied a Temporary Fix
Ran `sudo ip link set eth0 down` to temporarily disable the disconnected Ethernet interface. This corrected the routing selection and allowed remote desktop access through TigerVNC.

## Results
- Successfully accessed the Raspberry Pi desktop from a Windows laptop.
- Identified a Linux routing conflict between Ethernet and Wi-Fi interfaces.
- Practiced command-line diagnostics, TCP/IP troubleshooting, service verification, and remote access configuration.

## Lessons Learned
This project demonstrated why troubleshooting should begin with verifying connectivity, services, and routing rather than assuming an application is broken. Although VNC Server was running, the underlying network route prevented successful communication. Testing each component helped isolate and resolve the issue.

## Future Improvements
- Make the Wi-Fi routing configuration persistent across restarts.
- Migrate from the outdated Raspbian Stretch release to a supported Raspberry Pi OS version.
- Continue building Linux and networking skills through additional homelab projects.

## Project Notes
This was a guided, hands-on personal learning project. The Ethernet change was temporary and is not documented as a permanent configuration fix.
