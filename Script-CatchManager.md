<h1>Catch Manager</h1>

<h2>Fonctionnalités</h2>
<ul>
<li>Gère le processus de capture d’un Infomon</li>
<li>Contrôle visuel du cube (normal/emissive)</li>
<li>Effet de capture avec particules et transition</li>
<li>Stockage des captures via <code>PlayerPrefs</code></li>
<li>Retour automatique à la scène “Recherche” après capture</li>
</ul>

<h2>Installation</h2>
<ol>
<li>Créer un GameObject <code>CatchManager</code> dans la scène de capture</li>
<li>Assigner le script <code>CatchManager.cs</code></li>
<li>Connecter les éléments UI : <code>catchButton</code>, <code>catchText</code>, <code>stateText</code></li>
<li>Assigner le matériau de succès (<code>successMaterial</code>) et les références AR</li>
</ol>

<h2>Paramètres publics</h2>

Paramètre | Description
-- | --
catchButton | Bouton pour lancer la capture
catchText | Texte affichant le nombre total de captures
stateText | Texte d’état (“Attrape-le !”, “Tentative...”, etc.)
successMaterial | Matériau appliqué lors d’une capture réussie
CATCH_RATE | Taux de réussite (0–100)
ARsession | Session AR à activer/désactiver
XRorigin | Racine AR Foundation
SWIPE_TRESHOLD / TIME_TRESHOLD | Réglages de sensibilité (non utilisés ici)

<h2>Fonctionnement</h2>
<pre><code>1. L’Infocube est lancé via CubeThrower.cs
2. Quand il entre en collision avec un Infomon, Catch() est appelé
3. L’Infomon est réduit et animé
4. Si la capture réussit, l’Infomon est sauvegardé
5. La scène “Recherche” est chargée pour afficher la fiche</code></pre>

<h2>API Publique</h2>
<pre><code class="language-csharp">IEnumerator Catch()
void onInfomonAppears(GameObject newInfomon)
</code></pre>

<h3>Exemple d’intégration :</h3>
<pre><code class="language-csharp">void OnInfomonSpawned(GameObject infomon)
{
    FindFirstObjectByType&lt;CatchManager&gt;().onInfomonAppears(infomon);
}
</code></pre>

<h2>PlayerPrefs utilisés</h2>
<ul>
<li><code>Captured_[NomInfomon]</code> : Booléen de capture (1 = capturé)</li>
<li><code>LastCapturedInfomon</code> : Nom du dernier Infomon capturé</li>
<li><code>CatchCounter</code> : Nombre total de captures</li>
</ul>

<h2>Dépendances</h2>
<ul>
<li><code>CubeThrower</code> pour le lancer de cube</li>
<li><code>InfomonIdentity</code> pour accéder aux données de l’Infomon</li>
<li><code>InfodexManager</code> pour affichage après capture</li>
</ul>

<hr>