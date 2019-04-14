Switch to root user.

```
$ su - root
```

Initialize pacman:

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

Run the `first-boot.yaml` playbook.

```
$ ansible-playbook -i inventory.ini first-boot.yaml
```