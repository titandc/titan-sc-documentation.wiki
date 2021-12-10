# Summary

- [Summary](#summary)
  - [Français](#français)
    - [Debian like](#debian-like)
    - [RedHat like](#redhat-like)
      - [network-scripts](#network-scripts)
      - [NetworkManager](#networkmanager)
    - [Pfsense](#pfsense)
- [Expliquer le mode de connexion (SSH) + voir si pas de cli via l'interface](#expliquer-le-mode-de-connexion-ssh--voir-si-pas-de-cli-via-linterface)
  - [English](#english)
    - [Debian like](#debian-like-1)
    - [RedHat like](#redhat-like-1)
      - [network-scripts](#network-scripts-1)
      - [NetworkManager](#networkmanager-1)
    - [Pfsense](#pfsense-1)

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

#### network-scripts

*Cette partie de la documentation s'adresse aux distributions ayant le paquet `network-scripts` installé. Pour vérifier que le paquet que le paquet est installé, veuillez utiliser la commande suivante `rpm -qa | grep network-scripts`.*

*A partir de CentOS 9 stream, `network-scripts` n'est plus utilisé.*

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

#### NetworkManager

*Cette partie de la documentation s'adresse aux distributions dont le réseau est géré par `NetworkManager`. Pour vérifier que le réseau est géré par `NetworkManager`, veuillez taper la commande `nmcli device status` et vous assurer que le champ `STATE` de l'interface **ne soit pas** en `non-géré`.*

Tapez les commandes suivantes :

```bash
nmcli con modify enp1s0 ipv6.address <ADRESSE_IPV6> # Ajout de l'adresse IPv6
nmcli con modify enp1s0 ipv6.method manual # DHCP n'est pas utilisé
nmcli con modify enp1s0 ipv6.gateway 2a04:f600:4454:48:8000::1 # Ajout de la Gateway
systemctl restart NetworkManager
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

### Pfsense

Sur l'interface de Pfsense, se rendre sur `Interfaces` > `WAN`.

Dans la partie "General configuration", assurez-vous que le champ `IPv6 Configuration Type` soit sur `Static IPv6`.

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/ipv6-pfsense-general-configuration.png" />

Une nouvelle partie nommée "Static IPv6 Configuration" va apparaître. Dans le champ `IPv6 address`, copiez l'adresse IPv6 présente sur l'interface SmallCloud. Le netmask doit être mis à `80`.

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/ipv6-pfsense-static-configuration-before-gw.png" />

Cliquer sur le bouton "Add a new gateway". Dans le champ `Gateway IPv6`, ajoutez la passerelle `2a04:f600:4454:48:8000::1` puis validez.

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/ipv6-pfsense-new-gateway.png" />

La configuration de l'IPv6 va ressembler à ceci :

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/ipv6-pfsense-static-configuration.png" />

Sauvegarder les modifications. Une fois sauvegardé, n'oubliez pas d'appliquer les modifications comme l'indique le message !

# Expliquer le mode de connexion (SSH) + voir si pas de cli via l'interface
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
nameserver 2606:4700:4700::1111
nameserver 2606:4700:4700::1001
```

It is possible to check the IPv6 using this command:

```
ping6 google.com
```

### RedHat like

#### network-scripts

*This part of the documentation is intended for distributions that have the `network-scripts` package installed. To verify that the package is installed, please use the following command `rpm -qa | grep network-scripts`.*

*As of CentOS 9 stream, `network-scripts` is no longer used.*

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
systemctl restart network
```

Finally, you have to add the IPv6 name servers in the `/etc/resolv.conf` file:

```
nameserver 2606:4700:4700::1111
nameserver 2606:4700:4700::1001
```

It is possible to test IPv6 using this command:

```
ping6 google.com
```

#### NetworkManager

*This part of the documentation is intended for distributions whose network is managed by `NetworkManager`. To verify that the network is managed by `NetworkManager`, please type the command `nmcli device status` and make sure that the `STATE` field of the interface **is not** in `unmanaged`.*

Type the following commands:

```bash
nmcli con modify enp1s0 ipv6.address <IPV6_ADDRESS> # Adding the IPv6 address
nmcli con modify enp1s0 ipv6.method manual # DHCP is not used
nmcli con modify enp1s0 ipv6.gateway 2a04:f600:4454:48:8000::1 # Adding the Gateway
systemctl restart NetworkManager
```

Finally, you have to add the IPv6 name servers in the `/etc/resolv.conf` file:

```
nameserver 2606: 4700: 4700 :: 1111
nameserver 2606: 4700: 4700 :: 1001
```

It is possible to test IPv6 using this command:

```
ping6 google.com
```

### Pfsense

On the Pfsense Web UI, go to `Interfaces` > `WAN`.

In the "General configuration" part, make sure that the `IPv6 Configuration Type` field is set to `Static IPv6`.

<img src = "https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/ipv6-pfsense-general-configuration.png" />

A new part named "Static IPv6 Configuration" will appear. In the `IPv6 address` field, copy the IPv6 address present on the SmallCloud interface. The network mask must be set to `80`.

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/ipv6-pfsense-static-configuration-before-gw.png" />

Click on the "Add a new gateway" button. In the `Gateway IPv6` field, add the gateway `2a04:f600:4454:48:8000::1` then validate.

<img src = "https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/ipv6-pfsense-new-gateway.png" />

The IPv6 configuration will look like this :

<img src = "https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/ipv6-pfsense-static-configuration.png" />

Save the changes. Once saved, don't forget to apply the changes! 

Finally, you have to add the IPv6 name servers in the `/etc/resolv.conf` file:

```
name server 2606:4700:4700::1111
name server 2606:4700:4700::1001
```

It is possible to test IPv6 using this command:

```
ping6 google.com
```
