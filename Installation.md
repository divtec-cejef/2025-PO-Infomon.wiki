# Logiciels à télécharger pour manipuler le projet
* Modèles 3D : [Blockbench](https://www.blockbench.net/downloads), dernière version (à noter qu'on peut également simplement utiliser la version web si on ne veut pas l'installer)
* Développement : [Unity](https://unity.com/fr/download), Version 6000.1.6f1 (cette version a une vulnérabilité, mais puisqu'on ne publie pas l'application ce n'est pas un problème). Notez qu'il faut d'abord installer Unity Hub avant de pouvoir sélectionner la version de l'éditeur à installer, il faut également cocher les options de support de build Android.
* IDE : [Visual Studio](https://visualstudio.microsoft.com/fr/), dernière version (installé automatiquement avec Unity)
* Gestion de version : [Github Desktop](https://desktop.github.com/download/), dernière version

Veuillez noter que certains de ces logiciels ne sont pas strictement nécessaires selon ce que vous avez besoin de faire avec le projet.

# Mise en place et build
1. Installer les logiciels
2. Cloner le projet avec Github Desktop
3. Ouvrir le projet dans Unity
4. Réaliser les modifications
5. Brancher le téléphone en USB (préférablement haut-débit)
5. *Optionnel : Installer "Unity Remote" sur le téléphone pour tester directement depuis l'éditeur Unity (test rudimentaire sans RA)*
6. S'assurer que le téléphone a les options de développement activées et le débogage USB activé
7. Se rendre dans "Build Profiles" et s'assurer que le téléphone est bien détecté et sélectionné comme cible
8. Réaliser un "Build and Run" dans Unity (dans les menus en haut à gauche ou en appuyant sur le raccourci clavier Ctrl + B)
9. Débrancher le téléphone et tester les modifications sur celui-ci