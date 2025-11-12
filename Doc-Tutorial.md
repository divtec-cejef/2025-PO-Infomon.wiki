<html><body>
<!--StartFragment--><html><head></head><body><h1>Système de Tutoriel Persistant</h1>
<h2>Fonctionnalités</h2>
<ul>
<li>Persistance entre les scènes</li>
<li>Sauvegarde automatique de la progression</li>
<li>Highlights visuels sur éléments UI et objets 3D</li>
<li>Gestion des événements (capture, spawn)</li>
<li>Activation/désactivation de panels</li>
</ul>
<h2>Installation</h2>
<ol>
<li>Créer un GameObject <code>TutorialManager</code> à la racine de la hiérarchie</li>
<li>Attacher le script <code>PersistentTutorialManager</code></li>
<li>Configurer les étapes dans l'Inspector</li>
</ol>
<h2>Configuration UI par scène</h2>
<pre><code>Canvas
  └─ TutoPanel (Tag: TutoPanel)
      ├─ TextTuto (Tag: TutoText)
      └─ ButtonNext (Tag: TutoNext)
</code></pre>
<h2>Paramètres des étapes</h2>

Paramètre | Description
-- | --
sceneName | Nom de la scène Unity
text | Texte d'instruction
isSilentStep | Cache le panel
waitForCapture | Attend la capture d'Infomon
waitForInfocubeSpawn | Attend l'apparition d'un Infocube
objectToHighlight | Nom du GameObject à highlight
highlightType | UIOverlay, WorldGlow ou Arrow
panelName | Panel spécifique à activer
deactivateOtherPanels | Désactive d'autres panels
panelsToDeactivate | Noms séparés par virgules


<h2>Types de Highlight</h2>
<p><strong>UIOverlay</strong> : Overlay pulsant sur élément UI</p>
<p><strong>WorldGlow</strong> : Halo lumineux sur objet 3D</p>
<p><strong>Arrow</strong> : Flèche pointant vers l'élément</p>
<h2>Intégration</h2>
<h3>Notifier une capture</h3>
<pre><code class="language-csharp">if (PersistentTutorialManager.Instance != null)
{
    PersistentTutorialManager.Instance.OnInfomonCaptured();
}
</code></pre>
<h3>Notifier un spawn</h3>
<pre><code class="language-csharp">if (PersistentTutorialManager.Instance != null)
{
    PersistentTutorialManager.Instance.OnInfocubeSpawned();
}
</code></pre>
<h3>Définir un panel à ouvrir</h3>
<pre><code class="language-csharp">if (PersistentTutorialManager.Instance != null)
{
    PersistentTutorialManager.Instance.SetNextPanelToOpen("InfodexPanel");
}
</code></pre>
<h3>Forcer l'étape suivante</h3>
<pre><code class="language-csharp">if (PersistentTutorialManager.Instance != null)
{
    PersistentTutorialManager.Instance.ForceNextStepExternally();
}
</code></pre>
<h2>Exemple de configuration</h2>
<pre><code>Étape 0 : MenuScene
- Text: "Bienvenue ! Clique sur ce bouton pour capturer"
- Object To Highlight: CaptureButton
- Highlight Type: UIOverlay

Étape 1 : ARCatchScene
- Text: "Déplace ton téléphone pour scanner"
- Auto Hide After Click: true

Étape 2 : ARCatchScene
- Is Silent Step: true
- Wait For Infocube Spawn: true

Étape 3 : ARCatchScene
- Text: "Appuie sur le cube pour capturer"
- Object To Highlight: Infocube
- Highlight Type: WorldGlow

Étape 4 : ARCatchScene
- Is Silent Step: true
- Wait For Capture: true
- Object To Highlight: Infocube

Étape 5 : MenuScene
- Panel Name: InfodexPanel
- Text: "Voici ton Infomon capturé"
</code></pre>
<h2>API Publique</h2>
<pre><code class="language-csharp">PersistentTutorialManager.Instance.OnInfomonCaptured()
PersistentTutorialManager.Instance.OnInfocubeSpawned()
PersistentTutorialManager.Instance.ForceNextStepExternally()
PersistentTutorialManager.Instance.SetNextPanelToOpen(string panelName)
PersistentTutorialManager.Instance.ResetTutorial()
</code></pre>
<h2>Débogage</h2>
<h3>Réinitialiser le tutoriel</h3>
<pre><code class="language-csharp">PersistentTutorialManager.Instance.ResetTutorial();
</code></pre>
<p>Ou via Unity : Edit → Clear All PlayerPrefs</p>
<h3>PlayerPrefs utilisés</h3>
<ul>
<li><code>TutorialStep</code> : Index de l'étape actuelle</li>
<li><code>TutorialCompleted</code> : Tutoriel terminé (0/1)</li>
<li><code>NextPanelToOpen</code> : Panel à ouvrir (temporaire)</li>
</ul></body></html><!--EndFragment-->
</body>
</html>