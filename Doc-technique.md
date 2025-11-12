# Doc technique du projet

Table des matières : 

[Infomon](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#infomon)

[Unity](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#unity)

[Script](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#script)

[Tag NFC](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#tag-nfc)

[Fonctionnalité](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#fonctionnalite)

## Infomon

Les infomons sont modélisés depuis Blockbench mais tout les objets qui possèdent l'extension **.fbx** peuvent être utilisé 
pour implémenter de nouveaux Infomons il faut donc :
* un .fbx
* la texture du modèle (souvent en .png)
* Une description, le cas réel de l'infomon

Les infomons dans le jeu sont animés et gérés de façon efficace et complexe. Pour des objets basiques une simple exportation des 2 objets cités au dessus suffisent. Pour une bonne gestion des animations ou des tailles d'Infomons, des scripts et ajustement devront être faits sur Unity

## Unity

Dans Unity le projet contient une architecture simple et compréhensible rapidement : 
* 1 scène de RA pour afficher les captures des infomons
* 1 scène pour les différents menus
* 1 scène pour reafficher les infomons capturé


Chaque menu est géré via l'aide d'un panel. Il y a : 
* un panel pour la recherche
* un panel pour l'Infodex
* un panel pour la fiche technique des Infomons

Les panels s'activent et se désactivent via des boutons et des scripts qui les lies les uns aux autres.

## Script

Les scripts sont séparé en plusieurs partie.

Ci-dessous vous aurez un exemple pour chaque catégorie de script.

Plusieurs script peuvent être Dans la même catégorie

* [Script d'affichage dynamique](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/script-infomon-UI)
* [Script de changement de page et d'animation](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/script-Scroll)
* [Script de fonctionnement du jeux](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Script-CatchManager)
* [Script d'input du joueurs](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/script-Touch-Input)
* [Script de passage d'information et de tutoriel](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Script-TutorielMinimal)
* [Script de captage de NFC](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Script-NFC)
* [Script de débug et de Stockage](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Script-InfodexManager)

## Tag NFC

Notre jeu **Pokémon en réalité augmentée** a pour objectif de réduire au maximum la barrière entre l’imaginaire et le réel.  

Dans ce but, nous avons pensé à recréer les fameuses **“Grotte de pokémons”** qui, dans les jeux de la licence, permettent de rencontrer des Pokémons.  

Pour cela, de la **Une grotte faite en imprimente 3D** sera disposée sur les tables, dans lesquelles seront cachés des **autocollants NFC**.  
Une fois en contact avec les téléphones mis à disposition, ses autocollants déclencheront une **phase de capture** contre un Infomon.  

La fausse Grotte en plastique sera donc un **moyen de rencontrer des Infomons**.  

---

Les tags NFC sont scannés nativement par les téléphones mais pour que unity capte les signaux NFC il faut traduire les signaux vers Unity via un plugin kotline. Le plugin est un **.aar** qui permet de tourner efficacement sur mobile.

Le plugin est uniquement là pour intercepter la commande "Backpack" depuis les tags NFC pour pouvoir utiliser cette appel il faut dans la logique du jeux travail sur ça.

---

## Mise en pratique

- L'utilisateur fouille dans la grotte avec son téléphone.  
- Si un **autocollant NFC** est trouvé, une **phase de capture** contre un **Infomon aléatoire** est lancée.  
- L'utilisateur est prévenu par :  
  - 📳 une **vibration du téléphone**  
  - 🔊 un **effet sonore**  
![Exemple de fonctionnement](https://github.com/user-attachments/assets/b31254b1-9e44-4dab-bbc9-d8edb9251814)
---
##Fonctionnalité

