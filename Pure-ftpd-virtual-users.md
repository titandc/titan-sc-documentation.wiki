# Summary

- [Summary](#summary)
  - [Français](#français)
    - [Installation](#installation)
    - [Configuration](#configuration)
      - [Création des utilisateurs](#création-des-utilisateurs)
      - [Modifier un utilisateur](#modifier-un-utilisateur)
      - [Supprimer un utilisateur](#supprimer-un-utilisateur)
      - [Activation du chiffrement](#activation-du-chiffrement)
  - [English](#english)
    - [Installation](#installation-1)
    - [Configuration](#configuration-1)
      - [Create users](#create-users)
      - [Modify a user](#modify-a-user)
      - [Delete a user](#delete-a-user)
      - [Enabling encryption](#enabling-encryption)

## Français

Cette documentation décrit comment installer et configurer le service Pure-ftpd avec des utilisateurs virtuels sous Debian.

N'hésitez pas à consulter la [documentation officielle](https://www.pureftpd.org/project/pure-ftpd/doc/) de Pure-ftpd.

### Installation

L'installation de Pure-ftpd se fait en installant le paquet `pure-ftpd`.

```bash
apt-get install pure-ftpd
```

### Configuration

Les fichiers de configuration se trouvent dans le répertoire `/etc/pure-ftpd/`.

L'idée est de créer un utilisateur sur Pure-ftpd dont l'UUID n'existe pas sur le système. Lorsque cet utilisateur se connectera et déposera des fichiers sur le FTP, l'UUID défini dans la configuration de Pure-ftpd sera utilisé. De plus, l'utilisateur sera chrooté dans son répertoire.

La documentation officielle liée aux utilisateurs virtuels se trouve [ici](https://download.pureftpd.org/pub/pure-ftpd/doc/README.Virtual-Users).

Ouvrir le fichier `/etc/pure-ftpd/pure-ftpd.conf` et modifier les paramètres suivants :

```
DisplayDotFiles               no
NoAnonymous                   yes
DontResolve                   yes
MaxIdleTime                   5
PureDB                        /etc/pure-ftpd/pureftpd.pdb
PAMAuthentication             no
ProhibitDotFilesWrite         yes
ProhibitDotFilesRead          yes
NoChmod                       yes
```

D’autres fichiers sont à modifier :

```bash
echo no > /etc/pure-ftpd/auth/70pam
echo no > /etc/pure-ftpd/conf/PAMAuthentication
ln -s /etc/pure-ftpd/conf/PureDB /etc/pure-ftpd/auth/50pure
```

Lors de la première configuration du service, si aucun utilisateur n’est présent, le service ne démarrera pas dû au fait que le fichier `/etc/pure-ftpd/pureftpd.pdb` n’existe pas encore. Une fois qu’au moins un utilisateur aura été créé, le service pourra être redémarré :

```bash
systemctl restart pure-ftpd.service
```

#### Création des utilisateurs

Les utilisateurs virtuels sont ajoutés dans le fichier `/etc/pure-ftpd/pureftpd.passwd`. Lorsque les utilisateurs auront été ajouté, il sera nécessaire de lancer une commande pour que pure-ftpd puisse générer sa base de données et travailler dessus.

Dans le cadre de cet exemple, l'utilisateur virtuel `john` sera créé avec les caractéristiques suivantes :

* UUID : 3001
* GID : 3001
* chroot : `/var/www/john-doe`

Ni l'UUID ni le GID n'existe sur le système.

```bash
pure-pw useradd john -u 3001 -g 3001 -d /var/www/john-doe
```

Lorsque tous les utilisateurs ont été ajoutés avec succès, il faut lancer la commande suivante pour que pure-ftpd puisse générer sa base de données et travailler dessus :

```bash
pure-pw mkdb
```

Si le service n'est pas encore démarré car il manquait des utilisateurs, il peut maintenant l'être :

```bash
systemctl start pure-ftpd
```

Si le service était déjà démarré, il n'est pas nécessaire de redémarrer Pure-ftpd à chaque ajout d'utilisateurs.

Créer le répertoire de l’utilisateur s’il n’existe pas et attribuer les bons droits :

```bash
mkdir -p /var/www/john-doe
chown 3001:3001 /var/www/john-doe
```

Pour information, la sous-commande `useradd` peut prendre les paramètres suivants :

```
pure-pw useradd <login> [-f <passwd file>] -u <uid> [-g <gid>]
                         -D/-d <home directory> [-c <gecos>]
                         [-t <download bandwidth>] [-T <upload bandwidth>]
                         [-n <max number of files>] [-N <max Mbytes>]
                         [-q <upload ratio>] [-Q <download ratio>]
                         [-r <allow client ip>/<mask>] [-R <deny client ip>/<mask>]
                         [-i <allow local ip>/<mask>] [-I <deny local ip>/<mask>]
                         [-y <max number of concurrent sessions>]
                         [-C <max number of concurrent login attempts>]
                         [-M <total memory (in MB) to reserve for password hashing>]
                         [-z <hhmm>-<hhmm>] [-m]
```

#### Modifier un utilisateur

La modification d’un utilisateur virtuel se fait via la commande suivante :

```bash
pure-pw usermod <user> <parametres>
```

Les paramètres sont ceux utilisés par la sous commande `useradd`.

Pour réinitialiser un paramètre par défaut, il suffit d’y mettre une chaine vide dans sa valeur.

```bash
pure-pw usermod <user> -t ""
```

Après la modification d'un ou plusieurs utilisateurs, ne pas oublier de reconstruire la base de données de pure-ftpd: 

```bash
pure-pw mkdb
```

#### Supprimer un utilisateur

La commande suivante permet de supprimer un utilisateur :

```bash
pure-pw userdel <user>
```

Ne pas oublier de reconstruire la base de données de pure-ftpd:

```bash
pure-pw mkdb
```

#### Activation du chiffrement

Avant l’activation du chiffrement, il est nécessaire d’être certain d’avoir un certificat valide en sa possession. Ce certificat devra être déployé sur la machine.

Il existe trois niveaux de configuration pour la partie chiffrement :
* **1** : Désactivation du chiffrement et seul les connexions non-chiffrées sont acceptés (il s’agit du paramètre par défaut)
* **2** : Les connexions chiffrées et non chiffrées sont acceptées
* **3** : Seules les connexions chiffrées sont acceptées. Les connexions non cryptées seront refusées.

Pour modifier la configuration :

```bash
echo <numero_choisi> > /etc/pure-ftpd/conf/TLS
```

Il est nécessaire pour Pure-ftpd d'avoir le certificat et la clé dans le même fichier (exemple ici avec un certificat letsencrypt) :

```bash
cat /etc/letsencrypt/live/<nom de domaine>/fullchain.pem /etc/letsencrypt/live/<nom de domaine>/privkey.pem > /etc/ssl/private/pure-ftpd.pem
```

Puis modifier la configuration `/etc/pure-ftpd/pure-ftpd.conf` :

```
# Certificate file, for TLS
# The certificate itself and the keys can be bundled into the same
# file or split into two files.
# CertFile is for a cert+key bundle, CertFileAndKey for separate files.
# Use only one of these.

CertFile                     /etc/ssl/private/pure-ftpd.pem
```

Et pour finir, redémarrer le service :

```bash
systemctl restart pure-ftpd.service
```

## English

This documentation describes how to install and configure the Pure-ftpd service with virtual users under Debian.

Do not hesitate to consult the [official documentation](https://www.pureftpd.org/project/pure-ftpd/doc/).

### Installation

The installation of Pure-ftpd is done by installing the `pure-ftpd` package.

```bash
apt-get install pure-ftpd
```

### Configuration

The configuration files are located in the `/etc/pure-ftpd/` directory.

The idea is to create a user on Pure-ftpd whose UUID does not exist on the system. When this user logs in and uploads files to the FTP, the UUID defined in the Pure-ftpd configuration will be used. In addition, the user will be chrooted in his directory.

The official documentation related to virtual users can be found [here](https://download.pureftpd.org/pub/pure-ftpd/doc/README.Virtual-Users).

Open the file `/etc/pure-ftpd/pure-ftpd.conf` and modify the following parameters:

```
DisplayDotFiles no
NoAnonymous yes
DontResolve yes
MaxIdleTime 5
PureDB /etc/pure-ftpd/pureftpd.pdb
PAMAuthentication no
ProhibitDotFilesWrite yes
ProhibitDotFilesRead yes
NoChmod yes
```

Other files need to be modified:

```bash
echo no > /etc/pure-ftpd/auth/70pam
echo no > /etc/pure-ftpd/conf/PAMAuthentication
ln -s /etc/pure-ftpd/conf/PureDB /etc/pure-ftpd/auth/50pure
```

When setting up the service for the first time, if no user is present, the service will not start because the `/etc/pure-ftpd/pureftpd.pdb` file does not yet exist. Once at least one user has been created, the service can be restarted:

```bash
systemctl restart pure-ftpd.service
```

#### Create users

Virtual users are added to the `/etc/pure-ftpd/pureftpd.passwd` file. When the users have been added, it will be necessary to issue a command so that pure-ftpd can generate its database and work on it.

The virtual user `john` will be created with the following characteristics:

* UUID: 3001
* GID: 3001
* chroot: `/var/www/john-doe`

Neither the UUID nor the GID exists on the system.

```bash
pure-pw useradd john -u 3001 -g 3001 -d /var/www/john-doe
```

When all the users have been added successfully, you must run the following command so that pure-ftpd can generate its database and work on it:

```bash
pure-pw mkdb
```

If the service is not yet started because it was missing users, it can now be started:

```bash
systemctl start pure-ftpd
```

If the service was already started, it is not necessary to restart Pure-ftpd each time you add users.

Create the user's directory if it does not exist and assign the correct rights:

```bash
mkdir -p /var/www/john-doe
chown 3001:3001 /var/www/john-doe
```

The `useradd` subcommand can take the following parameters:

```
pure-pw useradd <login> [-f <passwd file>] -u <uid> [-g <gid>]
                         -D / -d <home directory> [-c <gecos>]
                         [-t <download bandwidth>] [-T <upload bandwidth>]
                         [-n <max number of files>] [-N <max Mbytes>]
                         [-q <upload ratio>] [-Q <download ratio>]
                         [-r <allow client ip> / <mask>] [-R <deny client ip> / <mask>]
                         [-i <allow local ip> / <mask>] [-I <deny local ip> / <mask>]
                         [-y <max number of concurrent sessions>]
                         [-C <max number of concurrent login attempts>]
                         [-M <total memory (in MB) to reserve for password hashing>]
                         [-z <hhmm> - <hhmm>] [-m]
```

#### Modify a user

Modifying a virtual user is done via the following command:

```bash
pure-pw usermod <user> <parameters>
```

The parameters are those used in the `useradd` subcommand.

To reset a default setting, just put an empty string in its value.

```bash
pure-pw usermod <user> -t ""
```

After modifying one or more users, don't forget to rebuild the pure-ftpd database:

```bash
pure-pw mkdb
```

#### Delete a user

The following command is used to delete a user:

```bash
pure-pw userdel <user>
```

Don't forget to rebuild the pure-ftpd database:

```bash
pure-pw mkdb
```

#### Enabling encryption

Before enabling encryption, it is necessary to be certain that you have a valid certificate in your possession. This certificate must be deployed on the machine.

There are three levels of configuration for the encryption part:
* **1** : Disable encryption and only unencrypted connections are accepted (this is the default setting)
* **2** : Encrypted and unencrypted connections are accepted
* **3** : Only encrypted connections are accepted. Unencrypted connections will be refused.

To change the configuration:

```bash
echo <selected_number> > /etc/pure-ftpd/conf/TLS
```

It is necessary for Pure-ftpd to have the certificate and the key in the same file (example here with a letsencrypt certificate):

```bash
cat /etc/letsencrypt/live/<domain name>/fullchain.pem /etc/letsencrypt/live/<domain name>/privkey.pem > /etc/ssl/private/pure-ftpd.pem
```

Then modify the configuration `/etc/pure-ftpd/pure-ftpd.conf`:

```
# Certificate file, for TLS
# The certificate itself and the keys can be bundled into the same
# file or split into two files.
# CertFile is for a cert + key bundle, CertFileAndKey for separate files.
# Use only one of these.

CertFile /etc/ssl/private/pure-ftpd.pem
```

And finally, restart the service:

```bash
systemctl restart pure-ftpd.service
```
