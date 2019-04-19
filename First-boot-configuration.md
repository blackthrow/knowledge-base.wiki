Depending on your setup, choose one method of configuration from below. If your device is connected to a display and keyboard, follow the instructions in Local configuration. Remote configuration assumes working SSH connection.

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

If you didn't change root's password, value of `ansible_become_pass` configured in inventory.local.ini should work. If you did change the password, update the value accordingly.

## Remote configuration (via SSH)
