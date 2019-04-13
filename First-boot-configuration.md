To avoid dealing with compatibility issues, it's best you run configuration playbooks in homogeneous environment. For purposes of this tutorial, we are using `archlinux/base` Docker container, however you should be able to run the playbooks natively in other environments.

Start of by running the container based of on `archlinux/base` image. If Docker doesn't know the image yet, it will download it from the Hub, depending on your connection, it may take a while.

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

Inside the `playbooks/` directory.

**TODO**: edit passwords in var/users.yaml

**TODO**: edit inventory

Run the `first-boot.yaml` playbook.

```
$ ansible-playbook -i inventory.ini first-boot.yaml
```