<h1>Cube Thrower</h1>

<h2>Fonctionnalités</h2>
<ul>
<li>Gère le lancer du cube (“Infocube”) via un mouvement tactile</li>
<li>Détermine la vitesse et direction du lancer</li>
<li>Verrouille/déverrouille le cube lors de la capture</li>
<li>Réinitialise la position du cube automatiquement</li>
</ul>

<h2>Installation</h2>
<ol>
<li>Créer un GameObject avec le tag <code>Infocube</code></li>
<li>Attacher un <code>Rigidbody</code> et le script <code>CubeThrower.cs</code></li>
<li>Assigner le composant <code>AimAssist</code> sur le même objet</li>
<li>Configurer les valeurs dans l’inspecteur : vitesses, distances, etc.</li>
</ol>

<h2>Paramètres publics</h2>

Paramètre | Description
-- | --
minSwipeDist | Distance minimale pour considérer un lancer
maxCubeSpeed | Vitesse maximale du cube
minThrowSpeed | Vitesse minimale requise
cubeDistance | Distance du cube depuis la caméra
burstThreshold | Seuil pour valider un mouvement de lancer
recentTimeWindow | Fenêtre de calcul de la vitesse récente

<h2>API Publique</h2>
<pre><code class="language-csharp">public void LockCube()
public void UnlockCube()
public GameObject GetCube()
</code></pre>

<h2>Fonctionnement</h2>
<pre><code>1. Le joueur touche le cube (tag "Infocube")
2. Le cube suit le doigt pendant le mouvement
3. Si le mouvement est assez rapide, une force est appliquée
4. Le cube est lancé vers la direction du geste
5. Si le cube retombe trop bas, il est réinitialisé</code></pre>

<h2>Exemple d’intégration</h2>
<pre><code class="language-csharp">CubeThrower cubeThrower = FindFirstObjectByType&lt;CubeThrower&gt;();
cubeThrower.LockCube();   // Figer pendant la capture
cubeThrower.UnlockCube(); // Réinitialiser après</code></pre>

<h2>Dépendances</h2>
<ul>
<li><code>UnityEngine.InputSystem</code> (nouveau système tactile)</li>
<li><code>AimAssist</code> (doit être présent sur le cube)</li>
<li><code>Infomon</code> (objet cible avec tag “Infomon”)</li>
</ul>

<hr>