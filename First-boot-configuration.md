Blackthrow uses Ansible playbooks for configuration. In order to configure a device, the device must be accessible via SSH. Please see [Installation](Installation) tutorial, if your device is not properly installed.

To avoid dealing with compatibility issues, it's best you run configuration playbooks in homogeneous environment. For purposes of this tutorial, we use Docker container `archlinux/base`.

Start of by starting the container based of on `archlinux/base` image. If Docker doesn't know the image yet, it will download it from the Hub, depending on your connection, it may take a while.

```
$ docker run -it --rm archlinux/base
```

In the container, make sure you synchronize pacman database with up to date data.

```
$ pacman -Sy
```

Install dependencies.

```
$ pacman -S ansible git
```

Clone GitHub repository `blackthrow/playbooks`.

```
$ git clone https://github.com/blackthrow/playbooks && cd playbooks/
```

### Inventory file

Inside `inventory.ini`, change default IP address to one that your device has been assigned.

```
$ vim inventory.ini
192.168.0.2 ansible_ssh_user=alarm ansible_ssh_pass=alarm ansible_become_method=su ansible_become_user=root ansible_become_pass=root
```

Unless you have changed user's password, Arch Linux defaults **alarm:alarm** and **root:root**, must remain unchanged.

### User configuration

What users will be created in the system depends on content of file `vars/users.yaml`. TODO!

Run the `first-boot.yaml` playbook.

```
$ ansible-playbook -i inventory.ini first-boot.yaml
```