# Doc technique du projet

Table des matières : 

[Blockbench](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#blockbench)

[Infomon](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#infomon)

[Unity](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#unity)

[Script](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#script)

[Tag NFC](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#tag-nfc)

[Fonctionnalité](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#fonctionnalite)

## [Blockbench](https://www.blockbench.net/)

Blockbench est un logiciel libre et open source de modélisation 3D low-poly, et c'est le logiciel utilisé dans ce projet pour créer les apparences des différents Infomons. Les bases des modèles 3D ont été pris depuis ce [repo Gitlab](https://gitlab.com/cable-mc/cobblemon-assets/-/tree/master/blockbench/pokemon). 

Lors de la création d'un Infomon, il faut d'abord une idée, puis il faut sélectionner le modèle le plus adéquat parmi ceux du repos et télécharger le fichier Blockbench. Il faut également prendre soin de vérifier à l'intérieur de Blockbench que le modèle 3D a bien des animations (certains n'en ont pas encore). 

Ensuite, il faut modifier le modèle dans Blockbench et modifier la texture. Pour une modification un peu plus poussée et plus simple, peut-être utiliser un logiciel d'éditeur d'images externe par exemple Gimp. 

Lorsque le modèle est prêt, exporter en format FBX ASCII (et non binaire car il ne fonctionne pas encore très bien). Il faut également sauvegarder l'image et importer ces 2 fichiers dans Unity.

## Infomon

Les infomons sont modélisés depuis [Blockbench](https://www.blockbench.net/), mais tout les objets qui possèdent l'extension **.fbx** peuvent être utilisés. Pour implémenter de nouveaux Infomons il faut donc :
* Un .fbx
* La texture du modèle (souvent en .png)
* Les informations de l'Infomon (son nom, son type, sa description, son inspiration de la vie réelle, etc.) à afficher dans l'infodex (exemple : un cheval de Troie)

Pour des objets basiques : une simple exportation des 2 objets cités au dessus suffisent. Pour une bonne gestion des animations ou des tailles d'Infomons ainsi que les rendre fonctionnels dans le jeu, des scripts et ajustements devront être effectués sur Unity, tels que : 
* Un prefab variant créé depuis le fbx
* Les différents composants mis sur le fbx (regarder les autres infomons comme référence)
* Une hitbox ajustée à la taille du modèle (elle doit couvrir le corps principal du modèle, c'est ok de la faire relativement petite car un léger aim assist a été mis en place) 
* Un animateur Unity gérant les animations (copier depuis un autre Infomon et remplacer par les bonnes animations et masques)
* Un masque pour gérer les quirks (animations qui cassent la monotonie des animations d'idling des Infomons à intervalles irréguliers) 
* Les rajouter dans les Gestionnaire de placement et de capture dans les scène ARCatch et ARPlace

**!!! Il arrive que des faces clip (qui s'entrechoquent / rentrent les unes dans les autres ) à l'intérieur du modèle une fois rajouté en jeu. Il suffit d'en supprimer le maximum afin d'avoir un modèle propre. Cela semble être un problème avec l'exportation de Blockbench en FBX.** 

## Unity

Dans [Unity](https://unity.com/fr/download) le projet contient une architecture simple et compréhensible rapidement : 
* 1 scène de **Réalité Augmentée** pour afficher les captures des infomons
* 1 scène pour les différents menus
* 1 scène pour réafficher les infomons capturés


Chaque menu est géré à l'aide d'un panneau. Il y a un panneau pour : 
* la recherche
* l'Infodex
* la fiche technique (contenant les informations) sur chaque Infomons

Les panneaux s'activent et se désactivent grâce à des boutons et à des scripts qui les relient les uns aux autres.

## Script

Les scripts sont séparés en plusieurs parties

Ci-dessous vous aurez un exemple pour chaque catégorie de script

Plusieurs script peuvent être dans la même catégorie :

* [Script d'affichage dynamique](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/script-infomon-UI)
* [Script de changement de page et d'animation](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/script-Scroll)
* [Script de fonctionnement du jeux](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Script-CatchManager)
* [Script d'input du joueurs](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/script-Touch-Input)
* [Script de passage d'information et de tutoriel](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Script-TutorielMinimal)
* [Script de captage de NFC](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Script-NFC)
* [Script de débug et de Stockage](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Script-InfodexManager)

## Tag NFC

Notre jeu **Pokémon en Réalité Augmentée** a pour objectif de réduire au maximum la barrière entre le virtuel et le réel.  

Dans ce but, nous avons pensé à recréer les **“Grotte de Pokémons”** qui, dans les jeux de la licence, permettent de rencontrer des Pokémons.

Pour cela, **Une grotte faite en imprimante 3D** sera disposée sur les tables, dans lesquelles seront cachés des **autocollants NFC**  
Une fois en contact avec le téléphone mis à disposition, ses autocollants déclencheront une **phase de capture** contre un Infomon

La fausse Grotte en plastique sera donc un **moyen de rencontrer (capturer) des Infomons**  

---

Les tags NFC sont scannés nativement par les téléphones mais pour que Unity capte les signaux NFC il faut traduire les signaux vers Unity via un plugin Kotlin. Le plugin est un **.aar** qui permet de tourner efficacement sur mobile. Le plugin est configuré et fonctionnel. Il faut juste **ne pas toucher** le panel NFC de la scène Recherche.

Le plugin est uniquement là pour intercepter le Texte *Backpack* envoyée depuis les tags NFC. Pour pouvoir utiliser cet appel, la logique du jeu doit être adaptée en conséquence.
---

## Mise en pratique

- L'utilisateur fouille dans la grotte avec son téléphone 
- Si un **autocollant NFC** est trouvé, une **phase de capture** contre un **Infomon aléatoire** est lancée  
- L'utilisateur est prévenu par :  
  - 📳 une **vibration du téléphone** 
  - 🔊 un **effet sonore**  

![Exemple de fonctionnement](https://github.com/user-attachments/assets/6e9e64e5-5884-42eb-9022-33d9c1ef7b36)
---

