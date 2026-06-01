# CLAUDE.md — Cours d'allemand interactifs (Clément)

> À lire **en premier** avant toute création ou modification de page.
> Ce repo contient des cours d'allemand sous forme de **pages HTML autonomes, mono-fichier** (HTML + CSS + JS inline, zéro dépendance externe sauf Google Fonts). Public : francophone visant le niveau B2–C1.

---

## 0. Règle d'or

Chaque cours est **un seul fichier `.html`** qui s'ouvre sans build, sans serveur, sans npm.
Tout le CSS dans un `<style>`, tout le JS dans un `<script>` en fin de `<body>`. Pas de framework, pas de CDN JS, pas de localStorage (interdit). État en mémoire JS uniquement.

Quand on te demande une nouvelle page : **clone le design system ci-dessous**, ne réinvente rien. La cohérence visuelle entre tous les cours est la priorité n°1.

---

## 1. Design system (à respecter à la lettre)

### Palette — thème CLAIR (par défaut, le plus récent)
```css
:root {
  --bg: #f2f1ed;       /* fond beige clair */
  --bg2: #e9e7e0;      /* fond secondaire (en-têtes de colonne, libellés) */
  --card: #ffffff;     /* cartes */
  --card2: #f6f5f1;
  --border: #ddd9cf;
  --text: #2b2b2b;
  --muted: #777264;

  /* couleurs des 4 cas — repères constants dans TOUT le repo */
  --nom: #1f8c5a;   /* Nominatif — vert  */
  --akk: #c64a22;   /* Accusatif — coral */
  --dat: #1f6fc4;   /* Datif     — bleu  */
  --gen: #0c7d68;   /* Génitif   — teal  */

  --nom-dim: rgba(31,140,90,.12);
  --akk-dim: rgba(198,74,34,.12);
  --dat-dim: rgba(31,111,196,.12);
  --gen-dim: rgba(12,125,104,.12);
}
```

> Certaines pages plus anciennes utilisent un thème **sombre** (`--bg:#0f0f0f` / `#060814`, texte `#e8e0d0`). **Le standard cible est désormais le thème CLAIR ci-dessus.** Si on te demande d'harmoniser une vieille page, migre-la vers le clair en gardant les 4 couleurs de cas (juste assombries comme ci-dessus pour le contraste sur fond clair).

### Couleurs de cas = sémantiques, jamais décoratives
Le **vert = nominatif**, **coral = accusatif**, **bleu = datif**, **teal = génitif** PARTOUT. Un mot allemand au datif est bleu, un COD est coral, etc. C'est le fil conducteur de toute la méthode.

### Typographie
```css
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Source+Sans+3:wght@300;400;600&display=swap');
```
- Titres / display : **Playfair Display** (serif)
- Corps / UI / tableaux : **Source Sans 3** (sans-serif)
- Jamais Inter, Arial, Roboto ni system-ui en display.

### Composants standards
- **Cartes blanches** `border-radius: 12–18px`, `border: 1px solid var(--border)`, ombre douce `0 10px 30px rgba(0,0,0,.07)`.
- **Pills de filtre** arrondies (`border-radius: 999px`) avec un point coloré `.dot`. État actif = bordure + fond `-dim` + texte de la couleur du cas (PAS blanc sur fond clair).
- **Tableaux** : en-têtes sur `--bg2`, lignes séparées par `1px solid` translucide, libellés de ligne sur `--bg2`.
- **Exercices** : QCM, boutons `.opt`, feedback inline (`.ok` vert / `.no` coral), score cumulé en bas. Correction expliquée à chaque réponse.
- **Pas d'emoji décoratif** dans l'UI (les emojis des fiches sources servent juste de repère, ne pas les reproduire en masse).

### Contenu
- **Toutes les explications en français**, exemples en allemand.
- Toujours montrer la question-test des cas : Nominatif = *Wer?*, Accusatif = *Wen/Was?*, Datif = *Wem?*, Génitif = *Wessen?*.
- Signaler les **formes partagées** (ex : *sie* = nom + akk ; *uns* = akk + dat) — c'est un déclic pédagogique important.
- Cibler les **pièges du francophone** (ex : *ich will* ≠ « je vais » mais « je veux » ; placement du verbe).

