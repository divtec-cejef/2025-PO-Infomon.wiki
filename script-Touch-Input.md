<h1>Touch Input</h1>

<h2>Fonctionnalités</h2>
<ul>
<li>Gère le placement et le repositionnement de l’Infomon en AR</li>
<li>Utilise les surfaces détectées par <code>ARPlaneManager</code> et <code>ARRaycastManager</code></li>
<li>Déclenche une animation de spawn avec effet de fondu</li>
<li>Permet de basculer entre mode interaction et mode placement</li>
<li>Cache ou affiche les objets d’interface selon le mode</li>
</ul>

<h2>Installation</h2>
<ol>
<li>Créer un GameObject <code>TouchInput</code> dans la scène AR</li>
<li>Attacher le script <code>TouchInput.cs</code></li>
<li>Assigner dans l’Inspector :
  <ul>
    <li><code>objectsToPlace</code> : liste d’Infomons (si nécessaire)</li>
    <li><code>infomonManager</code> : référence vers <code>CatchManager</code></li>
    <li><code>cubeThrower</code> : objet contenant le lanceur (désactivé pendant le placement)</li>
    <li><code>spawnAnimationPrefab</code> : prefab d’animation (cylindre ou effet visuel)</li>
  </ul>
</li>
</ol>

<h2>Hiérarchie type</h2>
<pre><code>AR Session Origin
 ├─ AR Camera
 ├─ AR Plane Manager
 ├─ AR Raycast Manager
 ├─ TouchInput (ce script)
 ├─ Infomon (Tag: Infomon)
 ├─ Infocube (Tag: Infocube)
 └─ CubeThrower
</code></pre>

<h2>Paramètres publics</h2>

Paramètre | Description
-- | --
objectsToPlace | Liste d’objets (Infomons) pouvant être placés
infomonManager | Référence au gestionnaire de capture
bias | Index forcé d’un Infomon à placer (-1 = aléatoire)
cubeThrower | Objet du système de lancer (désactivé pendant le placement)
spawnAnimationPrefab | Animation de spawn (cylindre, halo, etc.)
cylinderOffset | Décalage vertical de l’animation
spawnDelay | Temps avant apparition effective de l’Infomon
fadeDuration | Durée de l’effet de fondu à l’apparition

<h2>API Publique</h2>
<pre><code class="language-csharp">public void relocate()
public void UpdateVisib()
</code></pre>

<h3><code>relocate()</code></h3>
<p>Bascule entre le mode <strong>placement</strong> et le mode <strong>interaction</strong> :</p>
<ul>
<li>Active les surfaces AR pour permettre un nouveau positionnement</li>
<li>Désactive les éléments de gameplay (cube, lanceur)</li>
</ul>

<h3><code>UpdateVisib()</code></h3>
<p>Met à jour la visibilité du cube, du lanceur et des plans AR selon l’état actuel du mode.</p>

<h2>Animation de placement</h2>
<pre><code>1. L’utilisateur touche une surface détectée.
2. Le prefab d’animation (ex : cylindre) apparaît brièvement.
3. L’Infomon est déplacé à la position choisie.
4. Un fondu progressif rend l’objet visible (Fade In).
</code></pre>

<h2>Exemple d’intégration</h2>
<pre><code class="language-csharp">// Réactive le mode de placement depuis un bouton UI
public void OnPlaceButton()
{
    FindFirstObjectByType&lt;TouchInput&gt;().relocate();
}
</code></pre>

<h2>Dépendances</h2>
<ul>
<li><code>ARPlaneManager</code> : gestion des surfaces AR</li>
<li><code>ARRaycastManager</code> : détection des points de contact</li>
<li><code>CatchManager</code> : gestion du comportement d’Infomon après le placement</li>
<li><code>UnityEngine.InputSystem</code> : lecture des touches via <code>Touchscreen.current</code></li>
</ul>

<hr>