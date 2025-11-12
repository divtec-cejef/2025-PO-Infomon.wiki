h1>Stat Bar</h1>

<h2>Fonctionnalités</h2>
<ul>
<li>Affiche une statistique d’Infomon sous forme de barre colorée</li>
<li>Met à jour dynamiquement la valeur, le label et les couleurs</li>
<li>Gère un fond atténué pour un rendu visuel clair</li>
<li>Normalise la valeur entre les bornes min/max (1 à 255)</li>
</ul>

<h2>Installation</h2>
<ol>
<li>Créer un prefab <code>StatBar</code> avec la structure suivante :
  <pre><code>StatBar (Prefab)
 ├─ TMP_Text (Label)
 ├─ Image (Barre de remplissage)
 └─ Image (Fond clair)
</code></pre></li>
<li>Attacher le script <code>StatBar.cs</code></li>
<li>Assigner dans l’Inspector :
  <ul>
    <li><code>labelText</code> : texte du label et de la valeur</li>
    <li><code>fillBar</code> : image principale remplie selon la valeur</li>
    <li><code>backgroundBar</code> : fond coloré translucide</li>
  </ul>
</li>
</ol>

<h2>Paramètres publics</h2>

Paramètre | Description
-- | --
labelText | Nom du paramètre (ex : "Attack: 120")
fillBar | Barre colorée remplissant proportionnellement la valeur
backgroundBar | Fond de la barre avec alpha réduit

<h2>Détails techniques</h2>
<ul>
<li><strong>Plage de valeurs :</strong> 1 à 255</li>
<li><strong>fillAmount :</strong> calculé via <code>Mathf.InverseLerp()</code></li>
<li><strong>Effet visuel :</strong> même couleur atténuée sur le fond</li>
</ul>

<h2>Dépendances</h2>
<ul>
<li><code>TextMeshPro</code> pour les textes</li>
<li><code>UnityEngine.UI</code> pour les images</li>
<li>Utilisé par <code>InfomonDisplay.cs</code> pour afficher les statistiques</li>
</ul>