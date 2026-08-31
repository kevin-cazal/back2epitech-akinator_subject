# Mini-Akinator

Tu as tes deux fichiers, `metiers.csv` et `questions.csv`, et ils ont été validés. Tu vas
maintenant écrire le programme qui les lit et qui, à la fin, te propose les 5 métiers qui te
ressemblent le plus.

Une trentaine de lignes, en dix étapes.

## Le plan

| Étape | Ce que tu obtiens à la fin |
| :-: | :--- |
| 1 | tes métiers stockés dans une liste |
| 2 | tes questions stockées dans une liste |
| 3 | des réponses provisoires |
| 4 | l'écart entre toi et **un** métier |
| 5 | l'écart entre toi et **tous** les métiers |
| 6 | le classement des 5 meilleurs |
| 7 | tes questions affichées à l'écran |
| 8 | le programme qui attend ta réponse |
| 9 | le programme qui refuse les réponses invalides |
| 10 | **ton** classement, avec **tes** vraies réponses |

Aux étapes 3 à 6 tu utilises des réponses provisoires : ton classement fonctionnera **avant** que
tu aies écrit la moindre question. C'est fait exprès, ça te permet de tester ton calcul sans
répondre à dix questions à chaque lancement.

## Comment travailler

N'essaye pas de faire tout le programme d'un coup, avance étape par étape et teste ton avancée
régulièrement. À chaque étape :

1. Tu ajoutes quelques lignes.
2. Tu lances ton programme.
3. Tu compares ce que tu vois avec ce qui est écrit dans **C'est réussi si...**.
4. Ça correspond, tu passes à l'étape suivante. Ça ne correspond pas, tu corriges et tu relances.

Les exemples de ces pages viennent d'un **autre jeu de données** : chez toi les chiffres et les
noms seront différents, c'est normal.

## Où écrire ton code

Il te faut de quoi exécuter du **vrai Python 3**, capable d'ouvrir tes fichiers.

- Si Python est déjà installé sur ton ordinateur, utilise-le.
- Sinon, un notebook en ligne fait très bien l'affaire : [jupyter.org/try](https://jupyter.org/try),
  ou celui que ton encadrant t'indique.

Tes deux fichiers CSV doivent être au même endroit que ton programme.

Attention : certains éditeurs Python en ligne n'exécutent pas le vrai Python, mais une imitation
écrite en JavaScript. Ils savent faire des boucles et des `print`, mais il leur manque des
morceaux de la bibliothèque standard, dont `csv`. Ton programme s'arrêterait dès la première
ligne. Si `import csv` refuse de fonctionner, change d'outil.

## Les outils, quand tu bloques

Le mémo des fonctions, la liste des structures et le tableau des messages d'erreur sont à la fin
de la partie **Si tu as le temps**. Va les lire dès que quelque chose plante : la plupart des
erreurs de la journée y sont déjà.
