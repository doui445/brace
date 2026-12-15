# Files: BRACE, trois pistes (2026-12-15)
Asked by: brand (Julie), réunion de création 3, présentation du 2026-12-16 18:00.

Racine des fichiers (hors git) : `/Users/manu/Documents/Code/brace/brand/sources/routes-2026-12-15/`. Chaque piste a le même jeu de fichiers, pour comparer à armes égales. Tout le texte des SVG est converti en contours (aucune police à héberger, aucun lien externe, aucun script). Aucune image générée.

## Made
Pour chaque `<route>` parmi `serein/`, `franc/`, `nu/` :
- `logo-lockup.svg` (copie `logo.svg`) : signe + mot « brace » en minuscules (comme dans les pistes d'Olivier), couleur. Serein : signe Pin, mot Encre. Franc : tuile cobalt + page blanche, mot Encre nuit. Nu : tout Encre.
- `logo-lockup-preview.png` : le lockup sur le fond de la piste, pour le deck.
- `logo-1color.svg` : une couleur (encre de la piste), sans tuile.
- `logo-terminal-dark.svg` : sur fond sombre de terminal (Serein `#0F1318`, Franc `#0B1020`, Nu `#0C0C0C`), signe et mot clairs selon la règle sombre de chaque piste (Franc : mot blanc cassé, signe périwinkle).
- `symbol.svg` (signe seul, couleur), `symbol-tile.svg` (tuile d'avatar, rayon 22 %), `favicon.svg` (tuile + signe, une seule forme + une tuile).
- `test-16-32.png` : le signe à 16, 32 et 48 px réels, puis 16 et 32 px agrandis (pixels non lissés), sur onglet clair et sombre, en signe nu, 1 couleur et tuile. Pour Franc : en plus, côte à côte avec une icône de fichier bleue (type Docs) et une icône de fichier au trait gris.
- `palette.svg` : planche des couleurs (nom, hex, rôle, part 60/30/10, contraste calculé WCAG), clair et sombre.
- `mood-1-champs.svg` : champs de couleur aux proportions de la piste, avec accroche et phrase d'appui.
- `mood-2-caracteres.svg` : spécimen (mot, accroche, description, phrase d'appui, chemin de fichier en police de code).
- `mood-3-motif.svg` : motif tiré du signe (Serein : équerres grises, une seule Pin ; Franc : pages à coin coupé en bleu tonal, une seule blanche ; Nu : carrés à quart manquant avec pointillé, un seul carré complet).
- `readme-banner.svg` (Serein et Nu aussi `readme-banner-dark.svg`) : l'en-tête de README, image à poser en tête (GitHub n'applique pas de polices sur du Markdown : la typographie de la marque ne passe que par cette image). Franc : coin haut droit coupé (élément graphique de la piste), même bannière cobalt en clair et sombre.
- `context-github.html` / `.png` et `context-github-dark.html` / `.png` : la page d'accueil GitHub du dépôt habillée dans la piste (avatar = tuile, bannière, description et phrase d'appui de VOICE.md telles quelles, « Quick start » réel). Le reste de l'interface est celui de GitHub (sa propre pile de polices système), non dessiné par nous.

Hébergement de polices : aucun nécessaire (tout est en contours). Polices utilisées pour dessiner : Schibsted Grotesk, Hanken Grotesk, Geist Mono (Serein) ; Familjen Grotesk, Hanken Grotesk, JetBrains Mono (Franc) ; Archivo (largeur 118 pour titres et mot, 100 pour le texte) et Spline Sans Mono (Nu). Toutes OFL (licences vérifiées dans le dépôt google/fonts pour Schibsted, Hanken, Archivo).

**Franc est montrée dans sa paire de repli OFL** (Familjen Grotesk 700 + Hanken Grotesk), sur consigne de l'analyste : la licence Fontshare (ITF FFL) interdit la redistribution par dépôt public et la conversion de format ; Cabinet Grotesk et Switzer ne sont ni hébergés, ni convertis, ni utilisés. Écarts à noter : Familjen s'arrête à la graisse 700 (Olivier visait 800), son dessin est un peu plus étroit et moins « massif » que Cabinet. Le mot de Franc est donc un peu moins direct que prévu ; à juger sur le deck.

Écart à signaler : les pistes d'Olivier écrivent le mot en minuscules (« brace »), la demande écrit « BRACE ». J'ai suivi les pistes ; passer en capitales est un changement de lettrage de deux minutes, à décider.

## Les trois risques de lecture, à 16 px
Verdict de lecture sur `test-16-32.png` (je l'ai regardé pixel par pixel).
- **Serein, équerre** : le risque nommé (lue comme « partage / retour ») ne se vérifie pas : à 16 px on voit un triangle plein avec un trou triangulaire, trois pans de 2 à 3 px, net sur clair et sur sombre. Le vrai risque est ailleurs : elle se lit « équerre de dessin / triangle », pas « équerre d'étagère » ; le mur et la tablette ne se distinguent pas de la jambe de force. Une première variante (jambe de force qui s'arrête à mi-mur, pour faire plus « support ») se lisait comme un **P** : abandonnée. Verdict : tient à 16 px, sens « étagère » faible sans le mot ; elle repose sur la couleur et le nom. Le trou fait 6 px à 16 px, c'est le minimum : ne pas descendre sous 16 px.
- **Franc, page à coin coupé** : le risque est **confirmé**. Nu, à 16 px, c'est un carré à coin biseauté de 4 px : on y lit une page ou un fichier, immédiatement. Côte à côte avec l'icône de fichier générique, la différence (aplat sans pli ni lignes, carré presque plein) tient à 32 et 48 px, mais pas à 16 px dans une liste d'onglets où le cerveau lit « document ». Il est plus proche d'un fichier générique que de l'icône Docs (celle-ci a un pli et des lignes), mais la parenté est réelle (voir aussi la vérification d'antériorité de l'analyste). Dans la tuile cobalt, le signe est réduit à 78 % (page blanche) : il se lit comme une icône « document » sur fond d'app. Plus petite correction proposée : agrandir la coupe (de 25 % à 35 % du côté) et la rendre asymétrique (coin plus long côté haut que côté droit), pour sortir du gabarit « pli de feuille » ; ou, si le client veut garder le sens « page », assumer la parenté. À trancher en réunion ; je n'ai pas changé la route.
- **Nu, carré à quart manquant** : à 16 px l'encoche de 6 px est nette, la masse tient sur clair, sombre et en tuile. Lecture : un « L » épais / une marche, générique (proche des pictogrammes de mise en page ou d'une pièce de Tetris). Le sens « une part est à toi » ne se lit pas sans l'expliquer ; dans le grand (bannière, motif) le pointillé du quart manquant porte l'idée, mais il ne passe pas à 16 px. Verdict : lisible, robuste, mais le moins spécifique des trois ; la reconnaissance repose sur l'exécution typographique.

