---
name: markdown-style
description: Standard universel de formatage des fichiers texte, code et Markdown (limite 180 caractères, fins de ligne LF/CRLF, interdiction du tiret cadratin, conservation stricte des accents français, alignement des tableaux via Prettier et validation markdownlint-cli2 0 warning). À charger avant de créer ou modifier tout fichier .md ou texte.
---

# Skill : Formatage Universel Texte, Code & Markdown (`markdown-style`)

Ce skill définit les règles transversales obligatoires sur l'ensemble des projets de Laurent (Windows 11 & Linux), quel que soit l'agent IA utilisé (**Antigravity**, **Kilo Code**, **MiniMax Code**, **GitHub Copilot**, **Claude Code**, **Cursor**).

---

## 1. Règles strictes pour tous les fichiers texte, scripts et code

1. **Limite de longueur de ligne à 180 caractères** :
   - Le plafond est fixé à **180 caractères** pour le code et les scripts (`.py`, `.ps1`, `.sh`, `.ts`, `.js`, `.odin`, `.gd`, `.cpp`, `.yaml`, `.json`, `.toml`).
   - Ne jamais découper artificiellement les lignes à 80, 100 ou 120 caractères.
   - En prose Markdown (`.md`), ne jamais couper une phrase en son milieu (`MD013: false`, `proseWrap: preserve`).
2. **Uniformité des fins de ligne (Windows / Linux / Git)** :
   - Encodage **UTF-8 sans BOM** partout.
   - **`LF` (`\n`) obligatoire** sur tous les fichiers texte, code, config et Markdown, sous Windows comme sous Linux.
   - **`CRLF` (`\r\n`) réservé exclusivement** aux scripts natifs Windows (`*.ps1`, `*.bat`, `*.cmd`, `*.reg`).
   - `git config core.autocrlf false` : ne jamais produire de commit modifiant uniquement les fins de ligne.
3. **Interdiction STRICTE du tiret long (cadratin / demi-cadratin)** :
   - Ne **JAMAIS** utiliser le tiret cadratin (`U+2014`) ni le tiret demi-cadratin (`U+2013`).
   - Utiliser **exclusivement** le tiret court ASCII `-` (`U+002D`) ou `->`.
4. **Conservation impérative des caractères accentués en français** :
   - Conserver tous les accents et diacritiques français (`é`, `è`, `ê`, `ë`, `à`, `â`, `ù`, `û`, `ç`, `œ`, `î`, `ï`, `ô`, `É`, `È`, `À`, `Ç`...).
   - **Interdiction absolue** de dégrader du texte français en ASCII brut sans accents lors de la rédaction, de la modification ou du nettoyage d'un fichier.

---

## 2. Règles spécifiques aux fichiers Markdown (`.md`)

1. **Tableaux GFM alignés (`MD055`, `MD056`, `MD058`, `MD060`)** :
   - Pipes de début et de fin obligatoires (`| Col A | Col B |`).
   - Ligne vide obligatoire avant et après chaque tableau (`MD058`).
   - Colonnes alignées proprement via Prettier.
2. **Blocs de code et listes** :
   - Blocs de code entourés d'une ligne vide (`MD031`) avec langage explicite (`bash`, `powershell`, `python`, `json`, `text`, etc.).
   - Listes entourées d'une ligne vide (`MD032`), indentation 2 espaces (`MD007`).
   - Titres ATX (`#`, `##`, `###`) entourés d'une ligne vide (`MD022`), sans ponctuation finale (`:` ou `.`, `MD026`).

---

## 3. Procédure Post-Écriture Obligatoire (0 Warning `markdownlint`)

Après **toute création ou modification** d'un fichier `.md`, exécuter systématiquement le formateur et le linter avant de clore la tâche afin qu'aucun warning ne pollue l'onglet "Problèmes" de VS Code :

```bash
npx --yes prettier --prose-wrap preserve --end-of-line lf --write "<chemin/du/fichier.md>"
npx --yes markdownlint-cli2 --fix "<chemin/du/fichier.md>"
```

### Checklist finale avant livraison

- [ ] Aucun tiret cadratin (`U+2014`) ni demi-cadratin (`U+2013`) introduit.
- [ ] Tous les accents français sont préservés en UTF-8.
- [ ] Fins de ligne `LF` préservées (`CRLF` uniquement pour `.ps1`, `.bat`, `.cmd`, `.reg`).
- [ ] `markdownlint-cli2` retourne `0 error(s)`.
