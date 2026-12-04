# Vidéo motion design 9:16 avec Claude Code : plan et prompt (version corrigée)

4 déc. 2026 · @Thomas

## En bref

On fait **une seule vidéo** : « La tour du délai », 26 s, 1080 × 1920, en 2D/2,5D avec HyperFrames (vidéo écrite en HTML/CSS/GSAP, rendue en MP4). Elle raconte une histoire qui t'appartient : tes propres tests de rappel sur les agences immobilières.

Le prototype est **déjà construit** dans `evoluia-video/` avec des chiffres d'exemple, signalés à l'écran par un bandeau rouge « CHIFFRES D'EXEMPLE · À REMPLACER ».

1. Lundi : finir de relever les délais de rappel de tes 52 agences (27 + 25), **y compris celles qui n'ont jamais rappelé**.
2. Remplacer les chiffres dans l'objet `DATA` en haut du script de `evoluia-video/index.html`, puis passer `exemple: false`.
3. Vérifier avec `npm run check` et `npx hyperframes snapshot --at 9,13`.
4. Rendre avec `npm run render`, ajouter la musique au montage, puis publier sur LinkedIn et en Reel.

La version 3D (« L'infrastructure ») est **mise de côté** (voir plus bas pour la raison).

## Ce qui a changé par rapport à la première version

| Avant | Maintenant | Pourquoi |
|---|---|---|
| Deux concepts, dont une 3D de 40 s | Un seul concept, 2D, 26 s | La 3D demande des jours d'itération et ne repose sur aucune donnée à toi |
| « Délai médian : [X] h » obligatoire | Médiane **ou** « Plus de la moitié n'ont jamais rappelé » (bascule automatique si `medianeHeures: null`) | Si plus de 50 % des agences ne rappellent jamais, la médiane n'existe pas |
| Graduations fixées d'avance (1 h, 5 h, 12 h, 26 h) | Graduations calculées à partir de tes données | L'histoire suit les chiffres, pas l'inverse |
| « Avec EvoluIA : appelé en 1 min, RDV en 4 min » présenté comme un fait | « Avec EvoluIA : rappel en 1 min. Objectif : rendez-vous calé en 4 min. » | Sans mesure chez un vrai client, c'est un objectif, pas un résultat |
| Plan B : le délai d'une seule agence | Supprimé : on attend d'avoir les chiffres | Une seule agence, c'est une anecdote, et c'est attaquable |
| Aucune méthode affichée | Ligne de méthode sous le chiffre (« Test EvoluIA, nov. 2026 · 52 agences · une demande par agence ») | C'est ce qui rend le chiffre crédible |
| Syne ou Unbounded / Syne ou Space Grotesk | Syne (titres) + Inter (texte), fichiers en local | Une seule identité, rendu identique hors ligne |
| Seulement 250 px libres en bas | Textes dans le haut du cadre, entre 300 et ~1 250 px | Reels réserve à peu près le tiers du bas à la légende et aux boutons (le `check` HyperFrames vérifie les zones Reels/Shorts/TikTok) |
| `npx hyperframes validate` | `npm run check` | `validate` est déprécié dans HyperFrames 0.10 |
| Trois façons d'installer les skills | Une seule (voir Installation) | On sait quelle version Claude lit |
| « dans le dossier du projet Remotion » et sources Remotion | Uniquement HyperFrames | Restes d'une ancienne version |

## Le concept : « La tour du délai » (26 s)

Une demande de contact est un avion en papier. On le suit sans coupure : il attend, et pendant qu'il attend, une tour de feuilles (le délai de rappel) monte jusqu'au-dessus des nuages. Puis on rembobine, et cette fois EvoluIA l'attrape.

| Plan | Temps | Image | Texte à l'écran |
|---|---|---|---|
| 1 | 0 – 3 s | Téléphone, formulaire « Demande d'estimation », bouton Envoyer ; la carte se plie en avion qui s'envole | « 14:37. Une demande part. » (visible dès 0,2 s) |
| 2 | 3 – 7 s | La caméra descend sur un bureau d'agence vide ; l'avion s'y pose ; l'horloge tourne, le ciel passe du jour à la nuit | « Personne ne la voit. » |
| 3 | 7 – 14 s | Une tour de feuilles monte sous l'avion, la caméra la suit ; graduations en heures, compteur rouge jusqu'à [X] h ; elle traverse les nuages | « [N] agences testées / Délai médian de rappel : [X] h. / [J] n'ont jamais rappelé. » + ligne de méthode |
| 4 | 14 – 17 s | Au sommet, l'avion bascule et tombe en spirale | « Pendant ce temps, le prospect a appelé ailleurs. » |
| 5 | 17 – 22 s | Rembobinage « ◀◀ 14:37 » ; un faisceau turquoise attrape l'avion, qui devient la carte « Lead A » puis se range dans l'agenda (Mar 10:00) | « Avec EvoluIA : rappel en 1 min. / Objectif : rendez-vous calé en 4 min. » |
| 6 | 22 – 26 s | Nuit, une seule feuille lumineuse, puis le logo | « Aucune demande ne reste en l'air. » + EvoluIA · Infrastructure de performance commerciale |

Style : plan continu, papier blanc, un seul rouge (#E5484D) pour le délai, un turquoise (#5EEAD4) pour EvoluIA, Syne pour les titres.

**Son** : la plupart des gens regardent LinkedIn sans le son, donc le texte doit porter seul toute l'histoire. Musique libre de droits avec licence claire, ajoutée au montage.

## Remplacer les chiffres

Tout se trouve dans `evoluia-video/index.html`, objet `DATA` :

```js
const DATA = {
  exemple: true,          // passe à false avec tes vrais chiffres
  agencesTestees: 52,     // N
  medianeHeures: 26,      // X ; null si plus de la moitié n'a jamais rappelé
  jamaisRappelees: 18,    // agences sans aucun rappel
  dureeTestHeures: 72,    // durée d'observation (utilisée si medianeHeures est null)
  methode: "Test EvoluIA, nov. 2026 · 52 agences · une demande de contact par agence",
};
```

Les valeurs ci-dessus sont des **exemples inventés**. Ne publie jamais avec `exemple: true`.

Pour calculer la médiane honnêtement : classe les 52 délais du plus court au plus long, en comptant « jamais » comme le plus long. La médiane est la valeur au milieu (moyenne des 26ᵉ et 27ᵉ). Si la 26ᵉ ou la 27ᵉ agence n'a jamais rappelé, mets `medianeHeures: null`.

## Installation (une seule méthode)

Prérequis : Node.js 22 ou plus et FFmpeg.

```bash
cd evoluia-video
```

```bash
npx hyperframes skills update
```

```bash
npm run dev
```

```bash
npm run check
```

```bash
npm run render
```

`npx hyperframes skills update` installe les skills officiels (`/hyperframes`, `/hyperframes-cli`…), que Claude Code lira à la session suivante. Le projet fixe la version de la CLI (`hyperframes@0.10.15`) pour que le rendu reste identique dans le temps.

## Itérer sans se perdre

- **Un plan à la fois.** Demande des corrections précises (« plan 3 : la tour monte trop vite, ralentis entre 9 et 12 s »), jamais « refais la vidéo ».
- **Images fixes d'abord** : `npx hyperframes snapshot --at 1,5,9,13,20,24` produit des PNG et une planche contact. Regarde-les sur ton téléphone.
- **`npm run check` après chaque modification.** Il vérifie le lint, l'exécution, la mise en page, le contraste, les zones de sécurité et le temps de lecture des textes.
- **Garde le projet** : la même composition sert à décliner une vidéo par niche en changeant seulement `DATA` et les textes.

## Prompt pour continuer dans Claude Code

À coller dans Claude Code, ouvert dans le dossier `evoluia-video`, une fois tes chiffres relevés :

```
Utilise /hyperframes. Ce projet contient la composition "La tour du délai" (index.html, 26 s, 1080x1920).
1. Remplace l'objet DATA par mes chiffres : N = [..], médiane = [.. h ou null], jamais rappelées = [..], durée du test = [.. h], méthode = "[..]". Passe exemple à false.
2. Ne modifie aucun autre chiffre et n'en invente aucun.
3. Lance npm run check et corrige toutes les erreurs.
4. Fais des snapshots à 1, 5, 9, 13, 15, 20 et 24 s, regarde-les et montre-les-moi.
5. Ne lance npm run render qu'après ma validation.
```

## La version 3D (« L'infrastructure ») : plus tard, et pourquoi

Le concept (ville de nuit, noyau de verre, immeubles qui deviennent un tableau de bord) est intéressant, mais :

- C'est plusieurs jours d'itération, pas 3 à 5 allers-retours. En plus, le rendu WebGL sans écran passe par SwiftShader (logiciel) sur une machine sans GPU : c'est lent, et l'image peut différer de l'aperçu.
- Elle ne montre aucune donnée à toi, alors que c'est précisément ce qui fait marcher la vidéo de référence.
- Les délais affichés (30 s, 1 min, 4 min) ne peuvent y figurer que comme objectifs, et son tableau de bord doit porter la mention « Exemple ».

À reconsidérer seulement si « La tour du délai » performe et que tu as des chiffres clients réels.

## Sources

- HyperFrames (HeyGen) sur GitHub : github.com/heygen-com/hyperframes
- Documentation HyperFrames : hyperframes.heygen.com (index : /llms.txt)
- Paquet npm `hyperframes` (version utilisée : 0.10.15)
- Polices : Syne et Inter (SIL Open Font License), via Fontsource
