# Sommaire

- [Sommaire](#sommaire)
- [Linux](#linux)
    - [1) Détecter les machines qui ne bénéficient pas encore de l'outil de monitoring](#1-détecter-les-machines-qui-ne-bénéficient-pas-encore-de-loutil-de-monitoring)
    - [2) Installer l'outil](#2-installer-loutil)
    - [3) Redémarrer la machine](#3-redémarrer-la-machine)
- [Windows](#windows)
    - [1) Détecter les machines qui ne bénéficient pas encore de l'outil de monitoring](#1-détecter-les-machines-qui-ne-bénéficient-pas-encore-de-loutil-de-monitoring-1)
    - [2) Installation de l'outil](#2-installation-de-loutil)
    - [3) Redémarrer la machine](#3-redémarrer-la-machine-1)


# Linux

Afin de bénéficier de l'ensemble des statistiques présentes sur la dashboard de Titan SmallCloud, il est dorénavant nécessaire d'installer un service sur Linux/FreeBSD.

*Les machines ayant été créées ou réinitialisées après le 10 Mars 2021 intègrent déjà l'outil de monitoring de façon native, il 'est donc pas nécessaire de réaliser cette opération sur ces dernières.*

### 1) Détecter les machines qui ne bénéficient pas encore de l'outil de monitoring

L'ensemble des machines dont les données de monitoring sont manquantes remontent les gauges suivantes :

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/missing-metrics-fr.png" width="700"/>

### 2) Installer l'outil

Il est nécessaire de se connecter sur votre machine Titan, de préférence en utilisant le protocole SSH plutôt que par le KVM (*il n'est pas possible de faire un copier/coller dans un KVM*).

La commande suivante doit être exécutée :

```bash
curl -fsSL https://repo.titandc.io/monitoring-client/install.sh | sh /dev/stdin $OSTYPE
```

Si la commande `curl` n'est pas installée, l'outil `wget` peut être également utilisé :

```bash
wget -q https://repo.titandc.io/monitoring-client/install.sh -O - | sh /dev/stdin $OSTYPE
```

Le service `titan-monitoring-client` est maintenant lancé. Les statistiques sur l'interface Titan SmallCloud seront automatiquement remontées sur votre dashboard. Si ce n'est pas le cas, la machine doit alors être redémarrée comme expliqué ci-dessous.


### 3) Redémarrer la machine

*Si la machine a été redémarrée après la date du 10 mars 2021, cette étape est facultative.*

Si vous avez le moindre doute, redémarrez la machine. Une machine qui n'aura pas été redémarrée ne verra pas ses statistiques remonter.

Il faut **impérativement** redémarrer la machine depuis l'interface Titan SmallCloud, un redémarrage *software* (via la commande `reboot` ou `shutdown -r` par exemple) n'est pas suffisante.

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/reboot-fr.png" width="300"/>

# Windows

*Cette procédure est valable pour l'ensemble des OS Windows proposés par Titan SmallCloud.*

Afin de bénéficier de l'ensemble des statistiques présentes sur la dashboard de Titan SmallCloud, il est dorénavant nécessaire d'installer un service de monitoring sur Windows.

L'installation de l'outil `titan-monitoring` a été testé sur les versions suivantes de l'OS Windows à date du 28 avril 2021 :

* Windows 10 20h2
* Windows server 2012 r2
* Windows server 2016
* Windows server 2019

*Veuillez noter que pour l'instant, les binaires de l'outil `titan-monitoring` et de son installeur ne sont pas encore signés.*

### 1) Détecter les machines qui ne bénéficient pas encore de l'outil de monitoring

L'ensemble des machines dont les données de monitoring sont manquantes remontent les gauges suivantes :

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/missing-metrics-fr.png" width="700"/>

### 2) Installation de l'outil

Téléchargez l'outil de [monitoring](https://repo.titandc.io/monitoring-client/install-titan-mc.exe) sur votre machine Windows.

Trouvez l'emplacement où il a été enregistré puis exécutez-le, le message suivant va apparaître :

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/windows-security.png" width="500"/>

Une fois l'installation terminée, un service Windows sera automatiquement lancé. Les statistiques sont maintenant affichées sur l'interface Titan SmallCloud.

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/metrics-fr.png" width="700"/>

### 3) Redémarrer la machine

*Si la machine a été redémarrée après la date du 10 mars 2021, cette étape est facultative.*

Si les jauges et graphiques n'apparaissent pas ou que vous avez le moindre doute, redémarrez la machine. Une machine qui n'aura pas été redémarrée ne verra pas ses statistiques remonter.

Il faut **impérativement** redémarrer la machine depuis l'interface Titan SmallCloud, un redémarrage *software* (via la commande `reboot` ou `shutdown -r` par exemple) n'est pas suffisante.

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/reboot-fr.png" width="300"/>
