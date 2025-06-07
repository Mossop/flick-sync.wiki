These are some rough notes for running the Flick Sync server on a Raspberry Pi Zero. I started by installing "Raspberry Pi OS Lite".

# Networking

You want a default network for home use:

```
[connection]
id=magnet
uuid=f797d392-f1c6-47e8-a0b9-98b89bb63696
type=wifi
auth-retries=2
autoconnect-priority=100
autoconnect-retries=4
interface-name=wlan0
timestamp=1743184440

[wifi]
mode=infrastructure
ssid=Magnet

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
ssid=TravelMagnet
hidden=true

[wifi-security]
key-mgmt=wpa-psk
psk=*******

[ipv4]
address1=10.10.80.254/24
method=manual
never-default=true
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
FLICK_SYNC_CERTIFICATE="/etc/lego/certificates/media.clantownsend.com.crt"
FLICK_SYNC_PRIVATE_KEY="/etc/lego/certificates/media.clantownsend.com.key"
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
