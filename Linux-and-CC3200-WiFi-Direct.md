I use Ubuntu 15.10.

# First things first

Ubuntu use Network-Manager to manage network connections. There is something incompatible. 

```
sudo /etc/init.d/network-manager stop
```

# Create wpa_supplicant.conf file

According to many online documents, two wpa_supplicant.conf files should be created. One is usually named as wpa_supplicant.conf, and the other p2p_supplicant.conf. This is convention. You can name them arbitrarily.

But in my Ubuntu box, this method is problematic. I did NOT figure it out but I found a workaround solution. 

You have two choices:

A: create only the p2p_supplicant.conf file and start wpa_supplicant with this configuration. Only p2p will work. Ubuntu won't connect to you WiFi AP, since there is no corresponding configuration.

B: create one conf file with both AP configuration and p2p configuration inside. Then it is highly likely that you Ubuntu box will connect to AP and cc3200 (p2) simultaneously. But not always. Sometimes, wpa_supplicant complains no available channel for p2p connection.

I preferred to use the second method. If 'no available channel' occurs, I simply disconnect AP by issuing `disconnect` command in wpa_cli command line interface. After all, we want to use internet connection throught WiFi when we are debugging the program.

A better way will be using Ethernet for internet connection for your Ubuntu box, if it is available.

In my computer, I created the wpa_p2p_supplicant.conf file in `~/etc/` folder. You can place this file anywhere.

```
ma@ma-aspire:~/etc$ cat wpa_p2p_supplicant.conf 
ctrl_interface=/var/run/wpa_supplicant
ctrl_interface_group=0

eapol_version=2
ap_scan=1
fast_reauth=1
country=CN

network={
    ssid=""
    key_mgmt=NONE
    priority=1
}

network={
    ssid="UnwiredGrain"
    scan_ssid=1
    #psk="3211238976"
    psk=69ead72ac05bca5c574e9c560e6b870063f0af36d44e813b6a06171802dbf8c7
    priority=5
}

network={
    ssid="macwontconnectme5g"
    scan_ssid=1
    #psk="6GeKongGe"
    psk=4051715338b9d4bc58b74f33d30ca973513388993ce37aab05f9eb5e2be1f2b7
    priority=6
}

device_name=AcerUbuntuPC
device_type=1-0050F204-1
# config_methods=virtual_push_button physical_display keypad
config_methods=virtual_push_button
# config_methods=keypad
# config_methods=virtual_display
# config_methods=label

driver_param=use_multi_chan_concurrent=1 use_p2p_group_interface=1
```

The first part of this file is for connecting to AP. You may need to change some content for it to work. There are three network configuration. The first one is for open WEP network, that is, without password protection. The second and the third one, are for my office and home WiFi respectively. You need to change the ssid and psk to your own one.

To generate the psk, use wpa_passphrase command, such as:

```
ma@ma-aspire:~/etc$ wpa_passphrase UnwiredGrain 6GeKongGe
network={
	ssid="UnwiredGrain"
	#psk="6GeKongGe"
	psk=0c7f753c261ccb9abe28d5bc226c2611cfeec330fd39bfe5b6340541d4784474
}
```

`wpa_passphrase` accepts exactly two arguments. The first one is the ssid name and the second one is password you usually input when setting up WiFi connection. wpa_supplicant.conf does NOT store the original password, but calculated psk instead.

The bottom half of this file is for p2p connection. device name and device type must be set. Empty device name may crash the p2p demo from TI.

I have tried many combinations of configuration method, and will probably document it elsewhere. For briefness, virtual_push_button is enough for CC3200. It will use pbc if available.

# Roles and Facilities

Here we use Ubuntu PC as GO (group owner) and CC3200 acts as client. This is simpler for CC3200. But we need dhcp server running on Ubuntu.

Further, after the p2p handshake, there will be a new (virtual) network interface dedicated for p2p connection. wpa_supplicant merely creates this interface, but its up to you to bring up this interface with ip address.

