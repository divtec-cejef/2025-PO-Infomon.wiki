# Système de Scroll avec Indicateurs

## ScrollArrowIndicatorTMP

### Fonctionnalités

- Indicateurs de flèches haut/bas
- Fade in/out automatique selon position
- Gestion des seuils de tolérance
- Masquage si contenu trop court

### Configuration
```
ScrollRect GameObject
├─ Viewport
│   └─ Content
└─ ScrollArrowIndicatorTMP (Script)
```

### Paramètres

| Paramètre | Type | Description |
|-----------|------|-------------|
| `scrollRect` | ScrollRect | ScrollRect à surveiller |
| `arrowUp` | TMP_Text | Texte flèche haut |
| `arrowDown` | TMP_Text | Texte flèche bas |
| `fadeDuration` | float | Durée du fade (0.3f) |
| `visibleAlpha` | float | Alpha visible (1f) |
| `hiddenAlpha` | float | Alpha caché (0f) |
| `topThreshold` | float | Seuil haut (0.05f) |
| `bottomThreshold` | float | Seuil bas (0.05f) |

### Comportement
```
Position en haut → Flèche bas visible, haut cachée
Position au milieu → Les deux flèches visibles
Position en bas → Flèche haut visible, bas cachée
Contenu court → Toutes les flèches cachées

## Personnalisation
Ajuster les seuils pour changer la sensibilité : 
<pre><code>topThreshold = 0.05f;     // 5% en haut
bottomThreshold = 0.05f;  // 5% en bas
```

## ScrollButton

### Fonctionnalités

- Scroll programmé par bouton
- Direction configurable
- Vitesse ajustable
- Clamp automatique

### Configuration
```
Button GameObject
├─ ScrollButton (Script)
└─ Button Component
    └─ OnClick → ScrollButton.OnClickScroll
```

### Paramètres

| Paramètre | Type | Description |
|-----------|------|-------------|
| `scrollRect` | ScrollRect | ScrollRect à contrôler |
| `scrollSpeed` | float | Vitesse de scroll (0.2f) |
| `scrollUp` | bool | Direction (true = haut) |

### Utilisation

Créer deux boutons pour haut et bas :
```
Bouton Haut
├─ scrollUp = true
└─ scrollSpeed = 0.2f

Bouton Bas
├─ scrollUp = false
└─ scrollSpeed = 0.2f</code></pre>