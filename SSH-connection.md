# Summary

- [Summary](#summary)
  - [Français](#français)
    - [Clé SSH](#clé-ssh)
    - [Mot de passe](#mot-de-passe)
  - [English](#english)
    - [SSH key](#ssh-key)
    - [Password](#password)

## Français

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

---

## English

When creating or re-initializing a machine, it is possible either to use an SSH key or to use a password (entering both is also possible).

During the machine creation process, a non-root user will be created. The name of this non-root user can be found on the server page on the SmallCloud interface. It is available next to the IP information of the server or by clicking on the "More information" button in the "SSH" field.

### SSH key

*When an SSH key is used, it is added to the root user and to the non-root user.*

You can either log in as root directly, or with the non-root user created during the machine creation process and change to root afterwards.

```bash
ssh root@<IP>
# Or
ssh <NON-ROOT-USER>@<IP>
```

### Password

*When a password is used, the password will be applied to the root user and the non-root user.*

By default, logging in as root using a password is not allowed. It is **mandatory** to go through the non-root user created during the creation process and then to log in as root.

```bash
ssh <NON-ROOT-USER>@<IP>
# Then
su - # The password is the same as the one used to log in with the non-root user
```
