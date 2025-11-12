## Fonctionnalités

<ul>
<li>Gére les scène après la capture</li>
<li>Permet d'afficher la page de détail automatiquement</li>
</ul>

## Installation

<ol>
<li>Créer une gameObject dans la scène Recherche</li>
<li>Assigner le script <code>aprescapture.cs</code> dessus</li>
<li>Connecter les boutons au GameObject</li>
</ol>

<h2>Paramètres publics</h2>

Paramètre | Description
-- | --
RecherchePanel | Le panel de la recherche (panel par défaut a désactiver)
infodexPanel | le panel de détail de l'infomon

## Fonctionnement
<pre><code>1. La scène de détail de l'infomon est lancé
2. La scène Recherche est désactivé si elle est activé et si aucun infomon capturé ne la lance pas.</code></pre>



