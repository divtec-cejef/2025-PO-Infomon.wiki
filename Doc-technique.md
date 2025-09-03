# Doc technique du projet

Table des matières : 

[Infomon](url)

[Unity](url)

[Script](url)

[Tag NFC](url)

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



