# Le calcul

Crée un fichier `main.py`. Tu travailleras dedans jusqu'à la fin, et tes deux fichiers CSV doivent
être à côté de lui.

Quatre étapes pour arriver au coeur du programme : l'écart entre toi et un métier. Les réponses au
questionnaire viendront bien plus tard, tu vas d'abord faire semblant d'avoir déjà répondu.

## Étape 1 : Lire le fichier des métiers
<!-- ws: {type: exercise, id: lire-metiers} -->

<!-- ws:resume -->
- `open`, `csv.reader`, `list`
- `lignes[1:]` met l'en-tête de côté
<!-- /ws:resume -->

**But :** stocker le contenu de `metiers.csv` dans une liste, sans son **en-tête**.

```
Metier,Analyse,Creativite,...     <- l'en-tete : le nom des colonnes
Ingenieur IA/ML,1,1,-1,...        <- un metier
Data scientist,1,-1,-1,...        <- un metier
```

**Cette étape t'est donnée.** Recopie-la à la main, lance-la, et assure-toi de comprendre chaque
ligne : c'est le modèle dont tu te resserviras à l'étape 2.

```python
import csv

fichier = open("metiers.csv", encoding="utf-8-sig")
lignes = list(csv.reader(fichier))
metiers = lignes[1:]

print(len(metiers), "metiers")
print(metiers[0])
```

*Remplace `metiers.csv` par le nom exact de ton fichier.*

| Ligne | Ce qu'elle fait |
| :--- | :--- |
| `import csv` | charge l'outil qui sait lire les fichiers CSV |
| `open(...)` | ouvre ton fichier |
| `list(csv.reader(...))` | transforme le fichier en liste de listes |
| `lignes[1:]` | met l'en-tête de côté |
| les deux `print` | affichent de quoi vérifier |

`encoding="utf-8-sig"` n'est pas décoratif : sans lui, un caractère invisible en début de fichier
casse la lecture de la première colonne. Impossible à deviner, alors note-le.

**Ce que fait `[1:]`.** Les éléments sont numérotés **à partir de 0**, et des crochets contenant
`1:` gardent tout à partir de l'élément 1. Vert = gardé, bleu = mis de côté.

| numéro | 0 | 1 | 2 | 3 | ... |
| :--- | :-: | :-: | :-: | :-: | :-: |
| `[1:]` | 🟦 | 🟩 | 🟩 | 🟩 | 🟩 |
| | l'en-tête | 1er métier | 2e métier | 3e métier | ... |

**Exemple :**

```
30 metiers
['Ingenieur IA/ML', '1', '1', '-1', '-1', '1', '1', '1', '-1', '1', '-1']
```

**C'est réussi si :**

- le nombre affiché est le nombre de métiers de **ton** fichier, **sans** compter l'en-tête
- la ligne affichée commence par le nom de **ton** premier métier, suivi de ses notes

**À remarquer :** chaque élément de ta liste est lui-même une liste : une ligne entière du fichier.

## Étape 2 : Lire le fichier des questions
<!-- ws: {type: exercise, id: lire-questions} -->

<!-- ws:resume -->
- les mêmes trois lignes qu'à l'étape 1
- un seul mot change : le nom du fichier
<!-- /ws:resume -->

**But :** faire exactement la même chose avec `questions.csv`.

**Où :** à la suite des lignes de l'étape 1.

**Rien de nouveau.** Reprends les lignes de l'étape 1 comme modèle, et change le nom du fichier et
le nom de la variable.

**Affiche pour vérifier :** le nombre de questions, puis la première.

**Exemple :**

```
10 questions
['Analyse de donnees', "Dans un expose de groupe base sur un sondage ...", '+1', '-1', '0']
```

**C'est réussi si :** le nombre affiché est le nombre de questions de **ton** fichier, et la ligne
affichée est bien ta première question.

**À remarquer :** dans cette liste, le **tag** et le **texte de la question** ne sont pas dans la
même colonne. Repère bien laquelle contient quoi, tu en auras besoin à l'étape 7.

**Supprime les `print` de l'étape 1.** Fais pareil à chaque étape : une fois validée, ses `print`
ne servent plus.

## Étape 3 : Simuler des réponses
<!-- ws: {type: exercise, id: reponses-test} -->

<!-- ws:resume -->
- une liste de nombres écrite à la main
- autant de nombres que tu as de questions
<!-- /ws:resume -->

**But :** créer des **données de test** pour construire ton calcul sans attendre d'avoir écrit le
questionnaire.

