
# setup ubuntu24.04

## date

2024.06.23

## host

raspb (my local raspberrypi4 device)

# operation

## update packages

```console
# apt-get update
# apt-get upgrade
```

## set hostname

```console
# hostnamectl set-hostname raspb
```

## set timezone

```console
# timedatectl set-timezone Asia/Tokyo
```

## change visudo editor
```
update-alternatives --config editor
 -> vim.basic
```

## create general user

```console
# adduser --home /home/sho --shell /bin/bash sho
# passwd sho
 -> input password
# su - sho
```

```console
$ mkdir .ssh && cd .ssh
$ curl https://github.com/mollinaca.keys >authorized_keys
$ chmod 600 authorized_keys
```
 -> Confirm that SSH login is possible from another my local device.

* switch back to root

## add sudo permission to general user
```
# visudo
===
sho ALL=(ALL) NOPASSWD:ALL
===
```

## modify sshd_config

```console
# vi /etc/ssh/sshd_config
===
* PermitRootLogin no
* PasswordAuthentication no
===
```

## delete ubuntu user

```console
# deluser --remove-home ubuntu
```

---

## setup static ip address for LAN

```console
# vi /etc/netplan/99-raspb-eth0.yaml
---
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.100.201/24
      routes:
        - to: 0.0.0.0/0
          via: 192.168.100.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
---
# chmod 600 /etc/netplan/99-raspb-eth0.yaml
# mv /etc/netplan/50-cloud-init.yaml /etc/netplan/50-cloud-init.yaml.bak
# netplan apply
```

Subsequent operations will be executed using Ansible.


