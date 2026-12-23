---
name: learn
description: "Transforme une erreur de l'IA en garde-fou testé, pour qu'elle ne revienne pas. À utiliser sur /learn, « retiens cette erreur », « ne refais plus jamais ça ». Pas pour noter l'avancement : c'est /save."
---

# learn

Une erreur passée par `/learn` doit buter sur quelque chose avant de se reproduire. « Je ferai plus
attention » n'est pas un garde-fou.

## 1. Cibler

Une erreur, un garde-fou. Noter ce qui a été fait, ce que la personne a corrigé, et le bon geste.
Viser la famille d'erreur, pas l'incident : « recopier un chiffre depuis un résumé », pas « 900 au
lieu de 950 ». Si aucune erreur n'est identifiable, le dire et s'arrêter.

## 2. Chercher la cause et le précédent

Chercher le sujet dans `ERREURS.md`, `CLAUDE.md`, `.claude/` et `~/.claude/`.

| Cause | Remède |
|---|---|
| L'information manquait | l'écrire là où on la cherchera |
| La règle existait mais n'a pas été suivie | ne pas la réécrire : la déplacer au moment du geste, ou l'automatiser |
| La règle était fausse | la corriger sur place |
| Aucun contrôle | en créer un |

**L'erreur est déjà dans `ERREURS.md` ? Le garde-fou précédent a échoué.** Monter d'au moins un cran
à l'étape 3. Ajouter une deuxième phrase sur le même sujet est interdit.

## 3. Choisir le garde-fou, du plus solide au plus faible

1. **Automatique** : un hook, un test, une vérification dans le script qui fait le geste.
2. **Une étape dans le skill ou l'agent concerné**, placée avant l'action risquée et formulée comme
   une action : « lire X avant d'écrire Y ».
3. **Une ligne dans `CLAUDE.md`**, seulement pour une information manquante ou un cas rare.

Prendre le premier niveau possible. Couvrir aussi les autres façons de faire le même geste. Si le
garde-fou coûte plus cher que l'erreur, le dire.

## 4. Proposer, puis attendre l'accord

```
Cause : <une phrase>. Précédent : <lequel, ou aucun>.
Garde-fou : <niveau> - <texte ou commande exacte> -> <fichier>.
```

## 5. Écrire

Poser le garde-fou, puis l'inscrire dans `ERREURS.md` :

```
### <titre en une ligne>
- Erreur (<date>) : <fait>. Garde-fou : <lequel> -> <fichier>. [Récidive n° <N>]
```

## 6. Vérifier que ça bloque

- Le rejouer sur l'erreur d'origine : il doit la signaler.
- Le rejouer sur la version corrigée : il doit se taire.
- Refaire tout de suite le geste en cours avec le garde-fou.

S'il ne signale pas l'erreur d'origine, il ne sert à rien : revenir à l'étape 3.

## 7. Rendre la main

Deux phrases : la cause, puis le garde-fou posé, son fichier et le résultat des tests.
