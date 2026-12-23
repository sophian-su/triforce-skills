# Triforce : /save, /reprompt, /learn

Trois skills pour Claude Code, à adapter à votre façon de travailler.

| Skill | Quand | Ce qu'il fait |
|---|---|---|
| `/reprompt` | avant de commencer | réécrit votre demande en plus profond, avec une preuve à jouer |
| `/learn` | quand l'IA se trompe | cherche la cause et pose un garde-fou, testé sur l'erreur |
| `/save` | quand on a avancé | met à jour vos fichiers de référence pour la prochaine session |

## Installer

```bash
git clone https://github.com/sophian-su/triforce-skills.git
mkdir -p ~/.claude/skills
cp -Rn triforce-skills/skills/* ~/.claude/skills/
```

`-n` évite d'écraser un skill du même nom que vous auriez déjà. Relancez Claude Code, puis tapez `/save`, `/reprompt` ou `/learn`.
Pour un seul projet, copiez les dossiers dans `.claude/skills/` à la racine de ce projet.

## La base qu'il faut derrière

Ces skills écrivent dans des fichiers simples. Ils sont créés au besoin, à la racine de votre projet :

- `CLAUDE.md` : ce qu'est le projet, ses règles, ses pièges. Claude Code le relit à chaque session.
- `LOG.md` : ce qui s'est passé, daté.
- `TODO.md` : ce qui reste à faire.
- `ERREURS.md` : les erreurs déjà commises et le garde-fou posé pour chacune.

Vous avez déjà d'autres noms de fichiers ? Changez-les dans les trois `SKILL.md`, c'est du texte.

## Bon à savoir

- Ce sont des versions simplifiées de celles que j'utilise chaque jour.
- Aucun des trois ne publie ni n'envoie quoi que ce soit. `/save` propose un commit et attend votre accord.
- Relisez un skill avant de l'installer, celui-ci compris : il donne des consignes à votre IA.

## Crédit

L'idée de départ de `/reprompt` vient d'un prompt de Felix Rieseberg (Anthropic), repris et adapté.

Sophian Petitprez, Stride-up. Licence MIT.
