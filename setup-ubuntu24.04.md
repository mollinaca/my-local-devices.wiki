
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

## create general user

```console
# addgroup sho
# adduser -m -s /bin/bash -G sho sho
# passwd sho
 -> input password
# su - sho
```

```console
$ mkdir .ssh
$ curl https://github.com/mollinaca.key >authorized_keys
```
 -> Confirm that SSH login is possible from another my local device.

## modify sshd_config

* switch back to root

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

Subsequent operations will be executed using Ansible.


