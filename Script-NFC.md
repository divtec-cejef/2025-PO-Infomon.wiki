
## Fonctionnalités

Lecture de tags NFC NDEF
Gestion automatique du cycle de vie NFC
Nettoyage forcé lors des transitions de scène
Réinitialisation automatique après échec
Gestion des états d'application (pause/reprise)

Configuration
Composants requis
<pre><code>GameObject NFC Reader
├─ PokemonNFCReaderUI (Script)
└─ UI Text (TextMeshProUGUI)</pre></code>

## Paramètre
Paramètre | Description
-- | --
uiText| Texte d'état de la lecture

### Installation

Créer un GameObject avec le script PokemonNFCReaderUI
Assigner le TextMeshProUGUI pour l'affichage
Le script s'initialise automatiquement au démarrage

Validation de tag
Le système valide les tags contenant le texte "Backpack". Modifier dans OnNDEFReadFinished :
<pre><code>if (!string.IsNullOrEmpty(payload) && payload.Contains("Backpack"))
{
    validTagFound = true;
    ShowOk();
    break;
}</pre></code>

### Scène de destination
Changer la scène chargée après validation :
<pre><code>SceneManager.LoadScene("ARCatchScene");</code></pre>
### Scènes avec réinitialisation NFC
Modifier la liste des scènes déclenchant la réinitialisation :
<pre><code>if (scene.name == "Recherche" || scene.name == "MainMenu" || scene.name == "NFCScene")
```

## États du système

| État | Description |
|------|-------------|
| `isReading` | Lecture NFC active |
| `sceneTransitionInProgress` | Transition de scène en cours |
| `nfcInitializedThisSession` | NFC initialisé dans la session |

## Cycle de vie
```
Start → InitializeNFC → Lecture active
  ↓
Scan réussi → ForceCleanupNFC → LoadScene
  ↓
OnSceneLoaded → InitializeNFC → Lecture active</code></pre>

## Messages UI 
Message | Situation
-- | --
"Scan NFC Tag..."| En attente de scan
"Scan failed, try again..." | Échec de lecture
"Invalid tag, try again..." | Tag non valide
"OK ✅ Loading..." | Tag valide, chargement

## Méthodes publiques
<pre><code>public void ManualResetNFC()
```

Réinitialise manuellement le système NFC.

## Débogage

Les logs utilisent des emojis pour identifier rapidement l'état :

- 🔵 OnEnable
- 🟠 OnDisable
- 🔴 OnDestroy
- 🟡 Pause/Resume
- 🟢 Initialisation
- ✅ Succès
- ❌ Erreur
- 📱 Lecture NFC
- 📄 Texte lu
- 🔄 Reset/Retour

## Gestion des erreurs

Le système gère automatiquement :
- Fermeture du dialogue NFC Android
- Nettoyage lors des pauses d'application
- Réinitialisation après échec
- Prévention des lectures multiples simultanées

---
</code></pre>
