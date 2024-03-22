If the front LCD screen is a bit too hard, you can use the wired ethernet port temporarily to configure/setup the ethernet. Plug it in, in your routers list of DHCP IPs, find the Marathon printer IP. Using SSH (for Windows users, [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) is a great choice, no install needed) connect to it with username `biqu`. For command line, `biqu@<IP ADDRESS>`. Default password is the same as the username. 

Open up/edit the `/boot/system.cfg` file. `vim` is installed, but `nano` is the easier one to use.

`sudo nano /boot/system.cfg`. 

At this point, if you have any whitespace (spaces, newline, tab, etc) in your wifi SSID or password, you'll need to comment out the WiFi lines and use `nmcli` (see below) to configure it. So it will look like (A). Otherwise, you can change the value between the double quotes, so it will look something like (B)

A) 
```
###########################################
# wifi name
#WIFI_SSID="YourSSidHere"
# wifi password
#WIFI_PASSWD="password with spaces"
```

B)
```
###########################################
# wifi name
WIFI_SSID="YourSSidHere"
# wifi password
WIFI_PASSWD="password_without_spaces"
```

At this point, hit Ctl-O to save, and then Ctl-X to exit.

If you had to choose (A) because of spaces in the SSID or password, then run the 2 commands below. The first one connects the WiFi to your SSID with your password, either or both can have spaces. The 2nd has it set it to auto connect. 

```
sudo nmcli dev wifi connect "Your SSID Here" password "password with spaces"
sudo nmcli dev set wlan0 autoconnect yes
```

You can then reboot by typing in `reboot` and hitting enter, and then `exit` and enter to exit the SSH session. Unplug the ethernet at this time, and when it finishes rebooting you should be able to find the IP address again, which will be different, via the WiFi. Alternatively, try using the hostname (default `marathon`, unless you change it) to connect. So `http://marathon` or `http://marathon.local`.