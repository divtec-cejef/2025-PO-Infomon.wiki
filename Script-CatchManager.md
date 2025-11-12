<html><body>
<!--StartFragment--><h1>Système de Capture (CatchManager.cs)</h1><p></p><p></p><h2>Fonctionnalités</h2><p></p><ul><li><p><b>Logique de Capture</b> : Gère le déroulement de la tentative de capture d'un Infomon après contact avec l'Infocube.</p></li><li><p><b>Taux de Succès Configurable</b> : Permet de définir un taux de capture (<code>CATCH_RATE</code>) en pourcentage.</p></li><li><p><b>Animations d'Encapsulation</b> : Gère la mise à l'échelle de l'Infomon et le feedback visuel (clignotement de l'Infocube, particules).</p></li><li><p><b>Sauvegarde de la Progression</b> : Met à jour le compteur de captures et enregistre l'Infomon capturé de manière persistante.</p></li><li><p><b>Gestion de Scène</b> : Charge automatiquement la scène "Recherche" après une capture réussie pour l'affichage de la fiche.</p></li></ul><p></p><h2>Configuration (Inspector)</h2><p></p><div class="horizontal-scroll-wrapper"><div class="table-block-component"><response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!---->
Champ | Description
-- | --
Catch Button | Bouton UI de l'interface de capture (interactivité gérée par le script).
Catch Text | Élément TextMeshPro affichant le nombre total de captures réussies.
State Text | Élément TextMeshPro affichant le statut de la capture ("Tentative...", "Il s'est echappe!").
Success Material | Matériau à appliquer au système de particules en cas de capture réussie.
CATCH_RATE | Taux de chance de succès par tentative de capture (0-100%).
AR Session/XR Origin | Références aux objets racines AR pour activation/désactivation lors du changement de scène.

</div><div _ngcontent-ng-c2605221339="" hide-from-message-actions="" class="table-footer hide-from-message-actions ng-star-inserted"></div></div></table-block></response-element></div></div><!--EndFragment-->
</body>
</html>