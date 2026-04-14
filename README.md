# Cloud-config.yaml file
```yaml
#cloud-config
# You will need to edit this file before creating your new servers
users:
  - name: hiroshi
    primary_group: hiroshi
    groups: sudo
    shell: /bin/bash
    sudo: ["ALL=(ALL) NOPASSWD:ALL"]
    ssh-authorized-keys:
      - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJTgplljawsKy9v12LdWY9vmFBvCR1+LFHdxBsvFYKl9 hiros@DESKTOP-O0UUKGK


write_files:
  - owner: root:root
    path: /etc/caddy/Caddyfile
    content: |
      :80 {
        root * /mnt/share
        file_server browse
      }

package_update: true
package_upgrade: true

packages:
  - ripgrep
  - rsync
  - git
  - nfs-common

disable_root: true

runcmd:
  - sed -i -e '/^PermitRootLogin/s/^.*$/PermitRootLogin no/' /etc/ssh/sshd_config
  - systemctl restart ssh
  - useradd -rmd /home/caddy -s /usr/sbin/nologin caddy
  - mkdir -p /mnt/share
```
# mnt-share.mount
```ini
[Unit]
Description=Mount NFS Share
Requires=network-online.target
After=network-online.target

[Mount]
What=10.100.0.11:/31548039/7d378cc6-5dbb-4121-9405-1da9d694194b
Where=/mnt/share
Type=nfs
Options=ro

[Install]
WantedBy=multi-user.target
```
## DigitalOcean Droplets
![droplet](<Screenshot 2026-04-14 130402.png>)
## DigitalOcean NFS
![alt text](<Screenshot 2026-04-14 130741.png>)

## systemctl status
![alt text](<Screenshot 2026-04-14 132620.png>)
![alt text](<Screenshot 2026-04-14 132640.png>)
![alt text](<Screenshot 2026-04-14 132928.png>)