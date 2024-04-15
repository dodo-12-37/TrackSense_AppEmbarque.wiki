Bienvenue dans l'application embarquée de votre TrackSense !

Vous trouverez ici la description du fonctionnement de l'application embarquée.

Vous trouverez également les informations nécessaire pour utiliser l'application.

## Matériel nécessaire

- Le Lilygo de votre TrackSense
- Un ordinateur
- Git
- Visual Studio Code
    - PlatformIO
- Un cable USB-C

## Procédure d'installation

Avant de commencer, il est nécessaire d'avoir effectué le branchement des composants !

1. Télécharger Visual Studio Code [disponible ici](https://code.visualstudio.com/Download)
2. Installer le pluging PlatformIO [disponible ici](https://platformio.org/install/ide?install=vscode)
3. Installer Git [disponible ici](https://git-scm.com/downloads)
4. Récupérer le code de l'application depuis GitHub
    - Créer un répertoire `TrackSense` à la racine de votre disque dur
    - Ouvir un terminal dans le répertoire `TrackSense` 
    - Cloner le dépôt avec la commande `git clone https://github.com/dodo-12-37/TrackSense_AppEmbarque.git`
5. Exécuter Visual Studio Code
6. Ouvrir le répertoire `TrackSense/TrackSense_AppEmbarque\src\AppEmbarqueeTS` 
    > ![Ouvrir un dossier](./Images/VSCode-Ouvrir_dossier.PNG)
7. Patienter le temps que PlatformIO se lance automatiquement.
8. Brancher votre TrackSense avec le cable USB-C.
9. **!! ATTENTION !!** Il ne doit pas avoir de carte microSD dans le Lilygo
10. Dans Visual Studio Code, aller dans l'extension PlatformIO puis dans `PROJECT TASKS/release/Platform` et cliquer sur `Build Filesystem Image`
    > ![Compilation File System](./Images/VSCode-Build-Filesystem-Image.PNG)
11. Vérifier que la compilation à réussie avant de continuer 
    > ![Compilation File System](./Images/VSCode-Build-Filesystem-Image_Success.PNG)
12. Dans `PROJECT TASKS/release/General` et cliquer sur `Upload Filesystem Image` 
    > ![Compilation File System](./Images/VSCode-Upload-Filesystem-Image.PNG)
13. Patienter jusqu'à ce que le chargement dans le TrackSense soit terminé 
    > ![Compilation File System](./Images/VSCode-Upload-Filesystem-Image_Success.PNG)
14. Dans `PROJECT TASKS/release/General` et cliquer sur `Build` 
    > ![Compilation](./Images/VSCode-Build.PNG)
15. Vérifier que la compilation à réussie avant de continuer 
    > ![Success](./Images/VSCode-Build_Success.PNG)
16. Dans `PROJECT TASKS/release/General` et cliquer sur `Upload` 
    > ![Chargement](./Images/VSCode-Upload.PNG) 
17. Patienter jusqu'à ce que le chargement dans le TrackSense soit terminé 
    > ![Success](./Images/VSCode-Upload_Success.PNG)
18. Votre TrackSense devrait démarrer et la page d'initialisation apparaitre
    > ![Boot](./Images/TS-Reboot.gif)
19. Débrancher le TrackSense

## La suite !

Félicitation ! Vous avez installer l'application embarquée dans votre TrackSense ! Vous pouvez maintenant passer à la suite [ici](https://github.com/dodo-12-37/TrackSense/wiki/Home#3-votre-cloud) !