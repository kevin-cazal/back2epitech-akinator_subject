# Ton dataset

Un programme de recommandation ne vaut que ce que valent ses données. Avant d'écrire la moindre
ligne de code, tu vas fabriquer les tiennes, avec une IA générative, et les vérifier.

Tu travailles en petit groupe. Discutez de ce que l'IA vous répond : ce qu'elle sort du premier
coup est rarement utilisable tel quel, et c'est justement le travail de cette partie.

## La liste des métiers
<!-- ws: {type: exercise, id: metiers} -->

<!-- ws:resume -->
- entre 20 et 30 métiers de la tech, ou en lien avec la tech
- des métiers qui existeront en 2033, pas des métiers inventés
<!-- /ws:resume -->

**But :** obtenir une liste de métiers sur laquelle tout le reste de la journée va s'appuyer.

Demande à une IA générative de te donner une liste de 20 à 30 métiers de la tech, ou en lien avec
la tech, que tu pourras faire en 2033.

Regarde ce qu'elle te répond avant de passer à la suite. Une liste peut être longue et quand même
mauvaise : un métier inventé de toutes pièces, dix métiers qui sont le même métier écrit
autrement, un intitulé que personne dans le groupe ne sait expliquer. Reformule ta demande et
relance jusqu'à ce que la liste tienne debout.

**C'est réussi si :** tu as entre 20 et 30 métiers, et si tu peux dire en une phrase ce que fait
chacun d'entre eux.

## Les tags
<!-- ws: {type: exercise, id: tags} -->

<!-- ws:resume -->
- 8 à 12 tags simples, différents les uns des autres
- un tableau : une ligne par métier, une colonne par tag
- dans chaque case, `1` ou `-1`
<!-- /ws:resume -->

**But :** décrire chaque métier avec des mots que l'on peut aussi appliquer à un élève.

On ne peut pas demander à quelqu'un s'il veut devenir ingénieur MLOps : on ne peut pas vouloir
un métier qu'on ne connaît pas. Les tags sont le pont entre les deux. Un tag est un mot simple
que tout le monde comprend : autonomie, créativité, contact humain, travail en extérieur.

Demande à l'IA de te donner 8 à 12 tags qui décrivent tes métiers, puis de remplir un tableau :
une ligne par métier, une colonne par tag.

| Métier | Autonomie | Créativité | Leadership |
| :--- | :----: | :---: | ---: |
| Métier 1 | 1 | -1 | 1 |
| Métier 2 | -1 | 1 | 1 |
| Métier 3 | 1 | 1 | -1 |

Dans chaque case, un seul chiffre :

- `1` : ce tag caractérise le métier
- `-1` : non, ou même plutôt le contraire

**Le contrôle à faire sur ton tableau.** Regarde chaque colonne l'une après l'autre. Si une
colonne ne contient **que des 1**, ou **que des -1**, ce tag ne départage personne : il ajoutera
exactement la même chose à tous les métiers. Remplace-le par un tag qui coupe ta liste en deux
groupes à peu près équilibrés.

**C'est réussi si :** tu as entre 8 et 12 tags, aucune colonne d'un seul chiffre, et aucune case
vide.

<!-- ws: {type: hint} -->
<details><summary>Coup de pouce : trop de tags, ou pas assez</summary>

- 3 ou 4 tags : tous tes métiers se ressemblent, et ton classement final sera un gros paquet
  d'ex aequo.
- 20 tags et plus : le questionnaire devient interminable, et on répond au hasard sur la fin.

8 à 12, c'est 2 ou 3 minutes de questionnaire.

</details>

## Les questions
<!-- ws: {type: exercise, id: questions} -->

<!-- ws:resume -->
- une question par tag, et une seule
- une question fermée : on répond oui, non, ou je ne sais pas
<!-- /ws:resume -->

**But :** pouvoir demander à un élève ce que le tableau dit déjà des métiers.

Le tableau des métiers, c'était le travail de l'IA : elle connaît les métiers. Les questions
servent à remplir la même ligne, mais pour toi : personne ne te connaît mieux que toi.

Demande à l'IA une question par tag. Une question fermée, à laquelle on répond **oui**, **non**
ou **je ne sais pas**.

**C'est réussi si :** tu as exactement autant de questions que de tags, et si chaque question se
répond par oui, non ou je ne sais pas.

## Les deux fichiers CSV
<!-- ws: {type: exercise, id: fichiers} -->

<!-- ws:resume -->
- `metiers.csv` : 1re colonne le nom du métier, puis une colonne par tag
- `questions.csv` : 1re colonne le tag, 2e colonne la question
- même ordre des deux côtés, aucune colonne en plus
<!-- /ws:resume -->

**But :** transformer tes deux tableaux en deux fichiers que ton programme saura lire.

**Le format compte** : le code que tu vas écrire lit les colonnes par leur position, pas par leur
nom.

`metiers.csv`, première colonne le nom du métier, puis une colonne par tag :

```
Metier,tag1,tag2,...,tag10
Ingenieur IA/ML,1,1,-1,-1,1,1,1,-1,1,-1
```

`questions.csv`, première colonne le tag, deuxième colonne la question :

```
Tag,Question
Analyse de donnees,"Dans un expose de groupe base sur un sondage ..."
```

Trois contraintes à demander explicitement à l'IA :

1. Les colonnes de `metiers.csv`, à partir de la deuxième, doivent être **dans le même ordre** que
   les lignes de `questions.csv`.
2. **Aucune colonne en plus** dans `metiers.csv` : pas de description, pas de commentaire. Le
   programme prendrait la description pour une note et planterait.
3. **Une seule question par tag**, et autant de questions que de tags.

**Pourquoi insister là-dessus :** si l'ordre ne correspond pas, le programme **ne plante pas, il
donne un résultat faux**. Tu croirais avoir réussi.

**Avant de commencer à coder, fais valider tes deux fichiers par ton encadrant.** C'est la seule
étape de la journée où quelqu'un d'autre doit regarder ton travail avant que tu continues.

**C'est réussi si :** ton encadrant a vu tes deux fichiers et t'a donné le feu vert.