This interface is usually named as p2p_wlan0_0, but the name could also possibly be p2p_wlan0_1, p2p_wlan0_2, etc. Each time your start wpa_supplicant, and then create a p2p connection, later on the connection is disconnected due to some reason, either manually disconnection or out-of-range timeout. Here if you do NOT restart wpa_supplicant and create a new p2p connect, wpa_supplicant will create the p2p network interface with a different name, p2p_wlan0_1, p2p_wlan0_2, etc.

Since my goal is just to debug and test. I restart wpa_supplicant each time there is something going wrong, to ensure the p2p network interface is always named as p2p_wlan0_0. This name should be used in dhcpd's configuration file.

# dhcpd configuration

Install dhcpd and create `/etc/dhcpd.conf`

```
ma@ma-aspire:~$ cat /etc/udhcpd.conf
# Sample udhcpd configuration file (/etc/udhcpd.conf)

# The start and end of the IP lease block
start		192.168.0.20	#default: 192.168.0.20
end		192.168.0.254	#default: 192.168.0.254

# The interface that udhcpd will use
# interface	eth0		#default: eth0
interface p2p-wlan0-0

#Examles
# opt	dns	192.168.10.2 192.168.10.10
# option	subnet	255.255.255.0
# opt	router	192.168.10.2
# opt	wins	192.168.10.10
# option	dns	129.219.13.81	# appened to above DNS servers for a total of 3
# option	domain	local
# option	lease	864000		# 10 days of seconds

opt dns 8.8.8.8  8.8.4.4 # public google dns servers
option  subnet  255.255.255.0
opt router  192.168.0.1
option  lease   864000      # 10 days of
```

Most parts of default configuration file need not to be changed. You only need to:

* set start and end address
* set network interface name
* set dns, subnet, router address; this is optional since CC3200 won't access internet.

# Do it quickly

I did NOT examine the code for the accurate value, but after p2p handshake, you must bring up p2p_wlan0_0 interface with ip address and start dhcpd quickly.

So my advice is to open another terminal, input the following command first, ignore the error.

```
sudo ifconfig p2p-wlan0-0 192.168.0.1
sudo udhcpd /etc/udhcpd.conf
```

You can use `up` arrow key to quickly issue these two command later.

# Create the connection

First, start wpa_supplicant (be sure network manager has been stopped as mentioned above).

```
sudo wpa_supplicant -i wlan0 -D nl80211 -c /home/ma/etc/wpa_p2p_supplicant.conf &
```

Wait a few seconds for Ubuntu box connecting to your WiFi AP. 

Now press ENTERY key to bring back the shell command prompt. Now wpa_supplicant is running in background. 

Entering wpa interactive command line shell by:

```
sudo wpa_cli
```

Start your CC3200 p2p demo, let it run. Monitor the output through com port tool. TI recommends to use Teraterm.

In wpa shell:

```
p2p_find
```

Waiting for a while, until the mac address of CC3200 printed out. For me, the output looks like:

```
> P2P-DEVICE-FOUND 54:4a:16:2d:f2:50 p2p_dev_addr=54:4a:16:2d:f2:50 pri_dev_type=1-0050F204-1 name='cc3200-p2p-device' config_methods=0x188 dev_capab=0x21 group_capab=0x0 new=1
```

Copy the mac address and use it in the following command:

```
p2p_connect 54:4a:16:2d:f2:50 pbc go_intent=15
```

This command connects to the device with given mac address, pbc means using pbc method for authentication and go_intent=15 means the Ubuntu PC should be GO.

After that you will observe the process of handshaking, aka, negotiation and group formation.

