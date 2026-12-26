# Blood Strike 3D — Version Web jouable

FPS 3D temps réel dans le navigateur (Three.js), construit avec les assets du projet Blood Strike :

- **Map** : ville complète « sol généré » (GLB 22 Mo) — déplacement libre sur ~1 km²
- **Physique maison** : gravité, saut, sprint, collisions AABB sur 456 boîtes bâtiments (on ne traverse plus les murs ; on peut monter sur les toits bas)
- **Armes FPS** : fusil d'assaut (auto), pistolet, sniper (visée scope) — recul, dispersion, rechargement, traceurs, impacts, sons synthétisés
- **5 bots ennemis** : spawnent près de toi et viennent te chercher, patrouilles, combat (approche + strafes), tirs avec ligne de vue, animations (course/tir/mort), étiquettes de vie, réapparition après 6 s
- **HUD** : vie, munitions, minimap temps réel, compteur d'éliminations, indication de tir touché

## Personnage
Au démarrage, choisis parmi les **37 personnages** du projet (grille de vignettes + aperçu 3D tournant).
Tu incarnes le personnage choisi : **vue 3e personne** par défaut (touche **V** / bouton VUE pour basculer en 1re personne).

## Contrôles
- **PC** : ZQSD/flèches marcher · Espace sauter · Maj courir · Souris regarder · Clic tirer · Clic droit viser · R recharger · 1/2/3 ou molette : armes · V : vue 1re/3e personne
- **Mobile (horizontal obligatoire)** : joystick analogique gauche (à fond = sprint), glisser à droite pour regarder, boutons TIRER / SAUT / VISER / ARME / VUE. En portrait, le jeu demande de tourner le téléphone.

## Déploiement (Vercel)
Projet statique. Le build copie `index.html`, `assets/` et `js/` dans `dist/` (voir `vercel.json`).

## Structure
- `index.html` — le jeu complet (moteur, physique, IA, HUD)
- `assets/carte.glb` — la map ville
- `assets/persos/` — les 37 personnages jouables (copies web **corrigées** : IBM transposées + échelle d'animation recalée, bugs d'export RigForge) + `assets/thumbs/` leurs vignettes
- `assets/bot_assaut.glb` — modèle animé des bots (chargé 5×)
- `assets/arme_*.glb` — les 3 armes en vue FPS
- `js/` — Three.js + GLTFLoader (vendoring local, aucun CDN requis)
