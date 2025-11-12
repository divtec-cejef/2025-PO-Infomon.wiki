<html><body>
<!--StartFragment--><html><head></head><body><h1>📚 Système de Tutoriel Persistant</h1>
<h2>Vue d'ensemble</h2>
<p>Le système de tutoriel persistant permet de guider les joueurs à travers différentes scènes du jeu avec des instructions textuelles, des highlights visuels et une gestion automatique de la progression.</p>
<h3>✨ Fonctionnalités principales</h3>
<ul>
<li><strong>Persistance entre les scènes</strong> : Le tutoriel suit le joueur à travers toutes les scènes</li>
<li><strong>Sauvegarde automatique</strong> : La progression est sauvegardée automatiquement</li>
<li><strong>Highlights visuels</strong> : Mise en évidence d'éléments UI et objets 3D</li>
<li><strong>Modes d'interaction</strong> : Étapes textuelles et étapes silencieuses</li>
<li><strong>Gestion des panels</strong> : Activation/désactivation automatique des panels spécifiques</li>
<li><strong>Détection d'événements</strong> : Attente de capture d'Infomon, spawn d'objets, etc.</li>
</ul>
<hr>
<h2>🎯 Configuration de base</h2>
<h3>1. Installation</h3>
<ol>
<li>Créer un GameObject vide nommé <code>TutorialManager</code> dans la première scène</li>
<li>Attacher le script <code>PersistentTutorialManager</code></li>
<li>Le GameObject doit être à la <strong>racine</strong> de la hiérarchie (pas enfant d'un Canvas)</li>
</ol>
<h3>2. Configuration des UI dans chaque scène</h3>
<p>Chaque scène avec du tutoriel doit contenir :</p>
<pre><code>Canvas
  └─ TutoPanel (Tag: TutoPanel)
      ├─ TextTuto (Tag: TutoText) - TextMeshProUGUI
      └─ ButtonNext (Tag: TutoNext) - Button
</code></pre>
<p><strong>Tags requis :</strong></p>
<ul>
<li><code>TutoPanel</code> : Panel principal du tutoriel</li>
<li><code>TutoText</code> : Texte d'instruction</li>
<li><code>TutoNext</code> : Bouton "Suivant"</li>
</ul>
<hr>
<h2>📝 Types d'étapes</h2>
<h3>Étape standard (avec texte)</h3>
<p>Affiche un texte d'instruction et attend que le joueur clique sur "Suivant".</p>
<pre><code>Scene Name: Recherche
Text: "Bienvenue ! Voici comment capturer des Infomons..."
Is Silent Step: ❌
</code></pre>
<h3>Étape silencieuse</h3>
<p>Cache le panel et laisse le joueur interagir librement.</p>
<pre><code>Scene Name: ARCatchScene
Is Silent Step: ✅
Wait For Capture: ✅
</code></pre>
<h3>Étape avec highlight</h3>
<p>Met en évidence un élément spécifique (bouton, objet 3D).</p>
<pre><code>Scene Name: Recherche
Text: "Appuie sur ce bouton pour scanner"
Object To Highlight: CaptureButton
Highlight Type: UIOverlay
</code></pre>
<hr>
<h2>🎨 Types de Highlight</h2>
<h3>UIOverlay</h3>
<p>Overlay jaune pulsant sur un élément UI (bouton, panel).</p>
<p><strong>Utilisation :</strong> Boutons, menus, éléments d'interface</p>
<pre><code>Object To Highlight: MenuButton
Highlight Type: UIOverlay
</code></pre>
<h3>WorldGlow</h3>
<p>Halo lumineux autour d'un objet 3D dans le monde.</p>
<p><strong>Utilisation :</strong> Infomons, cubes AR, objets interactifs</p>
<pre><code>Object To Highlight: Infocube
Highlight Type: WorldGlow
</code></pre>
<h3>Arrow</h3>
<p>Flèche pointant vers un élément.</p>
<p><strong>Utilisation :</strong> Attirer l'attention sur un élément éloigné</p>
<pre><code>Object To Highlight: InfodexPanel
Highlight Type: Arrow
</code></pre>
<hr>
<h2>⚙️ Paramètres des étapes</h2>
<h3>Paramètres de base</h3>

Paramètre | Type | Description
-- | -- | --
sceneName | string | Nom exact de la scène Unity
panelName | string | Panel spécifique à activer (optionnel)
text | string | Texte d'instruction à afficher
isSilentStep | bool | Cache le panel et laisse interagir


<hr>
<h2>🔌 Intégration dans le code</h2>
<h3>Notifier la capture d'un Infomon</h3>
<pre><code class="language-csharp">// Dans votre script de capture
public void OnInfomonCaptured()
{
    // Votre logique de capture...
    
    // Notifier le tutoriel
    if (PersistentTutorialManager.Instance != null)
    {
        PersistentTutorialManager.Instance.OnInfomonCaptured();
    }
    
    // Charger la scène suivante
    SceneManager.LoadScene("MenuScene");
}
</code></pre>
<h3>Notifier le spawn d'un Infocube</h3>
<pre><code class="language-csharp">// Dans votre script de placement AR
public void SpawnInfocube(Vector3 position)
{
    GameObject infocube = Instantiate(infocubePrefab, position, Quaternion.identity);
    
    // Notifier le tutoriel
    if (PersistentTutorialManager.Instance != null)
    {
        PersistentTutorialManager.Instance.OnInfocubeSpawned();
    }
}
</code></pre>
<h3>Ouvrir un panel spécifique après changement de scène</h3>
<pre><code class="language-csharp">// Avant de changer de scène
public void ReturnToMenu()
{
    // Indiquer quel panel ouvrir
    if (PersistentTutorialManager.Instance != null)
    {
        PersistentTutorialManager.Instance.SetNextPanelToOpen("InfodexPanel");
    }
    
    SceneManager.LoadScene("MenuScene");
}
</code></pre>
<h3>Forcer le passage à l'étape suivante</h3>
<pre><code class="language-csharp">// Dans un script externe
if (PersistentTutorialManager.Instance != null)
{
    PersistentTutorialManager.Instance.ForceNextStepExternally();
}
</code></pre>
<hr>
<h2>📋 Exemple de configuration complète</h2>
<h3>Tutoriel de capture d'Infomon (4 étapes)</h3>
<pre><code>Étape 0 : Introduction
├─ Scene Name: MenuScene
├─ Text: "Bienvenue ! Tu vas apprendre à capturer ton premier Infomon."
├─ Is Silent Step: ❌
└─ Auto Hide After Click: ✅

Étape 1 : Navigation vers la capture
├─ Scene Name: MenuScene
├─ Text: "Clique sur ce bouton pour aller en mode capture"
├─ Object To Highlight: CaptureButton
├─ Highlight Type: UIOverlay
└─ Is Silent Step: ❌

Étape 2 : Scan de l'environnement
├─ Scene Name: ARCatchScene
├─ Text: "Déplace ton téléphone pour scanner l'environnement"
├─ Is Silent Step: ❌
└─ Auto Hide After Click: ✅

Étape 3 : Attente du spawn (silencieux)
├─ Scene Name: ARCatchScene
├─ Is Silent Step: ✅
└─ Wait For Infocube Spawn: ✅

Étape 4 : Instructions de capture
├─ Scene Name: ARCatchScene
├─ Text: "Un Infomon est apparu ! Appuie sur le cube pour le capturer"
├─ Object To Highlight: Infocube
├─ Highlight Type: WorldGlow
└─ Auto Hide After Click: ✅

Étape 5 : Capture (silencieux)
├─ Scene Name: ARCatchScene
├─ Is Silent Step: ✅
├─ Wait For Capture: ✅
├─ Object To Highlight: Infocube
└─ Highlight Type: WorldGlow

Étape 6 : Fiche de détails
├─ Scene Name: MenuScene
├─ Panel Name: InfodexPanel
├─ Text: "Bravo ! Voici la fiche de ton Infomon capturé"
├─ Deactivate Other Panels: ✅
└─ Panels To Deactivate: RecherchePanel
</code></pre>
<hr>
<h2>🔧 Personnalisation</h2>
<h3>Couleurs et animations du highlight</h3>
<p>Dans l'Inspector du <code>PersistentTutorialManager</code> :</p>
<pre><code>Highlight Settings
├─ Highlight Color: Couleur du highlight (défaut: jaune transparent)
├─ Pulse Speed: Vitesse de pulsation (2.0)
└─ Pulse Amount: Intensité de pulsation (0.2)
</code></pre>
<hr>
<h2>🐛 Débogage</h2>
<h3>Réinitialiser le tutoriel</h3>
<p>Pour recommencer le tutoriel depuis le début :</p>
<pre><code class="language-csharp">// Via code
PersistentTutorialManager.Instance.ResetTutorial();
SceneManager.LoadScene(SceneManager.GetActiveScene().name);
</code></pre>
<p>Ou manuellement :</p>
<ul>
<li>Unity Editor : <strong>Edit → Clear All PlayerPrefs</strong></li>
</ul>
<h3>Logs de débogage</h3>
<p>Le système affiche des logs détaillés :</p>
<ul>
<li>🔄 Chargement de scène</li>
<li>📍 Recherche d'étapes</li>
<li>📋 Affichage d'étapes</li>
<li>✨ Application de highlights</li>
<li>🧹 Nettoyage des panels</li>
<li>✅ Événements (capture, spawn)</li>
</ul>
<h3>Problèmes courants</h3>
<p><strong>Le texte ne s'affiche pas</strong></p>
<ul>
<li>Vérifier que les tags <code>TutoText</code>, <code>TutoNext</code>, <code>TutoPanel</code> sont assignés</li>
<li>Les éléments doivent être dans la même scène que l'étape</li>
</ul>
<p><strong>Le highlight ne fonctionne pas</strong></p>
<ul>
<li>Vérifier le nom exact du GameObject (sensible à la casse)</li>
<li>Pour les objets 3D, vérifier qu'ils ont un MeshFilter</li>
<li>Pour les objets UI, vérifier qu'ils ont un Canvas parent</li>
</ul>
<p><strong>Le tutoriel redémarre après la fin</strong></p>
<ul>
<li>Vérifier que <code>EndTutorial()</code> appelle bien <code>HideAllTutorialPanels()</code></li>
<li>Vérifier que <code>tutorialCompleted</code> est bien sauvegardé dans PlayerPrefs</li>
</ul>
<hr>
<h2>📊 Architecture technique</h2>
<h3>Composants principaux</h3>
<pre><code>PersistentTutorialManager
├─ Singleton persistant (DontDestroyOnLoad)
├─ Gestion des étapes
├─ Système de highlights
├─ Sauvegarde de progression
└─ Détection d'événements

TutorialStep (Classe)
├─ Configuration de scène
├─ Paramètres d'affichage
├─ Options d'attente
└─ Configuration du highlight

HighlightType (Enum)
├─ UIOverlay
├─ WorldGlow
└─ Arrow
</code></pre>
<h3>Flux d'exécution</h3>
<pre><code>1. Awake() → Vérification singleton + chargement progression
2. OnSceneLoaded() → Recherche de l'étape correspondante
3. FindUIElements() → Recherche des éléments UI par tag
4. DisplayStep() → Affichage texte + highlight
5. NextStep() → Passage à l'étape suivante
6. EndTutorial() → Sauvegarde fin + nettoyage
</code></pre>
<hr>
<h2>📜 API Publique</h2>
<h3>Méthodes principales</h3>
<pre><code class="language-csharp">// Accès au singleton
PersistentTutorialManager.Instance

// Événements
.OnInfomonCaptured()          // Infomon capturé
.OnInfocubeSpawned()          // Infocube apparu
.ForceNextStepExternally()    // Forcer étape suivante
.SetNextPanelToOpen(string)   // Définir panel à ouvrir
.ResetTutorial()              // Réinitialiser (debug)
</code></pre>
<h3>PlayerPrefs utilisés</h3>
<pre><code>TutorialStep          // Index de l'étape actuelle
TutorialCompleted     // 1 si terminé, 0 sinon
NextPanelToOpen       // Panel à ouvrir (temporaire)
</code></pre>
<hr>
<h2>🎓 Bonnes pratiques</h2>
<h3>✅ À faire</h3>
<ul>
<li>Tester chaque étape individuellement</li>
<li>Nommer les GameObjects de manière explicite</li>
<li>Utiliser des étapes silencieuses pour les interactions libres</li>
<li>Ajouter des highlights pour guider visuellement</li>
<li>Sauvegarder la progression après chaque étape importante</li>
</ul>
<h3>❌ À éviter</h3>
<ul>
<li>Mettre le TutorialManager en enfant d'un Canvas</li>
<li>Utiliser des noms de GameObject génériques ("Panel", "Button")</li>
<li>Oublier les tags sur les éléments UI</li>
<li>Créer des étapes trop longues sans highlights</li>
<li>Modifier manuellement les PlayerPrefs en production</li>
</ul>
<hr>
<h2>🤝 Contribution</h2>
<p>Pour ajouter de nouvelles fonctionnalités :</p>
<ol>
<li>Créer une branche <code>feature/nom-fonctionnalite</code></li>
<li>Modifier <code>PersistentTutorialManager.cs</code></li>
<li>Tester avec plusieurs scènes</li>
<li>Mettre à jour cette documentation</li>
<li>Créer une Pull Request</li>
</ol>
<hr>
<h2>📄 Licence</h2>
<p>[Votre licence ici]</p>
<hr>
<h2>👥 Crédits</h2>
<p>Développé pour le projet [Nom du projet]
Système de tutoriel par [Votre nom]</p></body></html><!--EndFragment-->
</body>
</html>