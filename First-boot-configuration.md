Depending on your setup, choose the right method of configuration. If your device is connected to a display and a keyboard, follow the instructions in Local configuration. Remote configuration assumes working SSH connection.

After the configuration, your device will be configured to:

* authenticate users via SSH, with private keys only
* accept SSH connections via Tor Hidden Service address
* jail authenticated users inside a Docker container

### SSH keys

A new keypair is generated for each user, unless one already exists. The keys are then exported and stored in `resources/` in the directory with playbooks. Search keys:

```
$ find resources/ -type f -name id_rsa
resources/localhost/home/user/.ssh/id_rsa
resources/localhost/root/.ssh/id_rsa
```

### Onion address

Addresses of configured hidden services can be found in `resources/` directory. Search hostname files:

```
$ find resources/ -type f -name hostname
resources/localhost/var/lib/tor/blackthrow_sshd/hostname
```

## Local configuration

Switch to root:

```
$ su - root
```

Initialize pacman keys:

```
# pacman-key --init && pacman-key --populate archlinuxarm
```

Install dependencies:

```
# pacman -Sy ansible git
```

Clone git repository with configuration playbooks.

```
# git clone https://github.com/blackthrow/playbooks && cd playbooks/
```

Run first-boot.yaml playbook.

```
# ansible-playbook -i inventory.local.ini first-boot.yaml
```

If you didn't change root's password, value of `ansible_become_pass` configured in inventory.local.ini will work. If you did change the password, update the value accordingly.

## Remote configuration (via SSH)
