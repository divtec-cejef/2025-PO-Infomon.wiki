<h1>Infomon Display</h1>

<h2>Fonctionnalités</h2>
<ul>
<li>Affiche en détail les informations d’un Infomon sélectionné</li>
<li>Met à jour les textes, l’image et les statistiques</li>
<li>Génère dynamiquement les barres de statistiques avec couleurs adaptées</li>
<li>Permet de lancer la scène AR correspondante à l’Infomon sélectionné</li>
</ul>

<h2>Installation</h2>
<ol>
<li>Créer un GameObject <code>InfomonDisplay</code> dans ton canvas</li>
<li>Attacher le script <code>InfomonDisplay.cs</code></li>
<li>Assigner les références suivantes :
  <ul>
    <li><code>nameText</code>, <code>descriptionText</code>, <code>explicationsText</code></li>
    <li><code>infomonImage</code> et <code>TypeText</code></li>
    <li><code>statBarPrefab</code> : prefab représentant une barre de stat</li>
    <li><code>statsParent</code> : objet contenant les barres (souvent un <code>VerticalLayoutGroup</code>)</li>
  </ul>
</li>
</ol>

<h2>Hiérarchie type</h2>
<pre><code>Canvas
 └─ InfodexDetailPanel
     ├─ RawImage (Infomon)
     ├─ TMP_Text (Nom, Description, Type)
     ├─ StatsParent (VerticalLayout)
     └─ Bouton "Voir en AR"
</code></pre>

<h2>Paramètres publics</h2>

Paramètre | Description
-- | --
nameText | Nom de l’Infomon
descriptionText | Description
explicationsText | Texte d’explication supplémentaire
infomonImage | Image (RawImage)
TypeText | Type affiché
statBarPrefab | Prefab utilisé pour chaque statistique
statsParent | Parent des barres de stats

<h2>API Publique</h2>
<pre><code class="language-csharp">public void DisplayInfomon(InfomonData data)
public void LaunchARScene()
</code></pre>

<h3><code>DisplayInfomon()</code></h3>
<p>Remplit l’interface avec les données d’un <code>InfomonData</code> et génère ses barres de statistiques avec couleurs personnalisées selon le type.</p>

<h3><code>LaunchARScene()</code></h3>
<p>Sauvegarde le nom de l’Infomon sélectionné dans <code>PlayerPrefs</code> et charge la scène <code>ARPlaceScene</code>.</p>

<h2>Couleurs par type de statistique</h2>
<pre><code>• Attack  → Rouge
• Defense → Bleu clair
• HP      → Vert
• Speed   → Violet
</code></pre>

<h2>Exemple d’intégration</h2>
<pre><code class="language-csharp">FindFirstObjectByType&lt;InfomonDisplay&gt;().DisplayInfomon(selectedData);
</code></pre>

<h2>PlayerPrefs utilisés</h2>
<ul>
<li><code>SelectedInfomon</code> : Nom de l’Infomon choisi pour la scène AR</li>
</ul>

<h2>Dépendances</h2>
<ul>
<li><code>InfomonData</code> : Contient nom, description, type, image, stats</li>
<li><code>StatBar</code> : Script du prefab utilisé pour afficher les stats</li>
<li><code>SceneManager</code> : Pour le chargement de la scène AR</li>
</ul>