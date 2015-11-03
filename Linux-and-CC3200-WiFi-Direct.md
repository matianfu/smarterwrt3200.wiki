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



