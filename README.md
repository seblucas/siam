# Siam

Application de jeu Siam en Vue 3 et TypeScript, jouable à deux en local ou contre un bot sans connexion.

## Lancer le jeu

```sh
npm install
npm run dev
```

Le serveur Vite affiche l’adresse locale à ouvrir dans le navigateur.

## Vérification

```sh
npm test
npm run build
```

## Compatibilité TypeScript et Vue

Avec `vue-tsc` 3.x, conservez TypeScript 6.x : le contrôle de types échoue avec TypeScript 7.1.2 et `vue-tsc` 3.4.5 (`ERR_PACKAGE_PATH_NOT_EXPORTED`). Le rapport upstream [vuejs/language-tools#6124](https://github.com/vuejs/language-tools/issues/6124) a été fermé comme doublon avec renvoi vers [vuejs/language-tools#5381](https://github.com/vuejs/language-tools/issues/5381). La piste actuelle pour TypeScript 7 est Vue Language Tools v4 avec `@vue/content-mapper`, suivie dans la [PR vuejs/language-tools#6170](https://github.com/vuejs/language-tools/pull/6170) ; cette version est encore en alpha et implique une migration, ce n’est pas une mise à jour directe de `vue-tsc`.

## CI et releases GitHub

GitHub Actions exécute les tests et le build (qui inclut la vérification TypeScript) à chaque push et pull request. Pour publier une release, poussez un tag Git ; après réussite des vérifications, le workflow crée une GitHub Release avec `siam-build.zip`, qui contient le contenu du dossier `dist` et un `version.txt` avec le nom du tag. L’application affiche cette version près du titre ; sans fichier de version, elle affiche `dev`.

```sh
git tag v1.0.0
git push origin v1.0.0
```

## Règles intégrées

- Plateau de 5 × 5, trois rochers au centre, cinq animaux par joueur ; les Éléphants commencent.
- À son tour, un joueur effectue une action : faire entrer un animal depuis le bord, avancer d’une case orthogonale, orienter un animal sur place, récupérer un animal situé sur le bord, ou avancer en poussant une chaîne de pièces.
- Une entrée sur une case de bord occupée pousse vers l’intérieur ; depuis un coin, le joueur choisit l’un des deux côtés intérieurs.
- L’orientation est libre pendant un déplacement simple. Une poussée n’est possible que vers l’avant de l’animal qui l’initie ; aucun animal ne change d’orientation pendant celle-ci.
- Les animaux alignés dans le sens de la poussée fournissent la force ; les animaux orientés à l’opposé l’annulent. Les animaux non opposés peuvent être poussés. Chaque rocher exige une force nette d’au moins un animal. Les animaux éjectés sont remis en réserve.
- Si un rocher quitte le plateau, la partie s’arrête. Le vainqueur est le joueur dont l’animal le plus proche du rocher éjecté est orienté dans le sens de la poussée.
- Variantes facultatives : cases marquées interdites lors des deux premiers tours de chaque joueur ; une seule récupération d’animal par joueur.
- Mode contre le bot : choisissez votre camp et l’un des trois niveaux. Le bot facile privilégie les coups prometteurs avec une part d’aléatoire ; le niveau moyen anticipe la réponse adverse ; le niveau difficile explore les poussées et réponses possibles sur six demi-coups. Il donne priorité aux victoires immédiates et à leur défense, évite les coups qui offrent immédiatement la victoire à l’adversaire, repère certaines attaques préparatoires qui rendraient la victoire inévitable au coup suivant et privilégie alors les coups qui réduisent ces menaces. Il peut aussi occuper préventivement une case de bord pour bloquer une poussée gagnante, tout en vérifiant que cette défense ne puisse pas être balayée à son tour. Chaque coup du bot est accompagné d’une explication stratégique.

Le générateur d’actions légales et le bot sont définis dans `src/game.ts` et `src/ai.ts`. Le bot réutilise le moteur de règles de la partie pour appliquer et valider chaque coup.

L’export JSON de la partie contient, pour chaque coup, `thinkingTimeMs` en millisecondes et les totaux par joueur dans `timing.totals`. Le temps humain est mesuré entre le début de son tour et le coup légal joué ; le temps du bot mesure uniquement le calcul de décision, hors délai d’animation.

La référence des règles est `docs/siam.pdf`.

## Licence

Ce projet est distribué sous licence GNU General Public License, version 2 uniquement (GPL-2.0-only). Voir [LICENSE](LICENSE).
