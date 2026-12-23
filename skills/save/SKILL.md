---
name: save
description: "Enregistre l'état du travail dans les fichiers de référence du projet (CLAUDE.md, LOG.md, TODO.md). À utiliser sur /save, « sauvegarde », « note où on en est », « il ne faut pas que je le redise ». Pas pour une erreur de l'IA : c'est /learn."
---

# save

Quand la personne tape `/save`, le sujet est important et elle ne veut plus avoir à le redire.
Un save réussi finit dans un fichier que la prochaine session relira. Le journal seul ne suffit pas.

`/save <précision>` : la précision donne l'angle de ce qu'il faut retenir.

## 1. Trier ce qu'il faut retenir

| Nature | Où l'écrire |
|---|---|
| Ce qui a été fait, décidé ou bloqué | `LOG.md` |
| Une règle, une convention, un piège, l'état du projet | `CLAUDE.md` du projet |
| Une préférence de travail valable sur tous les projets | `~/.claude/CLAUDE.md` |
| Une tâche qui a bougé ou qui reste ouverte | `TODO.md` |

Un même save peut remplir plusieurs fichiers. S'il ne s'est rien passé, le dire et s'arrêter.

## 2. Lire avant d'écrire

Lire les fichiers visés en entier. Si une ligne existante est devenue fausse, la corriger sur place :
deux versions contradictoires valent moins qu'aucune. Ne jamais créer de doublon.

## 3. Écrire

**`LOG.md`**, l'entrée la plus récente en haut :

```
## AAAA-MM-JJ HH:MM | <ce qui a été fait ou décidé, en une ligne>
<3 à 8 phrases : décisions, fichiers touchés, chiffres mesurés, ce qui reste ouvert>
```

**`CLAUDE.md`** : une ligne par information, pas un récit. Ce fichier est chargé à chaque session,
chaque mot coûte. Un nouveau dossier ou un fichier structurant doit y apparaître.

**`TODO.md`** : ajouter ce qui reste ouvert et qui n'existe nulle part ailleurs.

## 4. Garder les faits propres

- Un travail non testé s'écrit « non testé ».
- Un chiffre porte sa source. Une hypothèse s'écrit comme une hypothèse.
- Jamais de mot de passe, de clé ou de jeton : noter où il est rangé, pas sa valeur.

## 5. Rendre la main

Deux phrases : ce qui a été écrit et où, puis ce qui reste ouvert.
Si le projet est sous git, proposer un commit des seuls fichiers concernés et attendre l'accord.
Jamais `git add -A`.
