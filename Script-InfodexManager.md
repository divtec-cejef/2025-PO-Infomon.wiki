<h1>Infodex Manager</h1>

<h2>Fonctionnalités</h2>
<ul>
<li>Affichage dynamique de la grille d’Infomons</li>
<li>Gestion de l’état de capture via <code>PlayerPrefs</code></li>
<li>Affichage automatique du dernier Infomon capturé</li>
<li>Bascule entre les panels : recherche, liste, détails</li>
</ul>

<h2>Installation</h2>
<ol>
<li>Créer un GameObject <code>InfodexManager</code></li>
<li>Attacher le script <code>InfodexManager.cs</code></li>
<li>Assigner les références :
  <ul>
    <li><code>gridParent</code> (conteneur de boutons)</li>
    <li><code>buttonPrefab</code> (prefab d’un bouton d’Infomon)</li>
    <li><code>infomonDisplay</code> (composant pour afficher les détails)</li>
    <li><code>infodexPanel</code>, <code>detailPanel</code>, <code>recherchePanel</code></li>
  </ul>
</li>
</ol>

<h2>Hiérarchie type</h2>
<pre><code>Canvas
 ├─ InfodexPanel
 │   └─ Grid (assigné à gridParent)
 ├─ DetailPanel
 └─ RecherchePanel
</code></pre>

<h2>Paramètres publics</h2>

Paramètre | Description
-- | --
allInfomons | Tableau de données d’Infomon (ScriptableObject ou autre)
buttonPrefab | Prefab de bouton pour la grille
gridParent | Conteneur de la grille
infomonDisplay | Composant gérant l’affichage du détail
infodexPanel | Panel principal de la grille
detailPanel | Panel de fiche détaillée
recherchePanel | Panel de recherche ou d’attente

<h2>API Publique</h2>
<pre><code class="language-csharp">public void RefreshInfodex()
public void OnInfomonSelected(InfomonData data)
public void ShowInfodex()
public void ShowDetail()
public void ShowRecherche()
</code></pre>

<h2>Fonctionnement</h2>
<pre><code>1. Au démarrage, charge les captures via PlayerPrefs
2. Si un Infomon vient d’être capturé, affiche sa fiche directement
3. Sinon, affiche la grille d’Infodex
4. Les boutons capturés sont interactifs, les autres grisés</code></pre>

<h2>PlayerPrefs utilisés</h2>
<ul>
<li><code>Captured_[NomInfomon]</code> : Booléen de capture</li>
<li><code>LastCapturedInfomon</code> : Nom du dernier capturé</li>
</ul>

<h2>Exemple d’intégration</h2>
<pre><code class="language-csharp">FindFirstObjectByType&lt;InfodexManager&gt;().RefreshInfodex();
</code></pre>

<h2>Dépendances</h2>
<ul>
<li><code>InfomonButton</code> pour l’affichage de chaque entrée</li>
<li><code>InfomonDisplay</code> pour l’affichage du détail</li>
<li><code>PlayerPrefs</code> pour la persistance</li>
</ul>