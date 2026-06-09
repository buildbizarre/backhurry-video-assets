# BackHurry — Décomposition des visuels (FR)

Assets individuels animables pour les 5 visuels français (cover, describe-ai-builds,
fields-formulas, rest-api-everywhere, simple-pricing).

## Repère
- Canvas commun : **1280 × 800 px**, origine en haut-gauche.
- Toutes les bounding box (`bbox.x/y/w/h`) des manifestes sont dans ce repère.
- Les PNG sont exportés en **×3** (`png_px`). Pour placer un PNG : `position = bbox.x*3, bbox.y*3`.

## Contenu
- `tokens.json` — couleurs (hex), dégradés de fond (angle + stops), polices, échelle typo, rayons, ombres, espacement.
- `manifest_global.json` — index de tous les éléments (108).
- `manifest_scene1..5.json` — un manifeste par scène.
- `fiche-technique.html` — catalogue visuel lisible (ouvrir dans un navigateur).
- `scene{n}__{element}.png` — PNG transparents ×3, détourés au plus juste.
- `svg/` — versions vectorielles : textes (titres, sous-titres, prix, labels…),
  `logo-gem.svg`, `decor-polygon-{dark,light}.svg`, `background-{dark,light}.svg`,
  `formula-diagram.svg`, et icônes (`icon-spark`, `icon-check`, `icon-magic-link`, `icon-mac-dots`).

## Champs d'un élément (manifeste)
`id`, `scene`, `name`, `type` (text / shape+text / container / image / vector),
`tag`, `bbox {x,y,w,h}`, `z` (ordre d'empilement), `png`, `png_px {w,h,scale}`,
`svg` (si vectoriel), `text` (contenu exact), `style {color, fontFamily, fontSize,
fontWeight, lineHeight, letterSpacing, borderRadius, background, boxShadow, opacity}`,
`animate`, `animation_hint` (suggestion d'animation).

## Notes
- `boxShadow: "card_lg"` etc. renvoient à `tokens.shadows`.
- Les fonds plein écran et le polygone décoratif sont fournis en SVG (vectoriels) + PNG ×3 pour les fonds.
- Polices : Space Grotesk (titres/chiffres), Plus Jakarta Sans (UI/texte), JetBrains Mono (badges/URL/code).
