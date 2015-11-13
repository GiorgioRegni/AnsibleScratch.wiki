# [ISO Image](http://www.ubuntu.com/download/server)

`ubuntu-14.04.2-server-amd64.iso`

# Configure Passwordless `sudo`

```bash
$ sudo visudo
# Add the following to the sudoers file:
# ubuntu ALL=(ALL) NOPASSWD: ALL
```

# Install OpenSSH Server

```bash
$ sudo apt-get install open-ssh server
```

# Add Authorized SSH Keys

```bash
$ mkdir ~/.ssh
$ touch ~/.ssh authorized_keys
# SCP public key to host.
$ cat your_key.pub >> ~/.ssh/authorized_keys
```

# Snapshot VM