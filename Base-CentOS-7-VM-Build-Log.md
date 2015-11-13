# [ISO Image](http://isoredirect.centos.org/centos/7/isos/x86_64/)

`CentOS-7-x86_64-Minimal-1503-01.iso`
# Add Authorized SSH Keys

```bash
$ mkdir ~/.ssh
$ touch ~/.ssh authorized_keys
# SCP public key to host.
$ cat your_key.pub >> ~/.ssh/authorized_keys
```

# Snapshot VM