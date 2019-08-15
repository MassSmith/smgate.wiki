1.Install Caddy

sudo apt-get autoremove —purge apache2 //If there is installation apache2
apt update
wget https://getcaddy.com -O getcaddy
chmod +x getcaddy

sudo ./getcaddy personal http.ipfilter,http.ratelimit,http.cache,hook.service

mkdir -p /etc/caddy
mkdir -p /var/log/caddy
mkdir -p /var/www

nano /etc/caddy/Caddyfile

The file contents are as follows：
#-———————————Does not include this dividing line———————————————-
www.xxxxx.xxxx {
log /var/log/caddy/caddy.log
root /var/www
tls www@xxxx.xxxx
proxy /v2ray localhost:9999 {
websocket
header_upstream -Origin
}
}
#-———————————-Does not include this dividing line———————————————-
caddy -service install -agree -email www@xxxx.xxxx -conf /etc/caddy/Caddyfile

Please replace the above www.xxxx.xxx with your own domain name.
Note that before running the following command, the domain name used must have been resolved to the IP address of the currently used VPS, and it has already taken effect, that is, run ping www.xxxxx.xxx on the VPS. You can get the current IP address of the VPS.

caddy -service start

Wait a while, run：

netstat -tunlp

Check the port status, if 80 and 443 have already appeared, and use it for caddy.

systemctl daemon-reload

Use the following command to control:
Uninstall the Caddy service:

caddy -service uninstall 

Start the Caddy service:

caddy -service start 

Stop the Caddy service:

caddy -service stop

Restart the Caddy service:

caddy -service restart

2。The following is the v2ray installation
For V2Ray, its verification method includes time. Even if there is no problem with the configuration, if the time is not correct, you can't connect to the V2Ray server. The server will think that you are an illegal request. So the system time must be correct, as long as the time error is guaranteed to be no problem within one minute. V2Ray will automatically convert the time zone, but the time must be accurate.

apt update
apt install curl -y
bash <(curl -L -s https://install.direct/go.sh)

mv /etc/v2ray/config.json /etc/v2ray/config.json.bak
apt install -y nano
nano /etc/v2ray/config.json

The file contents are as follows：
#-—————————Does not include this dividing line————————

{
“inbounds”: [
{
“port”: 9999,
“listen”: “127.0.0.1”,
“protocol”: “vmess”,
“settings”: {
“clients”: [
{
“id”: “uuid”,
“alterId”: 64
}
]
},
“streamSettings”: {
“network”: “ws”,
“wsSettings”: {
“path”: “/v2ray”
}
}
}
],
“outbounds”: [
{
“protocol”: “freedom”,
“settings”: {}
}
]
}

#-———————————Does not include this dividing line———————————————-
Test configuration file

/usr/bin/v2ray/v2ray -test -config=/etc/v2ray/config.json

View version

/usr/bin/v2ray/v2ray -version

sudo systemctl start v2ray
sudo systemctl restart v2ray
sudo systemctl stop v2ray

Client configuration points:
Server address: www.xxxx.xxx (please replace it with your own domain name)
Port: 443
Uuid: Please use your own uuid
Transmission method: websocks (ws)
Enable: TLS
Path: /v2ray