```
> p2p_connect 54:4a:16:2d:f2:50 pbc go_intent=15
P2P-FIND-STOPPED 
OK
<3>P2P-FIND-STOPPED 
> P2P-GO-NEG-SUCCESS role=GO freq=2462 ht40=0 peer_dev=54:4a:16:2d:f2:50 peer_iface=54:4a:16:2d:f2:50 wps_method=PBC
<3>P2P-GO-NEG-SUCCESS role=GO freq=2462 ht40=0 peer_dev=54:4a:16:2d:f2:50 peer_iface=54:4a:16:2d:f2:50 wps_method=PBC
> Using interface p2p-wlan0-0 with hwaddr 36:23:87:0f:ee:15 and ssid "DIRECT-ZK"
p2p-wlan0-0: interface state UNINITIALIZED->ENABLED
p2p-wlan0-0: AP-ENABLED 
p2p-wlan0-0: CTRL-EVENT-CONNECTED - Connection to 36:23:87:0f:ee:15 completed [id=0 id_str=]
p2p-wlan0-0: WPS-PBC-ACTIVE 
nl80211: wpa_driver_nl80211_event_receive->nl_recvmsgs failed: -4
p2p-wlan0-0: CTRL-EVENT-EAP-STARTED 54:4a:16:2d:f2:50
p2p-wlan0-0: CTRL-EVENT-EAP-PROPOSED-METHOD vendor=0 method=1
p2p-wlan0-0: CTRL-EVENT-EAP-PROPOSED-METHOD vendor=14122 method=254
p2p-wlan0-0: WPS-REG-SUCCESS 54:4a:16:2d:f2:50 2a6d6c52-107c-5dd7-987b-06538447b901
P2P-GROUP-FORMATION-SUCCESS 
<3>P2P-GROUP-FORMATION-SUCCESS 
> P2P-GROUP-STARTED p2p-wlan0-0 GO ssid="DIRECT-ZK" freq=2462 go_dev_addr=34:23:87:0f:ee:15
<3>P2P-GROUP-STARTED p2p-wlan0-0 GO ssid="DIRECT-ZK" freq=2462 passphrase="RWbnn0yb" go_dev_addr=34:23:87:0f:ee:15
> p2p-wlan0-0: WPS-PBC-DISABLE 
p2p-wlan0-0: WPS-SUCCESS 
p2p-wlan0-0: CTRL-EVENT-EAP-FAILURE 54:4a:16:2d:f2:50
p2p-wlan0-0: AP-STA-CONNECTED 54:4a:16:2d:f2:50 p2p_dev_addr=54:4a:16:2d:f2:50
AP-STA-CONNECTED 54:4a:16:2d:f2:50 p2p_dev_addr=54:4a:16:2d:f2:50
<3>AP-STA-CONNECTED 54:4a:16:2d:f2:50 p2p_dev_addr=54:4a:16:2d:f2:50
```

When you see the last line, AP-STA-CONNECTED is printed out. Switch to another terminal quickly. Issue the previously prepared commands:

```
sudo ifconfig p2p-wlan0-0 192.168.0.1
sudo udhcpd /etc/udhcpd.conf
```

If everything goes fine, you will see the following in TeraTerm:

```
Scan Wi-FI direct device in your handheld device
Host Driver Version: 1.0.0.10
Build Version 2.4.0.2.31.1.3.0.1.1.0.3.34
Device is configured in default state
Started SimpleLink Device: P2P Mode
Connect to cc3200-p2p-device
CC3200 Device IP : IP=192.168.0.104
```

That is, CC3200 has got a IP address.

Now you can ping this address from Ubuntu PC. Also you can use `netcat` to connect to CC3200.

The p2p demo on CC3200 listens on port 5001.

On Ubuntu:

```
nc 192.168.0.104 5001
```

On TeraTerm:

```
Send TCP packets from your handheld device to CC3200's IP
```

This message indicates the tcp connection is established.

The program on CC3200 expect 1000 tcp packets before dropping the connection. If you press Ctrl-C on Ubuntu to terminate nc program, CC3200 will complain with:

```
Error [-8] at line [780] in function [BsdTcpServer]
TCP packets receive failed
Test failed, exiting application...
```

to show that less than 1000 packets are received before the other part terminates the connection.

Well, we know that for our test, it is successful.