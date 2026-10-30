# Instructions pour GitHub Copilot et les agents IA

Toutes les instructions de projet sont dans [`AGENTS.md`](../AGENTS.md) à la racine du workspace et détaillées sous [`docs/agent-instructions/`](../docs/agent-instructions/style.md).

## Règles impératives de formatage, typographie et fins de ligne

1. **Limite de longueur de ligne à 180 caractères** (`max_line_length = 180`, `printWidth: 180`) pour tout le code, les scripts et les fichiers de configuration (`.ts`, `.js`, `.py`, `.ps1`, `.sh`, `.json`, `.yaml`). Interdiction de découper artificiellement le code à 80, 100 ou 120 caractères. En prose Markdown, pas de coupure au milieu d'une phrase (`MD013: false`, `proseWrap: preserve`, plafond souple à 180 caractères aux frontières de phrases via `_helpers/scripts/formatMarkdownProse.py`).
2. **Uniformité des fins de ligne (Windows / Linux / Git)** : encodage UTF-8 sans BOM ; `LF` (`\n`) obligatoire partout (`* text=auto eol=lf`), `CRLF` (`\r\n`) réservé exclusivement aux scripts natifs Windows (`*.bat`, `*.cmd`, `*.ps1`, `*.reg`). `git config --local core.autocrlf false`. Aucun commit modifiant uniquement les fins de ligne.
3. **Interdiction STRICTE du tiret long (`U+2014` et `U+2013`)** dans tous les fichiers : utiliser exclusivement le tiret court ASCII `-` (`U+002D`) ou `->`.
4. **Conservation stricte des caractères accentués en français** (`é`, `è`, `ê`, `ë`, `à`, `â`, `ù`, `û`, `ç`, `œ`, `î`, `ï`, `ô`, `É`, `È`, `À`, `Ç`...) dans tous les échanges et textes en français. Interdiction absolue de dégrader du français en ASCII sans accents.
5. **Formatage automatique Markdown et Zéro Warning `markdownlint`** : après toute création ou édition d'un fichier `.md`, exécuter :

   ```bash
   npx --yes prettier --prose-wrap preserve --end-of-line lf --write "<fichier.md>"
   npx --yes markdownlint-cli2 --fix "<fichier.md>"
   ```

   et vérifier que `npx --yes markdownlint-cli2` retourne `Summary: 0 error(s)`.
