# Le questionnaire

Ton classement fonctionne, mais il est le même pour toute la classe : il repose encore sur la
liste écrite à la main à l'étape 3. Ces quatre étapes ne changent qu'une seule chose, d'où
viennent les nombres de `reponses`.

## Étape 7 : Afficher les questions
<!-- ws: {type: exercise, id: afficher-questions} -->

<!-- ws:resume -->
- une boucle sur ta liste de questions
- afficher le texte, pas le tag
- placer la boucle **avant** la liste de l'étape 3
<!-- /ws:resume -->

**But :** afficher le texte de chaque question à l'écran.

**Où :** juste **avant** ta liste de réponses de l'étape 3. Ajoutée à la fin du fichier, ta boucle
afficherait les questions *après* le classement.

Pour l'instant, **on ne demande rien** à l'utilisateur : on se contente d'afficher.

**C'est réussi si :** toutes tes questions s'affichent, **puis** le classement de l'étape 6
apparaît comme avant.

<!-- ws: {type: hint} -->
<details><summary>Coup de pouce</summary>

- Une boucle sur ta liste de questions.
- Tu veux afficher le texte de la question, pas le tag : tu as repéré la bonne colonne à
  l'étape 2.
- Rappel du piège : la colonne n° 1 est la **deuxième**, puisqu'on compte à partir de 0.

</details>

## Étape 8 : Demander une réponse
<!-- ws: {type: exercise, id: demander-reponse} -->

<!-- ws:resume -->
- `input(...)` dans la boucle de l'étape 7
- proposer `a`, `b`, `c` dans le message
<!-- /ws:resume -->

**But :** après chaque question, le programme s'arrête et attend que tu tapes quelque chose.

**Où :** à l'intérieur de la boucle de l'étape 7.

Propose les trois choix dans ton message : `a` pour oui, `b` pour je ne sais pas, `c` pour non.

**C'est réussi si :** le programme marque une pause après chaque question et repart quand tu
appuies sur Entrée.

**Normal à cette étape :** le classement ne change pas, quoi que tu répondes : tes réponses ne
sont stockées nulle part. On règle ça à l'étape 10.

<!-- ws: {type: hint} -->
<details><summary>Coup de pouce</summary>

`input("...")` affiche un message, attend une saisie, et renvoie ce qui a été tapé. Stocke ce
résultat dans une variable.

</details>

## Étape 9 : Refuser les réponses invalides
<!-- ws: {type: exercise, id: refuser-invalide} -->

<!-- ws:resume -->
- `while` autour de la saisie
- une valeur de départ qui n'est pas valide
- `.lower()` pour accepter les majuscules
<!-- /ws:resume -->

**But :** si l'utilisateur tape autre chose que `a`, `b` ou `c`, on repose la question.

**Où :** à la place de ta ligne `input(...)` de l'étape 8.

**Le test à faire :** lance ton programme et tape `x`. Puis tape `A` en majuscule.

**C'est réussi si :** `x` fait reposer la question, et `A` est accepté comme `a`.

<!-- ws: {type: hint} -->
<details><summary>Coup de pouce</summary>

`while` signifie « tant que » :

```mermaid
flowchart LR
    A["poser la question"] --> B["lire ce qui est tape"]
    B --> C{"a, b ou c ?"}
    C -->|non| B
    C -->|oui| D["question suivante"]
```

- Pour que la boucle démarre, la variable doit déjà exister avant : donne-lui une valeur de départ
  qui n'est évidemment pas valide.
- `.lower()` appliqué à un texte le met en minuscules. Où faut-il le placer pour que `A` devienne
  `a` ?

</details>

## Étape 10 : Tes vraies réponses
<!-- ws: {type: exercise, id: vraies-reponses, points: 50} -->

<!-- ws:resume -->
- supprimer la liste écrite à la main
- `reponses = []` **avant** la boucle
- `if` / `elif` / `else` pour traduire la lettre en nombre
<!-- /ws:resume -->

**But :** remplacer les réponses provisoires de l'étape 3 par celles que tu tapes.

**Où :** dans la boucle des questions de l'étape 7, et juste avant elle.

Il faut traduire chaque lettre en nombre :

| Tu tapes | La liste reçoit |
| :-: | :-: |
| `a` | `1` |
| `b` | `0` |
| `c` | `-1` |

**Trois choses à faire :**

1. supprimer la liste écrite à la main à l'étape 3
2. créer une liste **vide** avant la boucle des questions
3. y ajouter le bon nombre après chaque réponse

**C'est réussi si :** le classement change quand tu changes tes réponses. Le test : relance ton
programme en répondant `c` à **toutes** les questions, tu dois obtenir un classement complètement
différent.

<!-- ws: {type: hint} -->
<details><summary>Coup de pouce</summary>

`if` / `elif` / `else` teste les conditions **dans l'ordre** et s'arrête à la première vraie :

```mermaid
flowchart TD
    A["la lettre tapee"] --> B{"est-ce a ?"}
    B -->|oui| C["ajouter 1"]
    B -->|non| D{"est-ce b ?"}
    D -->|oui| E["ajouter 0"]
    D -->|non| F["ajouter -1"]
```

Le dernier cas n'a pas besoin d'être testé : l'étape 9 a déjà éliminé tout ce qui n'est ni `a`,
ni `b`, ni `c`.

- `.append(...)` pour ajouter la valeur à ta liste, comme à l'étape 5.
- Attention : une liste vide créée **dans** la boucle est remise à zéro à chaque question. Il n'en
  resterait qu'une seule réponse.

</details>

## Ça y est

Une trentaine de lignes, et tu as un moteur de recommandation qui fonctionne. Il lit tes données,
te pose tes questions, et te répond avec les métiers qui te ressemblent le plus.

Rien de ce que tu as écrit n'est magique : tu as transformé du texte en listes, comparé deux
listes case par case, additionné des écarts et trié le résultat. C'est exactement ce que fait un
moteur de recommandation, en beaucoup plus gros.
