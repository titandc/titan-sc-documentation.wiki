# Summary

- [Summary](#summary)
  - [Français](#français)
    - [Debian like](#debian-like)
    - [RedHat like](#redhat-like)
  - [English](#english)
    - [Debian like](#debian-like-1)
    - [RedHat like](#redhat-like-1)

## Français

Il est possible de bénéficier d'une IPv6 avec sa machine SmallCloud. Pour se faire, il faut se rendre sur l'interface SmallCloud de sa machine. Par défaut, les machines ne sont pas livrées avec l'IPv6.

Il est nécessaire de l'activer en cliquant sur le bouton "Plus d'information" puis sur la checkbox correspondant à l'IPv6. Une IPv6 apparait alors. Veuillez noter cette adresse IP et vous connecter sur la machine en question.

Par la suite, `<ADRESSE_IPV6>` désignera l'adresse IPv6 du serveur fournit par l'interface SmallCloud.

### Debian like

Pour configurer l'IPv6 sur des machines à base de Debian (Debian, Ubuntu, 3CX, ...), il faut ouvrir le fichier `/etc/network/interfaces` et ajouter ces lignes :

```
auto enp1s0
iface enp1s0 inet6 static
  address <ADRESSE_IPV6>
  netmask 128
  up ip -6 route add 2a04:f600:4454:48:8000::1 dev enp1s0
  up ip -6 route add default via 2a04:f600:4454:48:8000::1 dev enp1s0
```

Puis redémarrer le service réseau :

```bash
systemctl restart networking
```

Pour finir, il faut ajouter les serveurs de noms en IPv6 dans le fichier `/etc/resolv.conf` :

```
nameserver 2606:4700:4700::1111
nameserver 2606:4700:4700::1001
```

Il est possible de tester l'IPv6 en utilisant cette commande :

```
ping6 google.com
```

### RedHat like

Sur des machines ayant comme base RedHat (CentOS, Fedora, ...) il faut ouvrir le fichier `/etc/sysconfig/network-scripts/ifcfg-enp1s0` et ajouter/modifier ces lignes :

```
[...]
IPV6INIT=yes
IPV6ADDR=<ADRESSE_IPV6>
IPV6_DEFAULTGW=2a04:f600:4454:48:8000::1
[...]
```

Puis redémarrer le service réseau :

```bash
systemctl restart network
```

Pour finir, il faut ajouter les serveurs de noms en IPv6 dans le fichier `/etc/resolv.conf` :

```
nameserver 2606:4700:4700::1111
nameserver 2606:4700:4700::1001
```

Il est possible de tester l'IPv6 en utilisant cette commande :

```
ping6 google.com
```

---

## English

It is possible to benefit from an IPv6 on your SmallCloud machine. To do so, you have to go to the SmallCloud interface of your machine. By default, the machines are not delivered with IPv6.

It is necessary to activate it by clicking on the "More information" button then on the check box corresponding to IPv6. An IPv6 then appears. Please write down this IP address and connect to the machine in question.

In the following chapters, `<IPV6_ADDRESS>` will designate the IPv6 address of the server provided by the SmallCloud interface.

### Debian like

To configure IPv6 on Debian-based machines (Debian, Ubuntu, 3CX, ...), open the file `/etc/network/interfaces` and add these lines:

```
auto enp1s0
iface enp1s0 inet6 static
   address <IPV6_ADDRESS>
   netmask 128
   up ip -6 route add 2a04:f600:4454:48:8000::1 dev enp1s0
   up ip -6 route add default via 2a04:f600:4454:48:8000::1 dev enp1s0
```

Then, restart the network service :

```bash
systemctl restart networking
```

Finally, you have to add the IPv6 name servers in the `/etc/resolv.conf` file:

```
nameserver 2606: 4700: 4700 :: 1111
nameserver 2606: 4700: 4700 :: 1001
```

It is possible to check the IPv6 using this command:

```
ping6 google.com
```

### RedHat like

On machines with RedHat-based (CentOS, Fedora, ...) you have to open the file `/etc/sysconfig/network-scripts/ifcfg-enp1s0` and add/modify these lines:

```
[...]
IPV6INIT = yes
IPV6ADDR = <IPV6_ADDRESS>
IPV6_DEFAULTGW = 2a04:f600:4454:48:8000::1
[...]
```

Then, restart the network service :

```bash
systemctl restart networking
```

Finally, you have to add the IPv6 name servers in the `/ etc / resolv.conf` file:

```
nameserver 2606: 4700: 4700 :: 1111
nameserver 2606: 4700: 4700 :: 1001
```

It is possible to test IPv6 using this command:

```
ping6 google.com
```
