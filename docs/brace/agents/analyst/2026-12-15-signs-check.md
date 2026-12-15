# Vérification des signes et de la licence Fontshare : BRACE (2026-12-15)
Demandé par : brand (Julie), réunion de création du 2026-12-16. Profondeur : quick. Rapport interne.

Contrôle de première intention, pas un avis juridique : avant tout dépôt de marque, un professionnel (INPI, EUIPO, TMview) doit faire la recherche d'antériorité.

## Résumé
- Limite de la méthode : la recherche web est textuelle, je ne peux pas faire de recherche par image. "Non trouvé" veut dire "aucun résultat texte", pas "aucune ressemblance".
- Serein (équerre) : aucune marque d'outil de développement ou d'IA trouvée avec ce signe. Risque de lecture : icône générique d'équerre / "angle droit" ou de support.
- Franc (page à coin coupé) : lit comme une icône de fichier générique. C'est le risque le plus fort des trois. La plus proche : l'icône Google Docs (feuille à coin plié).
- Nu (carré moins un quart) : aucune marque de l'espace trouvée. Le motif "carré avec un coin retiré" existe dans les logos généralistes (un article le cite pour Microsoft, à nuancer).
- Licence : héberger Cabinet Grotesk / Switzer dans le dépôt GitHub public est interdit par la licence ITF FFL 2.0. Usage dans un logo : permis. Auto-hébergement sur votre propre site : permis.

## 1. Signes

| Signe | Marque ou icône la plus proche | Proximité | Source | Vérifié |
|---|---|---|---|---|
| Serein, équerre / L | Icônes génériques d'équerre (règle en L) et de support d'étagère, en bibliothèques d'icônes. Aucune marque de logiciel trouvée. | Générique, pas une marque. Proche d'un pictogramme d'outil de dessin. | [architect square ruler icon](https://getillustrations.com/single-icon/architect-square-ruler-icon), [Shelf bracket](https://www.Wikipedia.org/wiki/Shelf_bracket) | 2026-12-15 |
| Franc, page à coin coupé | Icône Google Docs : feuille à coin plié (la version 2020 ne garde que le pictogramme). Et les icônes de fichier d'usage courant (bibliothèque Lucide, par exemple `file-code-corner`). | Forte comme lecture "fichier/document". Le coin coupé à 45° plein est plus simple que le pli de Google Docs, mais l'association est immédiate, surtout en bleu. Google Docs est bleu : le cobalt rapproche encore. | [Google Docs logo (Wikipedia)](https://www.Wikipedia.org/wiki/File:Google_Docs_2020_Logo.svg), [Lucide file-code-corner](https://lucide.dev/icons/file-code-corner) | 2026-12-15 |
| Nu, carré moins un quart | Aucune marque de l'espace trouvée. Un article de logos carrés cite des marques à base de carrés (dont Microsoft, Square, LinkedIn, Instagram) et un "carré avec un coin manquant" : je n'ai pas pu confirmer quelle marque c'est. | Non établie. Pas de marque d'outil dev ou IA trouvée. | [27 Square Logos Explained](https://www.ebaqdesign.com/blog/square-logos) | 2026-12-15 |

Confiance faible sur les trois : les recherches (équerre, carré à quart manquant, coin coupé, plus Claude Code / Antigravity) n'ont renvoyé que des bibliothèques d'icônes et des guides génériques. Je n'ai pas ouvert les marques des voisins (Claude Code, ECC, claude-mem, Kilo, Taskmaster, BMAD, Antigravity) pour comparer leur signe, faute de recherche par image.

## 2. Licence Cabinet Grotesk et Switzer

Les deux polices sont "By Indian Type Foundry" sur [Fontshare](https://www.fontshare.com/) : elles sont donc sous la **ITF Free Font License (FFL), version 2.0, 17 août 2026**, "Closed Source" (pas l'OFL). Texte lu le 2026-12-15 : [fontshare.com/licenses/itf-ffl](https://www.fontshare.com/licenses/itf-ffl).

Permis :
- "You may use the Font Software in any media, including Print, Websites, Mobile or Desktop Applications [...] at any scale and in any location worldwide." (usage commercial inclus, "free of charge")
- "You may self-host the Font Software on your own servers or infrastructure for use on your own websites and applications, including through standard webfont technologies such as CSS @font-face."
- "You may use the Font Software to create logos, wordmarks [...]. Logos and wordmarks created using the Font Software may be registered as trademarks."
- La définition de "Derivative Work" exclut les logos : "does not include any logo, document, graphic, image, website, application or other creative work created through the normal use of the Font Software".

Interdit :
- "The Font Software may not [...] be distributed, duplicated, loaned, resold, sublicensed, transferred, donated, given away or otherwise made available to any other person or entity, whether for free or for a fee. This includes distributing the Font Software through [...] repository, download service, application or platform, or by email, removable media, publicly accessible servers [...]."
- "Any third party wishing to use the Font Software must obtain their own copy directly from Fontshare."
- Modification interdite, y compris "subsetting, format conversion" et le renommage (section 02 et définition de Derivative Work).
- Rendre la police disponible à des tiers "through any website, application, online service [...]" comme police sélectionnable.

Conséquences pour BRACE :
1. Un dépôt GitHub public contenant les fichiers de police (même en woff2) : **non permis**. C'est de la redistribution via "repository" et "publicly accessible servers". La phrase du dépôt qui dit "héberger avec la marque" ne tient pas pour Franc, contrairement aux polices OFL des deux autres routes.
2. Auto-hébergement sur un site que le projet possède (site, page de présentation) : permis. Le plugin ou le README ne doivent pas embarquer les fichiers : un utilisateur qui clone le dépôt les recevrait.
3. Logo avec Cabinet Grotesk 800 : permis. Le mot "brace" doit être livré en tracé vectoriel (SVG avec courbes), c'est l'usage prévu des logos. Pas de sous-ensemble de la police (interdit).
4. Les documents générés par le plugin chez l'utilisateur (HTML rendu, présentations) : ne pas y mettre la police, sinon c'est la mettre à disposition de tiers. Prévoir une pile de repli système, ou charger depuis l'API Fontshare (optionnelle, mais sans garantie de disponibilité : section 06).
5. Pour contourner : l'ITF propose une licence sur mesure ("they may contact Indian Type Foundry to discuss a separate custom license"), non testée. Ou repli OFL déjà prévu (Familjen Grotesk + Hanken Grotesk).

## Ajouté hors brief
- Franc : la lecture "fichier" est aggravée par le bleu (Google Docs). Un test côte à côte à 16 px avec l'icône Docs est utile.
- Franc : la licence rend la route plus coûteuse à tenir que les deux autres (polices OFL, hébergeables dans le dépôt).

## Espaces ouverts
- Aucune marque de l'espace (outils dev, IA) trouvée avec une équerre ou un carré à quart manquant : les deux signes semblent libres, sous réserve d'une recherche par image.

## Non vérifié
- Aucune recherche par image (Google Lens, TinEye) ni recherche figurative dans TMview ou l'INPI : à faire par une personne avec les signes dessinés, après le choix.
- Les signes des voisins (Claude Code, ECC, claude-mem, Kilo, Taskmaster, BMAD, Antigravity) n'ont pas été comparés visuellement.
- Quelle marque exacte l'article de logos carrés a en tête pour le "carré avec un coin manquant".
- Les polices Switzer et Cabinet Grotesk sont sous FFL d'après leur mention "By Indian Type Foundry" et la page de licence : je n'ai pas ouvert la page de chaque famille pour confirmer la licence affichée.
- Avis juridique : non, contrôle de première intention.
