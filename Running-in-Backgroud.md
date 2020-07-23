## Running server in the background
There are many ways to get the server to run in the background, but I use [systemd](https://systemd.io/) so I've documented that here.

## systemd Setup
1.`sudo vim /lib/systemd/system/network-monitor.service`  
2. Add the following:  
```
[Unit]
Description=app.js - Website monitoring you network speeds. 
Documentation=https://github.com/Ben-Ryder/network-monitor
After=network.target

[Service]
Type=simple
User=pi
ExecStart=/usr/bin/node /home/pi/network-monitor/app.js
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
3. `sudo systemctl daemon-reload`
4. `sudo systemctl start network-monitor`
5. `sudo systemctl enable network-monitor`
6. To view status: `sudo systemctl status network-monitor`  
7. To restart: `sudo systemctl restart network-monitor`  
(See [this nodesource.com article](https://nodesource.com/blog/running-your-node-js-app-with-systemd-part-1/) for more info.)  