---

## 2. Audio (Web Speech API)

Beaucoup de pages ont un bouton audio 🔊 qui lit l'allemand. Pattern à réutiliser :

```js
let deVoice = null;
function _loadDeVoice() {
  const voices = speechSynthesis.getVoices();
  deVoice = voices.find(v => v.lang === 'de-DE') || voices.find(v => v.lang.startsWith('de')) || null;
}
_loadDeVoice();
if (speechSynthesis.onvoiceschanged !== undefined) speechSynthesis.onvoiceschanged = _loadDeVoice;

function speakThis(text) {
  if (!('speechSynthesis' in window)) return;
  speechSynthesis.cancel();
  const u = new SpeechSynthesisUtterance(text);
  u.lang = 'de-DE';
  if (deVoice) u.voice = deVoice;
  u.rate = 0.9;
  speechSynthesis.speak(u);
}
```
Bouton type `.speak-btn` discret à côté de chaque phrase allemande.

---

## 3. Patterns de navigation

- **Page mono-thème** (un seul sujet) : header + sections ancrées, scroll vertical.
- **Page multi-onglets** (sujet riche, ex. prépositions) : barre d'onglets en haut, contenu basculé en JS (`display`). Onglets typiques : *Diagramme · Leçon · Exercices · Connecteurs · Verbes+Datif*.
- **Tableau pivot** (référence dense) : sélecteur de cas en pills → clic sur un cas = sa colonne s'allume, le reste passe à `opacity:.28`. Voir `cas_allemand_pivot.html`.

---

## 4. Pièges techniques JS (déjà rencontrés — à éviter)

1. **Apostrophes françaises dans des chaînes JS en quotes simples** → erreur de syntaxe. Utilise des backticks `` ` `` ou des guillemets doubles pour tout texte FR contenant `'`.
2. Pour les composants interactifs complexes, préfère **`createElement` + `addEventListener`** à la concaténation `innerHTML` (plus robuste, pas de soucis d'échappement).
3. **Vérifie toujours le JS** avant de livrer : `node --check` sur le bloc `<script>` extrait.
4. **Ne jamais réécrire un gros fichier d'un coup** sans relire : risque de perte de données (audio, tableaux). Édite de façon incrémentale (`str_replace` ciblés).
5. Pas de `localStorage` / `sessionStorage` (non supporté dans l'environnement de rendu).

---

## 5. Structure du repo (proposée)

```
/
├── CLAUDE.md                       ← ce fichier
├── index.html                      ← (optionnel) sommaire/menu vers tous les cours
├── cours/
│   ├── cas_allemand_pivot.html     ← tableau pivot des 4 cas (RÉFÉRENCE design clair)
│   ├── german_prepositions_fr.html ← prépositions, 5 onglets + audio (RÉFÉRENCE structure)
│   ├── verbes_prefixes_allemand.html
│   ├── da_woerter.html
│   └── ...
└── _template.html                  ← squelette vierge au design system
```

> **Les deux fichiers de référence** : `cas_allemand_pivot.html` (= le design CLAIR cible + pattern pivot/filtre) et `german_prepositions_fr.html` (= le pattern multi-onglets + audio). Lis-les avant de créer une nouvelle page et copie leurs conventions.

---

## 6. Checklist avant de livrer une page

- [ ] Mono-fichier, ouvrable par double-clic, aucune dépendance JS externe.
- [ ] Palette + fonts du design system clair.
- [ ] Couleurs de cas sémantiques (vert/coral/bleu/teal) respectées.
- [ ] Explications en français, exemples en allemand.
- [ ] Questions-tests des cas affichées là où c'est pertinent.
- [ ] Au moins quelques exercices QCM avec feedback expliqué + score.
- [ ] Audio de-DE si la page contient des phrases à prononcer.
- [ ] JS validé (`node --check`), apostrophes FR échappées.
- [ ] Responsive mobile (le contenu doit tenir sur ~380px de large).
- [ ] Aucun emoji décoratif superflu dans l'UI.
