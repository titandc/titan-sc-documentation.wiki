# Summary

- [Summary](#summary)
- [Français](#français)
  - [Pré-requis](#pré-requis)
  - [Installation](#installation)
  - [Création du certificat](#création-du-certificat)
  - [Utilisation du certificat](#utilisation-du-certificat)
    - [Nginx](#nginx)
    - [Apache](#apache)
- [English](#english)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation-1)
  - [Creation of the certificate](#creation-of-the-certificate)
  - [Using the certificate](#using-the-certificate)
    - [Nginx](#nginx-1)
    - [Apache](#apache-1)

# Français

Cette documentation explique comment générer un certificat SSL générique en utilisant Let's Encrypt (certbot). Le certificat pourra ainsi être utilisé par n'importe quelle application.

## Pré-requis

Le nom de domaine pour lequel le certificat sera créé, devra avoir un enregistrement DNS de type `A` vers l'adresse IP publique du serveur.

Dans le cadre de cet exemple, le nom de domaine `exemple-certbot.org` sera utilisé.

## Installation

Sur la plupart des distributions Linux, installer le paquet `certbot` est suffisant :

```bash
# Debian like
apt-get install certbot

# Redhat like
dnf install certbot
```

## Création du certificat

La création du certificat se fait à partir de la commande `certbot` :

```bash
certbot certonly --standalone --agree-tos -d exemple-certbot.org --no-eff-email --email mon-mail@exemple-certbot.org
```

La sortie de la commande devrait ressembler à ceci :

```bash
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Plugins selected: Authenticator standalone, Installer None
Account registered.
Requesting a certificate for exemple-certbot.org
Performing the following challenges:
http-01 challenge for exemple-certbot.org
Waiting for verification...
Cleaning up challenges

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/exemple-certbot.org/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/exemple-certbot.org/privkey.pem
   Your certificate will expire on 2022-02-28. To obtain a new or
   tweaked version of this certificate in the future, simply run
   certbot again. To non-interactively renew *all* of your
   certificates, run "certbot renew"
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le
```

Le certificat a bien été généré. Les fichiers sont disponibles dans le répertoire `/etc/letsencrypt/live/exemple-certbot.org/` où se trouve les certificats ainsi que la clé privée.

La clé privée est, comme son nom l'indique, **privée**. Elle ne doit être communiquée à personne ni même se trouver sur un quelconque support publique (FTP, clé USB, ...).

Il est maintenant possible d'utiliser le certificat pour n'importe quelle application.

## Utilisation du certificat 

### Nginx

Sur Nginx, les directives suivantes sont à rajouter sur le vhost correspondant au nom de domaine `exemple-certbot.org` :

```
listen 443 ssl;

ssl_certificate /etc/letsencrypt/live/exemple-certbot.org/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/exemple-certbot.org/privkey.pem;
```

### Apache

Sur Apache, les directives suivantes sont à rajouter sur le vhost correspondant au nom de domaine `exemple-certbot.org` :

```
SSLCertificateFile /etc/letsencrypt/live/exemple-certbot.org/fullchain.pem
SSLCertificateKeyFile /etc/letsencrypt/live/exemple-certbot.org/privkey.pem
```

# English

This documentation explains how to generate a generic SSL certificate using Let's Encrypt (certbot). The certificate can thus be used by any application.

## Prerequisites

The domain name for which the certificate will be created must have a DNS type `A` record to the public IP address of the server.

For this example, the domain name `example-certbot.org` will be used.

## Installation

On most Linux distributions, installing the `certbot` package is enough:

```bash
# Debian like
apt-get install certbot

# Redhat like
dnf install certbot
```

## Creation of the certificate

The certificate is created from the `certbot` command:

```bash
certbot certonly --standalone --agree-tos -d example-certbot.org --no-eff-email --email my-mail@example-certbot.org
```

The output of the command should look like this:

```bash
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Plugins selected: Authenticator standalone, Installer None
Account registered.
Requesting a certificate for example-certbot.org
Performing the following challenges:
http-01 challenge for example-certbot.org
Waiting for verification ...
Cleaning up challenges

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/example-certbot.org/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/example-certbot.org/privkey.pem
   Your certificate will expire on 2022-02-28. To obtain a new or
   tweaked version of this certificate in the future, simply run
   certbot again. To non-interactively renew * all * of your
   certificates, run "certbot renew"
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt: https://letsencrypt.org/donate
   Donating to EFF: https://eff.org/donate-le
```

The certificate has been generated successfully. The files are available in the `/etc/letsencrypt/live/example-certbot.org/` directory where the certificates and the private key are located.

The private key is, as the name suggests, **private**. It must not be communicated to anyone or even be on any public medium (FTP, USB key, etc.).

It is now possible to use the certificate for any application.

## Using the certificate

### Nginx

On Nginx, the following directives must be added on the vhost corresponding to the domain name `example-certbot.org`:

```
listen 443 ssl;

ssl_certificate /etc/letsencrypt/live/example-certbot.org/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/example-certbot.org/privkey.pem;
```

### Apache

On Apache, the following directives must be added to the vhost corresponding to the domain name `example-certbot.org`:

```
SSLCertificateFile /etc/letsencrypt/live/example-certbot.org/fullchain.pem
SSLCertificateKeyFile /etc/letsencrypt/live/example-certbot.org/privkey.pem
```
