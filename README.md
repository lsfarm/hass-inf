In use:  [MQTTRepo](https://github.com/lurgh/infinitive) - [Hardware](https://github.com/lsfarm/hass-inf/blob/main/hardware.md)\
With this hardware stack a reboot from terminal locks up device, so do shutdown in terminal and power cycle POE port. \
Other Ref: [ACDrepo](https://github.com/acd/infinitive) - [UpdatedRepo HA Intergration](https://github.com/gogades/hass-infinitive/tree/master) - [OriginalRepo](https://github.com/mww012/ha_customcomponents) - [Will1604Repo](https://github.com/Will1604/infinitive) - [Installing Go](https://www.e-tinkers.com/2019/06/better-way-to-install-golang-go-on-raspberry-pi/) - [HAThread](https://community.home-assistant.io/t/carrier-bryant-infinitive-integration/119578/22) - [get 485 hat to work](https://forum.openmarine.net/showthread.php?tid=4534) - [Schedular Card Repo](https://github.com/nielsfaber/scheduler-card)  \
4/22/25 - install rpi4 on westFH its at [10.10.15.99:8080](10.10.15.99:8080) also localDNS set to [hvactest.church](hvactest.church:8080)  
4/23/25 - Runs great until terminal is closed. Closing terminal causes [HUD](https://forums.raspberrypi.com/viewtopic.php?t=34073)
[Trying this](https://www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/)   \
11/30/26 hall middle and saneast failed after 4hr power outage - added readonly file setup to all 6 units [Jump to ReadOnly setup](#Enable-Read-Only-to-try-to-survive-power-bumps) 

MQTT listener:
```
mosquitto_sub -h 192.168.15.15 -u MQTT.user -P 5678.1234. -t "#" -v
```
Move file command
```
scp pi@192.168.15.105:/home/pi/resplog.26122600 ~/Downloads/
```
## Fresh SD to running infinitive:
### Update and install git
```
sudo apt install git
```
``` 
sudo apt update
```
``` 
sudo apt upgrade
```
TimeZone set:
```
sudo raspi-config
```
Check Time:
```
watch -n 1 date
```
### Enable RS485 Hat:
```
sudo nano /boot/firmware/config.txt
```
Add this text somewhere in the config.txt file:
```
# Enable UART
enable_uart=1
```
```
sudo shutdown now
```
should have ttyS0 in /dev now 
### Install Go:
```
nano go_installer.sh
```

```
export GOLANG="$(curl -s https://go.dev/dl/ | awk -F[\>\<] '/linux-arm64/ && !/beta/ {print $5;exit}')"
wget https://golang.org/dl/$GOLANG
sudo tar -C /usr/local -xzf $GOLANG
rm $GOLANG
unset GOLANG
```
```
sudo chmod +x go_installer.sh
```
```
./go_installer.sh
```
```
nano ~/.profile
```
```
PATH=$PATH:/usr/local/go/bin
GOPATH=$HOME/golang
```
```
source ~/.profile
```
```
go version
```
### Install Infinitive:
```
sudo mkdir src && cd src
```
Original:
```
sudo git clone https://github.com/lurgh/infinitive.git
```
MQQT remove uneeded topics:
```
sudo git clone -b mqtt-remove https://github.com/lsfarm/infinitive.git
```
fanMode = Medium:
```
sudo git clone -b fanMode https://github.com/lsfarm/infinitive.git
```
```
cd infinitive
```
```
go build -o ~/infinitive
```
how to fix VCS?
```
go build -buildvcs=false -o ~/infinitive
```
cd home and make sure it runs: !!careful launching here will dump 38 entities into HA that aren't named right!!
```
cd && ./infinitive -httpport=8080 -serial=/dev/ttyUSB0
```
## Code for boot file to run as daemon:  !!Name Instance!!
```
sudo nano /lib/systemd/system/infinitive.service
```
```
[Unit]
Description=Infinitive Service
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=always
RestartSec=1
User=root
Environment="MQTTPASS=5678.1234."
ExecStart=/home/pi/infinitive -httpport=8080 -serial=/dev/ttyS0 -instance=Hall_East -mqtt=tcp://MQTT.user@192.168.15.15:1883

[Install]
WantedBy=multi-user.target
```
```
sudo chmod 644 /lib/systemd/system/infinitive.service
```
```
sudo systemctl enable infinitive
```
```
sudo shutdown now
```
### Infinitive Commands:
```
sudo systemctl start infinitive
```
```
sudo systemctl stop infinitive
```
```
systemctl status infinitive
```
## Enable Read-Only to try to survive power bumps
```
sudo raspi-config
```
1. Performance Options
2. Overlay File System
3. Select Yes to enable the overlay filesystem.
4. Select Yes to write-protect the boot partition.
5. Select Finish.
6. Reboot.
7. Check if working 
0 = overlay active now, 1 = not active
```
sudo raspi-config nonint get_overlay_now
```
```
sudo raspi-config nonint get_bootro_now
```
### Code to disable Read Only (overlays) so can update:
```
sudo raspi-config nonint disable_overlayfs
```
```
sudo raspi-config nonint disable_bootro
```
### Other MQTT terminal commands:
```
curl -X POST -H "Content-Type: application/json" -d '{"mode":"auto"}' http://192.168.14.80:8080/api/zone/1/config
```
```
curl -i http://192.168.14.80:8080/api/zone/1/config
```
```
curl -i -X PUT -H "Content-Type: application/json" -d '{"mode":"auto"}' http://192.168.14.80:8080/api/zone/1/config
```
```
curl -s http://192.168.14.80:8080/api/zone/1/config
```
```
curl -i -X PUT -H "Content-Type: application/json" -d "{\"mode\":\"auto\"}" http://192.168.14.80:8080/api/zone/1/config
```
