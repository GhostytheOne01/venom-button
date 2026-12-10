# Venom Button

Version personnelle du projet **Venom Button** : un bouton noir visqueux interactif dont les tentacules suivent et agrippent visuellement le curseur.

## Démo

Après activation de GitHub Pages, le site sera disponible ici :

https://ghostytheone01.github.io/venom-button/

## Utilisation

- Ouvrir le site dans un navigateur récent (Chrome, Edge, Safari ou Firefox).
- Approcher puis déplacer le curseur autour du bouton pour déclencher les filaments.
- Cliquer sur **Tune (T)** ou appuyer sur **T** pour régler les effets.
- Déposer ou coller un SVG sur la page pour remplacer le libellé.
- Ajouter `?scale=2` à l'URL pour un rendu plus grand.

Le projet est autonome : pas de dépendances npm, pas de compilation et pas de serveur backend. Il utilise WebGL2 et prévoit un bouton CSS de secours si WebGL2 n'est pas disponible.

## Publication

Dans GitHub : **Settings → Pages → Build and deployment → Source → GitHub Actions**. Le workflow du dépôt publiera ensuite automatiquement le site à chaque push sur `main`.

## Crédits et licences

Ce dépôt est une adaptation hébergée personnellement du projet original [exteestudio/venom-button](https://github.com/exteestudio/venom-button), © 2026 exteestudio, distribué sous licence MIT (voir [LICENSE](LICENSE)).

La police Geist intégrée est distribuée sous SIL Open Font License 1.1 (voir [fonts/Geist-OFL.txt](fonts/Geist-OFL.txt)). Les crédits des ressources graphiques originales sont conservés dans le code source.
