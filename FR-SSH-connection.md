# Introduction

- [Introduction](#introduction)
    - [Clé SSH](#clé-ssh)
    - [Mot de passe](#mot-de-passe)

Lors de la création ou une ré-initialisation d'une machine, il est possible soit d'utiliser une clé SSH soit d'utiliser un mot de passe (renseigner les deux est également possible).

Durant le processus de création de la machine, un utilisateur non-root sera créé. Le nom de cet utilisateur non-root peut être trouvé sur la page du serveur sur l'interface SmallCloud. Il est disponible à côté des informations IP du serveur ou en cliquant sur le bouton "Plus d'information" dans le champ "SSH".

### Clé SSH

*Lorsqu'une clé SSH est utilisée, elle est ajoutée à l'utilisateur root et à l'utilisateur non-root.*

Il est possible soit de se connecter en root directement, soit avec l'utilisateur non-root créé durant le processus de création de la machine et passer en root par la suite.

```bash
ssh root@<IP>
# Ou 
ssh <USER-NON-ROOT>@<IP>
```

### Mot de passe

*Lorsqu'un mot de passe est utilisé, le mot de passe sera appliqué à l'utilisateur root et à l'utilisateur non-root.*

Par défaut, la connexion SSH en root en utilisant un mot de passe n'est pas autorisé. Il est **obligatoire** de passer par l'utilisateur non-root créé durant le processus de création puis de se connecter en root.

```bash
ssh <USER-NON-ROOT>@<IP>
# Puis
su - # Le mot de passe est le même que celui utilisé pour se connecter avec l'utilisateur non-root
```
