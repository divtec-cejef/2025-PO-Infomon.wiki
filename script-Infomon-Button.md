<h1>Infomon Button</h1>

<h2>Fonctionnalités</h2>
<ul>
<li>Affiche un Infomon sous forme de bouton dans la grille de l’Infodex</li>
<li>Gère l’état capturé / non capturé visuellement</li>
<li>Envoie la sélection au <code>InfodexManager</code> si l’Infomon est capturé</li>
<li>Affiche des placeholders ("???") pour les Infomons non encore découverts</li>
</ul>

<h2>Installation</h2>
<ol>
<li>Créer un prefab de bouton représentant un Infomon</li>
<li>Attacher le script <code>InfomonButton.cs</code></li>
<li>Assigner les références UI dans l’inspecteur :
  <ul>
    <li><code>idText</code> : identifiant ou numéro</li>
    <li><code>infomonImage</code> : image de l’Infomon</li>
    <li><code>nameText</code> : nom</li>
    <li><code>typeText</code> : type</li>
    <li><code>questionMarkOverlay</code> : texture pour les Infomons non capturés</li>
  </ul>
</li>
</ol>

<h2>Hiérarchie type</h2>
<pre><code>InfodexPanel
 └─ GridParent
     ├─ InfomonButton (Prefab)
         ├─ RawImage (Tag: image)
         ├─ TMP_Text (Nom)
         ├─ TMP_Text (Type)
         └─ TMP_Text (ID)
</code></pre>

<h2>Paramètres publics</h2>

Paramètre | Description
-- | --
idText | Texte affichant le numéro d’Infomon
infomonImage | Image affichant l’Infomon ou un point d’interrogation
nameText | Nom affiché
typeText | Type affiché
questionMarkOverlay | Texture utilisée quand l’Infomon n’est pas capturé

<h2>API Publique</h2>
<pre><code class="language-csharp">public void Initialize(InfomonData data, InfodexManager parentManager, int index, bool captured)
</code></pre>
<p>Initialise le bouton avec les données de l’Infomon, le manager parent et son index.  
Met à jour l’affichage selon l’état de capture.</p>

<h2>Exemple d’intégration</h2>
<pre><code class="language-csharp">var button = Instantiate(buttonPrefab, gridParent);
button.GetComponent&lt;InfomonButton&gt;()
      .Initialize(data, this, i, captured);
</code></pre>

<h2>Comportement du clic</h2>
<pre><code>• Si l’Infomon est capturé → appel à InfodexManager.OnInfomonSelected(data)
• Sinon → aucun effet (bloqué)
</code></pre>

<h2>Dépendances</h2>
<ul>
<li><code>InfomonData</code> (scriptable object contenant les infos)</li>
<li><code>InfodexManager</code> (gère l’affichage principal de la grille)</li>
<li><code>TextMeshPro</code> pour les éléments texte</li>
</ul>

<hr>