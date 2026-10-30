# Règles Globales de Formatage, Typographie, Fins de Ligne et Qualité Markdown

Ces règles s'appliquent impérativement à tout agent IA intervenant sur le dépôt **AIFlowBridge** (sous Windows 11 comme sous Linux).

---

## 1. Limite de longueur de ligne (180 caractères)

- **Code source, scripts et fichiers de configuration** (`.ts`, `.js`, `.py`, `.ps1`, `.sh`, `.yaml`, `.json`) :
  - La limite de longueur de ligne est fixée à **180 caractères** (`max_line_length = 180`, `printWidth: 180`).
  - **Interdiction de découper artificiellement** le code ou les chaînes en petites lignes de 80, 100 ou 120 caractères.
- **Prose Markdown (`.md`)** :
  - Ne jamais insérer de retour à la ligne arbitraire à 80 caractères au milieu d'une phrase (`MD013: false`, `proseWrap: preserve`).
  - Plafond souple à **180 caractères** aux frontières de phrases complètes (`[.!?]` suivi d'un espace et d'une majuscule, conforme à `MAX=180` dans `_helpers/scripts/formatMarkdownProse.py`).

---

## 2. Uniformité absolue des fins de ligne (Windows / Linux / Git)

- **Encodage** : **UTF-8 sans BOM** sur l'ensemble des fichiers texte.
- **Règle d'or EOL** :
  - **`LF` (`\n`) obligatoire partout** pour le code, la documentation Markdown, les fichiers de configuration et les scripts Unix (`.md`, `.ts`, `.js`, `.py`, `.sh`, `.json`, `.jsonc`, `.yaml`, `.yml`, `.css`, `.html`).
  - **`CRLF` (`\r\n`) réservé exclusivement** aux scripts natifs Windows (`*.ps1`, `*.bat`, `*.cmd`, `*.reg`).
- **Configuration Git** :
  - `git config --local core.autocrlf false` est impératif afin que `.gitattributes` (`* text=auto eol=lf`) garantisse des octets strictement identiques entre Windows et Linux.
  - **Interdiction absolue de créer des commits modifiant uniquement les fins de ligne (EOL)**.

---

## 3. Typographie et Ponctuation (Interdiction stricte du tiret long)

- **Interdiction STRICTE du tiret cadratin (`U+2014`) et du tiret demi-cadratin (`U+2013`)** :
  - Ne **JAMAIS** utiliser les caractères tiret long / cadratin ou demi-cadratin dans le code, les commentaires, les titres, les listes ou la documentation.
  - Utiliser **exclusivement** le tiret court ASCII standard `-` (`U+002D`) ou la flèche ASCII `->`.

---

## 4. Préservation stricte des caractères accentués en français

- **Conservation obligatoire des accents** :
  - Dans tout texte rédigé en français (échanges de chat, notes privées sous `_Private/`, règles locales), **tous les caractères accentués et diacritiques français doivent être conservés** (`é`, `è`, `ê`, `ë`, `à`, `â`, `ù`, `û`, `ç`, `œ`, `î`, `ï`, `ô`, ainsi que les majuscules accentuées `É`, `È`, `À`, `Ç`...).
  - **Interdiction formelle** de supprimer les accents ou de dégrader un texte français en ASCII brut.

---

## 5. Formatage automatique Markdown et Zéro Warning `markdownlint`

- **Alignement automatique des tableaux GFM** :
  - Tout tableau Markdown doit comporter des colonnes visuellement alignées (`| --- | --- |`) et être entouré d'une ligne vide avant et après (`MD055`, `MD056`, `MD058`, `MD060`).
- **Validation post-édition obligatoire** :
  - Après **toute création ou modification** d'un fichier `.md`, l'agent **DOIT** exécuter le formatage automatique et le linter avant de terminer son tour :

    ```bash
    npx --yes prettier --prose-wrap preserve --end-of-line lf --write "<fichier.md>"
    npx --yes markdownlint-cli2 --fix "<fichier.md>"
    ```

  - **Zéro warning résiduel** : `npx --yes markdownlint-cli2` doit retourner `Summary: 0 error(s)`.
