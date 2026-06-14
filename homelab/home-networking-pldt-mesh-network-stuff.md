---
date: 2026-06-14T18:16
title: Home Networking PLDT, Mesh network, bottlenecks, etc.
tags: 
    - Networking
---
<!-- 2026-06-14-1816 (June 14, 2026 06:16:12 PM) -->

# quick cheatsheet

- `iwctl dev <wifi-interface> link` - *How to check if i am on WiFi 6*
    - check for `HE` in `tx bitrate` and/or `rx bitrate`
    - see tx bitrate & rx bitrate below (L:75)
- `sudo ethtool <eth-interface>` - *How to check ethernet connection speeds?* 
    - check for Speed and advertised speeds for link partner (router/mesh node) and for advertised (motherboard)
- `speedtest-cli` (fedora) or `speedtest` (debian) - *Check internet speed (download and upload)* 
    - install via `sudo dnf|apt install -y speedtest-cli` (dnf - fedora, apt - debian-based)

# DETAILEDEU

`nmcli dev wifi list` - check wifi list
`nmcli general status` - check current network interface status
`nmcli general permissions` - check NetworkManager perms

`tuned-adm list` - see power profiles (ex. network-latency for focused low latency mode, etc.)
`tuned-adm active` - see current active power profile (`balanced` is default)

`iw dev <wifi-interface> link` - check wifi stat
`iw dev <wifi-interface> info` - check wifi info
`iw dev <wifi-interface> get power_save` - check power settings for wifi
`sudo iw dev <wifi-interface> set power_save on|off` - set power settings for wifi
    - `on` - NIC sleeps on non-throttled or non-bursted network. Keep `on` if discharging (for laptops)
    - `off` - NIC idle no sleep. Keep `off` if charging
```bash
: ~ $ iw dev wlp0s20f3 link
Connected to 84:06:fa:f9:a9:90 (on wlp0s20f3)
	SSID: PLDTHOMEFIBR9a990
	freq: 2432.0
	RX: 343226421 bytes (296175 packets)
	TX: 15713724 bytes (76707 packets)
	signal: -61 dBm
	rx bitrate: 60.0 MBit/s MCS 9 40MHz short GI
	tx bitrate: 78.0 MBit/s MCS 12
	bss flags: short-preamble short-slot-time
	dtim period: 1
	beacon int: 100

: ~ $ iw dev wlp0s20f3 info
Interface wlp0s20f3
	ifindex 3
	wdev 0x1
	addr 26:5e:dd:46:24:32
	type managed
	wiphy 0
	channel 5 (2432 MHz), width: 40 MHz, center1: 2422 MHz
	txpower 22.00 dBm
	multicast TXQ:
		qsz-byt	qsz-pkt	flows	drops	marks	overlmt	hashcol	tx-bytes	tx-packets
		0	0	0	0	0	0	0	0		0
```
- freq --> 2432.0 means 2.4 GHz 
- signal
    - -30 to -50 dBm = Amazing / Maximum quality
    - -60 to -67 dBm = Good / Very Solid
    - -70 to -75 dBm = Okay / Mediocre
    - -80 dBm = Poor / Unstable
- tx bitrate & rx bitrate
    - HE - WiFi 6
    - VHT - WiFi 5
    - HT or MCS - WiFi 5
- width --> 40|80|160 MHz (think of this as highway for network packets, the bigger the better *yes*)
    - more parallel network compute for bigger MHz

`sudo ethtool <eth-interface>` - check ethernet advertised speeds and link partner speeds
    - checks motherboard capability (NIC) - ex. supports `1000baseT/Full`
    - checks the linked device capability (router, mesh node)
    - Speed: (X Mb/s)
    - Duplex: (Full|Half)
    - Wake-on (Wake on LAN: (d - means disconnected)
        - can enable through `sudo ethtool --show-eee <eth-interface>`
`sudo ethtool -i <eth-interface>` - check ethernet info (driver, firmware)
`sudo ethtool -S <eth-interface>` - check ethernet stats (NIC)
```bash
: ~ $ sudo ethtool -i enp7s0
driver: r8169
version: 7.0.10-201.fc44.x86_64
firmware-version: rtl8168h-2_0.0.2 02/26/15
expansion-rom-version:
bus-info: 0000:07:00.0
supports-statistics: yes
supports-test: no
supports-eeprom-access: no
supports-register-dump: yes
supports-priv-flags: no

: ~ $ sudo ethtool -S enp7s0
NIC statistics:
     tx_packets: 845278
     rx_packets: 1048624
     tx_errors: 0
     rx_errors: 0
     rx_missed: 0
     align_errors: 0
     tx_single_collisions: 0
     tx_multi_collisions: 0
     unicast: 1003698
     broadcast: 40726
     multicast: 4200
     tx_aborted: 0
     tx_underrun: 0
```

learned about "bands" (2.4 GHz and 5 GHz) - part of WiFi protocol only (not in ethernet)

learned about "channels" (channels 1-14 - always 2.4 GHz, channels >=15+
    - 2.4 GHz = Channels 1, 6, 11 --> only channels that don't interfere with each others frequencies.

tx - transmitted packets 
rx - received packets 

- mesh networks
    - ac -> 802.11ac (wifi 5)
    - ax -> 802.11ax (wifi 6)
    - should connect to a gigabit LAN port on the main router (can enable bridge mode if needed for no double NAT)
- our router **PLDT H6245D** supports 4 gigabit LAN ports (*BUT PLDT firmware behaves differently* - see below)
    - LAN 1 & 3 -> gigabit ports (1 Gbps), usually LAN 1 is "guaranteed" default 1Gbps if other LANs don't have 1 Gbps
    - LAN 2 & 4 -> usually for Cignal IPTV boxes
    - is GPON ONU/ONT - Gigabit Passive Optical Network
