---
name: reprompt
description: "Réécrit une demande en plus profond avant de l'exécuter, avec une preuve qui peut donner tort au résultat. À utiliser sur /reprompt, « approfondis ma demande », « creuse avant de répondre »."
---

# reprompt

Réécrire la demande comme l'aurait formulée un très bon professionnel du sujet : plus profonde, pas
plus grosse. Plus grosse, c'est plus de livrables. Plus profonde, c'est une meilleure matière de
départ, une vraie méthode et une preuve.

Idée de départ : un prompt de Felix Rieseberg (Anthropic).

## 0. Est-ce que ça se reprompte ?

Oui : audit, stratégie, analyse, fonctionnalité importante, livrable client, décision chiffrée.

Non : une question fermée, une petite correction, une demande déjà réécrite. Dans ce cas, le dire en
une phrase et répondre directement.

`/reprompt <demande>` traite cette demande. Sans précision, prendre le dernier message.

## 1. Lire avant d'écrire

- le `CLAUDE.md` du projet et les documents du sujet ;
- ce qui répond déjà à la demande : un audit, une note, une version précédente. S'il existe, partir de lui ;
- ce que le destinataire a déjà reçu.

Ne nommer que des fichiers, des outils et des chiffres vérifiés dans cette session. Ce qui n'a pas pu
être vérifié s'écrit « non vérifié ».

## 2. Quatre questions

1. Que ferait ici un très bon professionnel, que la demande ne dit pas ? Un geste précis, pas un adjectif.
2. De quelle matière brute partirait-il ? La source d'origine, pas un résumé.
3. Avec quelle méthode et quels outils, nommés ?
4. Quelle preuve montrerait que le résultat est juste, et pourrait aussi montrer qu'il est faux ?
   Une relecture par l'IA n'en est pas une.

## 3. Montrer la demande réécrite

Un seul bloc, 15 lignes maximum :

```
REPROMPT - <objet en 5 mots>

Objet : <même périmètre que la demande>
Geste du pro : <question 1>
Matière : <sources, avec leur chemin>
Méthode : <étapes et outils nommés>
Preuves : P1 <...> ; P2 <...>
Livrable : <forme, emplacement, destinataire>
Le GO déclenche : <ce qui va réellement se passer>

Ce qui change : <une ligne>
Hors périmètre : <une ligne, ou « rien »>

GO ?
```

Attendre le GO. Avec `/reprompt go`, afficher le bloc puis exécuter.

## 4. Jouer les preuves

Après exécution, finir par une ligne par preuve :

`P1 : verte (<résultat>)`, `rouge (<ce qui a cassé>)` ou `non jouée (<pourquoi>)`.

Sans ces lignes, le livrable n'est pas fini.
