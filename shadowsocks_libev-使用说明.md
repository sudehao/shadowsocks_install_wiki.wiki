## Debian & Ubuntu
### Install from repository
Shadowsocks-libev is available in the official repository for following distributions:

- Debian 8 or higher, including oldstable (jessie), stable (stretch), testing (buster) and unstable (sid)
- Ubuntu 16.10 or higher
```
sudo apt update
sudo apt install shadowsocks-libev
```
### Configure and start the service
```
# Edit the configuration file
sudo vim /etc/shadowsocks-libev/config.json

# Edit the default configuration for debian
sudo vim /etc/default/shadowsocks-libev

# Start the service
sudo /etc/init.d/shadowsocks-libev start    # for sysvinit, or
sudo systemctl start shadowsocks-libev      # for systemd
```