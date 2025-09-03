# Doc technique du projet

Table des matières : 

[Infomon](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#infomon)

[Unity](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#unity)

[Script](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#script)

[Tag NFC](https://github.com/divtec-cejef/2025-PO-Infomon/wiki/Doc-technique#tag-nfc)

## Infomon

Les infomons sont modéliser depuis blockbench mais tout objet qui ont l'extension .FBX peuvent être utiliser. 
Pour implémenter de nouveau Infomon il faut donc :
* un .FBX
* la texture du modèles (souvent en .png)
* Ses données en tableau Json

{
"id": 1,
  
"nom": "Glitchat",

  "type": ["Bug"],

  "pv": 50,

  "attaque": 25,

  "defense": 15,

  "vitesse": 30,

  "attaques": [ 

    { "nom": "Griffe Bug", "puissance": 15 },

    { "nom": "Virus Shot", "puissance": 25 }

   ],

  "niveau": 5,

  "experience": 0

}

Les infomons dans le jeux sont animer et géré de façon efficace est complexe. Pour des objets basique une simple exportation des 3 objets cité au dessus suffise. Pour une bonne gestion Des animations ou des tailles d'Infomon des script et ajustement devront être fait sur Unity

## Unity

Dans Unity le projet contient une architecture simple et compréhensible rapidement : 
* 1 scène de RA pour afficher les captures des infomons
* 1 scène pour les différent menu


Chaque menu est géré via l'aide d'un panel. Il y a : 
* un panel pour la recherche
* un panel pour la boutique de Soin
* un panel pour la boutique d'objet
* un panel pour la boutique d'Infocube
* un panel pour le sac à dos de Soin
* un panel pour le sac à dos d'objet
* un panel pour le sac à dos d'Infocube
* un panel pour l'infodex
* un panel pour la fiche technique des Infomons

Les panels s'activent et se désactivent via des boutons et des scripts qui les lies les uns aux autres.

## Script

(attente de passage par doxygène des scripts)

## Tag NFC

Notre jeu **Pokémon en réalité augmentée** a pour objectif de réduire au maximum la barrière entre l’imaginaire et le réel.  

Dans ce but, nous avons pensé à recréer les fameuses **“hautes herbes”** qui, dans les jeux de la licence, permettent de rencontrer des Pokémon.  

Pour cela, de la **fausse haute herbe en plastique** sera disposée sur les tables, dans lesquelles seront cachés des **autocollants NFC**.  
Une fois en contact avec le téléphone de l'utilisateur, ces autocollants déclencheront une **phase de capture** contre un Infomon.  

La fausse haute herbe en plastique sera donc un **moyen de rencontrer des Infomons**.  

---

Les tag NFC sont scanner nativement par les téléphone mais pour que unity capte les signaux NFC il faut traduire les signale vers Unity via un plugin kotline. Le plugin est un .AAR qui permet de tourner efficacement sur mobile.

(attente de doxygène pour le plugin)

---

## Mise en pratique

- L'utilisateur fouille dans les hautes herbes avec son téléphone.  
- Si un **autocollant NFC** est trouvé, une **phase de capture** contre un **Infomon aléatoire** est lancée.  
- L'utilisateur est prévenu par :  
  - 📳 une **vibration du téléphone**  
  - 💡 un **flash lumineux**  
  - 🔊 un **effet sonore**  
![Exemple de fonctionnement](https://github.com/user-attachments/assets/b31254b1-9e44-4dab-bbc9-d8edb9251814")


![alt](https://github.com/user-attachments/assets/b31254b1-9e44-4dab-bbc9-d8edb9251814)