Récapitulatif : lisibilité à 16 px, Franc > Nu > Serein (Serein reste correct) ; spécificité du sens, Serein et Franc faibles chacun à sa façon (triangle / fichier), Nu générique.

## Checks
- `check_visual.py brand <route>` pour chacune des trois pistes : sortie vide, code 0 (aucun problème). Le favicon est sans texte, sans `<style>`, tuile + signe.
- `impeccable detect` (launcher installé) sur les six pages `context-github*.html` : 0 problème, code 0 (une première passe avait relevé un contraste d'étiquette en mode sombre et une couleur non héritée ; corrigés). Il ne lit pas les SVG (« rules that need a parsed page did not run » sur les SVG) : pour les bannières et planches, relecture à la main sur la craft-floor d'impeccable : pas de crème, pas de kicker, pas de numéros de section, pas de texte dégradé, pas de barre latérale, pas de néon, pas de police par défaut des IA, mono seulement pour du chemin de fichier. Réserves : le fond de page de la maquette et l'interface GitHub sont ceux de GitHub, hors de notre dessin ; le filet gris de Serein (palette, séparateur à gauche du mood-1) reste un séparateur, pas du texte.
- Contrastes recalculés (WCAG) : tous les chiffres d'Olivier se confirment (Serein : Encre 16,6 ; Ardoise 7,0 ; Pin 6,0 / 6,5 ; Ambre 5,8 ; Filet 1,5 (décor seulement) ; sombre 15,7 / 7,4 ; Pin sur sombre 2,9 ; Pin vif 8,8. Franc : blanc sur cobalt 7,6 ; bleu pâle sur cobalt 5,9 ; sombre 17,6 ; périwinkle 7,9 ; cobalt sur nuit 2,5. Nu : 18,9 ; Gris 5,3 / 4,85 ; lien 6,4 ; sombre 17,5 / 7,0 ; lien sombre 9,4).
- Dans les planches, les textes des bannières ne sont pas tous au gabarit « large » : la phrase d'appui des bannières fait 30 px sur 1600 (soit ~17 px affichée à 888 px de large, lisible mais petite).

## For the client
Aucune étape dans leur outil : tout est en code. Décisions pour la réunion : (1) mot en minuscules ou capitales ; (2) Franc : corriger la coupe ou assumer la parenté avec l'icône de fichier ; (3) accepter la paire de repli OFL pour Franc.
