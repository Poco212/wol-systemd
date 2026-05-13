# Preparation

```
sudo pacman -S ethtool
```

# Configuration

```
sudo nvim /etc/systemd/system/wol.service
```
add value below

```
[Unit]
Description=Enable Wake On Lan
Requires=network.target
After=network.target

[Service]
Type=oneshot
ExecStart=/usr/bin/ethtool -s <your_interface> wol g

[Install]
WantedBy=multi-user.target

```
```
sudo systemctl enable --now wol.service

```

# Verification
```
sudo ethtool <your_interface> | grep Wake-on
```
result
```
Supports Wake-on: pumbag
Wake-on: d
```
> [! Note]
> The Wake-on values define what activity triggers wake up: `d` (disabled), `p` (PHY activity), `u` (unicast activity), `m` (multicast activity), `b` (broadcast activity), `a` (ARP activity), and `g` (magic packet activity). 
