These are some rough notes for running the Flick Sync server on a Raspberry Pi Zero. You'll probably have to tinker a bit with these configuration files. This is all based on "Raspberry Pi OS Lite".

# Networking

You want a default network for home use:

```
[connection]
id=home
uuid=f797d392-f1c6-47e8-a0b9-98b89bb63696
type=wifi
auth-retries=2
autoconnect-priority=100
autoconnect-retries=4
interface-name=wlan0
timestamp=1743184440

[wifi]
mode=infrastructure
ssid=<SSID>

[wifi-security]
key-mgmt=wpa-psk
psk=**********

[ipv4]
method=auto
```

And an ad-hoc network for when you're travelling:

```
[connection]
id=travel
uuid=ba7f9fb0-09a4-4f99-ae3e-67c378600dc6
type=wifi
interface-name=wlan0
timestamp=1741685737
autoconnect-priority=0

[wifi]
mode=ap
ssid=<SSID>
hidden=true

[wifi-security]
key-mgmt=wpa-psk
psk=*******

[ipv4]
address1=192.168.1.1/24
method=manual
never-default=true
```

And enable dnsmasq on the ad-hoc network:
```
# /etc/dnsmasq.conf

listen-address=10.10.80.254
no-resolv

dhcp-range=192.168.1.50,192.168.1.150,10m
```

# Service

I you're using an external disk you will want to attempt to automatically mount it:

```
# /lib/systemd/system/mnt-media.mount
[Unit]
Description=Media disk

[Mount]
What=UUID=67DB-F86F
Where=/mnt/media
Type=exfat
Options=umask=0000

[Install]
WantedBy=local-fs.target
```

Then you define the service:

```
# /etc/default/flick-sync
FLICK_SYNC_STORE=/mnt/media/flicksync
FLICK_SYNC_DISABLE_SYNCING=1
```

```
# /lib/systemd/system/flick-sync.service
[Unit]
Description=Synced Flicks DLNA Server
After=network.target
Requires=mnt-media.mount
After=mnt-media.mount

[Service]
Environment="RUST_LOG=flick_sync=warn,error"
EnvironmentFile=-/etc/default/flick-sync
ExecStart=/usr/bin/flick-sync serve
ExecReload=kill -HUP $MAINPID

[Install]
WantedBy=multi-user.target
```

Whenever the network changes you need to tell the service to restart the DLNA system:

```
# /etc/NetworkManager/dispatcher.d/10-flick-sync
#! /bin/sh

case "$2" in
  up|down|dhcp4-change|dhcp6-change|connectivity-change)
    systemctl is-active --quiet flick-sync.service && systemctl reload flick-sync.service
    ;;
esac
```

# SSL support

You need to install lego and generate an initial certificate and then put the lego configuration in `/etc/default/lego`.

Create a service to renew the certificate:

```
# /lib/systemd/system/lego.service
[Unit]
Description=Lego certificate renewals

[Service]
Type=oneshot
EnvironmentFile=-/etc/default/lego
ExecStart=/usr/bin/lego --path /etc/lego --email="<email address>" --dns $LEGO_PROVIDER --domains <domain> renew
```

And a timer to trigger it periodically:

```
# /lib/systemd/system/lego.timer
[Unit]
Description=Renew certificates

[Timer]
Persistent=true
OnCalendar=*-*-* 1:26
RandomizedDelaySec=1h

[Install]
WantedBy=timers.target
```

And add the certificate to the service configuration:

```
# /etc/default/flick-sync
FLICK_SYNC_STORE=/mnt/media/flicksync
FLICK_SYNC_CERTIFICATE="/etc/lego/certificates/media.clantownsend.com.crt"
FLICK_SYNC_PRIVATE_KEY="/etc/lego/certificates/media.clantownsend.com.key"
FLICK_SYNC_DISABLE_SYNCING=1
```
