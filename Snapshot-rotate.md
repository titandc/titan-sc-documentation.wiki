# Summary

- [Summary](#summary)
- [Français](#français)
  - [Installation de l'outil `titan-sc`](#installation-de-loutil-titan-sc)
  - [Création de la tâche planifiée](#création-de-la-tâche-planifiée)
- [English](#english)
  - [Installation of the `titan-sc` tool](#installation-of-the-titan-sc-tool)
  - [Create the scheduled task](#create-the-scheduled-task)

# Français

Cette procédure décrit comment automatiser la création des snapshots de vos serveurs hébergées sur Titan SmallCloud depuis une machine Windows.

## Installation de l'outil `titan-sc`

*Dans la suite de cette documentation, l'outil sera installé dans le répertoire `C:\Program Files\titan-sc\`. Il est possible de l'installer ailleurs en adaptant les chemins.*

Dans un premier temps, il est nécessaire de télécharger et dézipper la dernière version de l'outil [titan-sc-cli](https://github.com/titandc/titan-sc-cli/releases) pour Windows.

Créer le répertoire d'installation `C:\Program Files\titan-sc\` et copier le fichier de l'archive `titan-sc.exe` dans le répertoire `C:\Program Files\titan-sc\`.

Ouvrir un Powershell puis lancer le setup de l'outil :

```powershell
cd "C:\Program Files\titan-sc\"
.\titan-sc.exe setup --token "API TOKEN"
```

La clé API peut être trouvée/générée sur l'interface Titan SmallCloud, en cliquant sur son avatar (en haut à droite de l'interface) puis `Clés API`.

Un fichier de configuration a été créé dans le répertoire d'installation de l'outil `C:\Program Files\titan-sc\config`. 

L'installation de `titan-sc-cli` est maintenant terminée.

## Création de la tâche planifiée

Ouvrir le planificateur de tâche de Windows : `taskschd.msc`.

Dans le panneau de droite, cliquer sur `Create task` puis paramétrez la tâche :

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/windows-create-task-description.png" width="700"/>

Dans l'onglet `Triggers`, cliquer sur le bouton `New` pour ajouter un élément de déclenchement. Veuillez noter que le temps d'attente minimal entre deux snapshots est de 30 minutes. Si un snapshot est déclenché moins de 30 minutes avant le précédent, une erreur sera renvoyée.

Nous recommendons de faire des snapshots au moins tous les deux jours :

* lundi
* mercredi
* vendredi

Ainsi, si un problème survient, il est possible de restaurer un snapshot datant de plusieurs jours.

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/windows-create-trigger.png" width="700"/>

Dans l'onglet `Actions`, cliquer sur le bouton `New`.

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/windows-create-action.png" width="700"/>

* `Program/script` : En cliquant sur le bouton `Browse`, aller chercher l'executable `titan-sc.exe`. Dans l'exemple : `C:\Program Files\titan-sc\titan-sc.exe`
* `Add arguments (optional)` : Arguments du binaire pour l'exécution de la commande choisie. Ici : `snapshot rotate --server-uuid <server_uuid> -f`. *Le `<server_uuid>` peut être trouvé sur l'interface Titan SmallCloud, sur la page du serveur, en cliquant sur le bouton "Plus d'informations".*
* `Start in (optional)` : Répertoire d'exécution de la tâche. Dans notre cas, il est nécessaire de renseigner le chemin où se situe le binaire pour permettre la lecture du fichier de configuration : `C:\Program Files\titan-sc\`

Valider la création de la tâche.

*Vous pouvez tester l'exécution de la tâche en cliquant sur le bouton `Run` sur le panneau de droite afin de vérifier que celle-ci fonctionne bien (attention à bien respecter un délai minimum de 30 minutes entre la prise de snapshots d'une même machine).*

Le snapshot créé est consultable depuis l'interface Titan SmallCloud.

# English

This procedure explains how to take automatic snapshots of your servers hosted on Titan SmallCloud from a Windows machine.

## Installation of the `titan-sc` tool

*In the rest of this documentation, the tool will be installed in the `C:\Program Files\titan-sc\` directory. It is possible to install it elsewhere by adapting the paths.*

First, it is necessary to download and unzip the latest version of the [titan-sc-cli](https://github.com/titandc/titan-sc-cli/releases) tool for Windows.

Create the installation directory `C:\Program Files\titan-sc\` and copy the file from the archive `titan-sc.exe` to the directory `C:\Program Files\titan-sc\`.

Open a Powershell then launch the setup:

```powershell
cd "C:\Program Files\titan-sc\"
.\titan-sc.exe setup --token "API TOKEN"
```

The API key can be found/generated on the Titan SmallCloud interface, by clicking on its avatar (top right of the interface) then `API keys`.

A configuration file has been created in the installation directory of the tool in `C:\Program Files\titan-sc\config`.

The installation of `titan-sc-cli` is now complete.

## Create the scheduled task

Open the Windows task scheduler: `taskschd.msc`.

In the right panel, click on the `Create task` button then configure the task:

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/windows-create-task-description.png" width="700"/>

In the `Triggers` tab, click on the `New` button to add a trigger element. Please note that the minimum wait time between snapshots is 30 minutes. If a snapshot is triggered less than 30 minutes before the previous one, an error will be returned.

We recommend taking snapshots at least every two days:

* Monday
* Wednesday
* Friday

Thus, if a problem arises, it is possible to restore a snapshot that is several days old.

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/windows-create-trigger.png" width="700"/>

In the `Actions` tab, click on the` New` button.

<img src="https://github.com/titandc/titan-sc-documentation/blob/main/assets/img/windows-create-action.png" width="700"/>

* `Program/script`: By clicking on the `Browse` button, find the executable `titan-sc.exe`. In the example: `C:\Program Files\titan-sc\titan-sc.exe`
* `Add arguments (optional)`: Arguments of the binary for the execution of the chosen command. Here: `snapshot rotate --server-uuid <server_uuid> -f`. *The `<server_uuid>` can be found on the Titan SmallCloud interface, on the server page, by clicking the "More information" button.*
* `Start in (optional)`: Directory for executing the task. In our case, it is necessary to enter the path where the binary is located to allow reading of the configuration file: `C:\Program Files\titan-sc\`

Validate the creation of the task.

*You can test the execution of the task by clicking on the `Run` button on the right panel in order to check that it works well (be careful to respect a minimum delay of 30 minutes between taking snapshots of same machine).*

The created snapshot can be viewed from the Titan SmallCloud interface.