**Où :** à la suite.

Écris **à la main** une liste de nombres, comme si quelqu'un avait déjà répondu. On la remplacera
à l'étape 10.

```
non              je ne sais pas              oui
-1 ------------------ 0 ------------------- +1
```

**Attention :** il te faut **autant de nombres que tu as de questions**. Mets ce que tu veux.

**Affiche pour vérifier :** le nombre de réponses de ta liste.

**C'est réussi si :** ce nombre est égal au nombre de questions affiché à l'étape 2.

## Étape 4 : L'écart avec un seul métier
<!-- ws: {type: exercise, id: ecart-un, points: 50} -->

<!-- ws:resume -->
- séparer le nom du métier de ses notes
- une boucle sur les tags, et `ecart` qui s'accumule
- `int(...)` et `abs(...)`
<!-- /ws:resume -->

C'est l'étape la plus importante du programme. Prends le temps.

**L'idée :** comparer tag par tag, puis additionner les écarts.

| | Analyse | Créa | Contact | Manuel | Équipe | Autono | Sciences | Plein air | Rigueur | Écolo | **Somme** |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | --: |
| le métier attend | 1 | 1 | -1 | -1 | 1 | 1 | 1 | -1 | 1 | -1 | |
| tu as répondu | 1 | 1 | 0 | -1 | 1 | 1 | -1 | 0 | 1 | -1 | |
| **écart** | 0 | 0 | 1 | 0 | 0 | 0 | **2** | 1 | 0 | 0 | **4** |

| écart | quand |
| :-: | :--- |
| 0 | vous êtes d'accord |
| 1 | l'un des deux hésite |
| 2 | désaccord total |

**But :** obtenir cette somme pour le **premier** métier de ta liste.

**Où :** à la suite.

**Affiche pour vérifier :** le nom du premier métier, et sa somme d'écarts.

**Exemple :**

```
Ingenieur IA/ML - ecart : 4
```

**C'est réussi si :** tu obtiens un nombre, et qu'il est compris entre 0 et 2 fois ton nombre de
questions.

**C'est le premier point de rendez-vous de l'atelier.** Quand ça marche, montre ton calcul à ton
encadrant : tout le reste du programme est construit par-dessus.

<!-- ws: {type: hint} -->
<details><summary>Coup de pouce : la marche à suivre</summary>

1. Prends le premier métier de ta liste de métiers.
2. Cette ligne mélange le **nom** (colonne n° 0) et les **notes** (toutes les autres). Stocke-les
   dans deux variables : le nom pour l'affichage, les notes pour le calcul.
3. Crée une variable `ecart` qui vaut `0` au départ.
4. Fais une boucle qui passe une fois par tag. `range(len(...))` sur ta liste de réponses te donne
   le bon nombre de tours, et un numéro utilisable des deux côtés.
5. À chaque tour, ajoute à `ecart` la différence entre la note du métier et ta réponse.

</details>

<!-- ws: {type: hint} -->
<details><summary>Coup de pouce : les deux fonctions dont tu as besoin</summary>

- **`int(...)`** transforme un texte en nombre. Les notes lues dans un CSV sont des **textes**
  (`'1'`, avec des guillemets) et Python refuse de soustraire du texte :

  ```
  TypeError: unsupported operand type(s) for -: 'str' and 'int'
  ```

- **`abs(...)`** donne la différence sans son signe. Sans elle, deux écarts opposés s'annulent :

  ```
  sans abs :  (+2) + (-2) = 0   -> le pire metier passe pour parfait
  avec abs :    2  +   2  = 4   -> juste
  ```

</details>

<!-- ws: {type: hint} -->
<details><summary>Je n'arrive pas à séparer le nom des notes</summary>

`[0]` te donne **un élément seul** (ici le nom). `[1:]` te donne **une liste** (les notes).

Une fois le nom retiré, les deux listes s'alignent numéro par numéro :

| numéro | 0 | 1 | 2 | 3 | ... |
| :--- | :-: | :-: | :-: | :-: | :-: |
| la ligne entière du métier | `'Ingenieur IA/ML'` | `'1'` | `'1'` | `'-1'` | ... |
| les notes seules, avec `[1:]` | `'1'` | `'1'` | `'-1'` | `'-1'` | ... |
| tes réponses | `1` | `1` | `0` | `-1` | ... |

Sans le découpage, tu comparerais le **nom du métier** avec ta **première réponse**.

</details>
