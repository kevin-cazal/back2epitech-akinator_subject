# Si tu as le temps
<!-- ws: {type: chapter, topology: free} -->

Quatre pistes, dans l'ordre que tu veux. Aucune n'est obligatoire, et aucune ne bloque quoi que ce
soit.

## Un pourcentage plutôt qu'un écart
<!-- ws: {type: exercise, id: pourcentage, optional: true} -->

**But :** afficher un **pourcentage de correspondance** à la place de l'écart.

Attention, le pourcentage est **l'inverse** de l'écart : un écart de 0 doit donner 100 %.

**La question à te poser :** quel est l'écart maximum possible ? Il dépend de ton nombre de
questions.

**C'est réussi si :** ton premier métier affiche le plus gros pourcentage, et qu'aucun pourcentage
ne sort de l'intervalle 0 à 100.

## Les métiers les plus éloignés
<!-- ws: {type: exercise, id: plus-eloignes, optional: true} -->

**But :** afficher aussi les 5 métiers les plus **éloignés** de toi.

Les 25 métiers que tu as laissés de côté à l'étape 6 ne sont pas perdus : ils sont toujours dans
ta liste triée.

**C'est réussi si :** les 5 métiers affichés ont les écarts les plus grands, et qu'aucun d'eux
n'apparaît déjà dans ton top 5.

<!-- ws: {type: hint} -->
<details><summary>Coup de pouce</summary>

Tu sais déjà prendre les 5 premiers avec `[:5]`. Un nombre négatif entre les crochets compte à
partir de la fin.

</details>

## Numéroter les questions
<!-- ws: {type: exercise, id: numeroter, optional: true} -->

**But :** afficher `Question 3 sur 10` avant chaque question.

**C'est réussi si :** la première question est la n° 1 et non la n° 0, et si le total affiché est
bien ton nombre de questions.

## Poser les questions dans le désordre
<!-- ws: {type: exercise, id: ordre-aleatoire, optional: true} -->

**But :** poser les questions dans un ordre aléatoire.

C'est plus difficile qu'il n'y paraît, et c'est tout l'intérêt : si tu mélanges les questions,
elles ne correspondent plus aux colonnes de tes métiers, et ton classement devient faux sans
prévenir.

**La question à te poser :** comment garder le lien entre une question et sa colonne ?

**C'est réussi si :** l'ordre des questions change à chaque lancement, et que répondre la même
chose donne le même classement qu'avant, quel que soit l'ordre.

## Mémo

À garder sous les yeux pendant que tu codes.

### Les outils

| Outil | Ce qu'il fait |
| :--- | :--- |
| `open(fichier, encoding="utf-8-sig")` | ouvre un fichier |
| `csv.reader(...)` | lit un fichier CSV |
| `list(...)` | transforme en liste |
| `len(liste)` | nombre d'éléments |
| `range(n)` | les numéros de 0 à n-1 |
| `int(texte)` | transforme un texte en nombre |
| `abs(nombre)` | valeur absolue, la différence sans son signe |
| `liste.append(x)` | ajoute un élément à la fin |
| `liste.sort()` | trie la liste |
| `input(message)` | demande une saisie |
| `texte.lower()` | met en minuscules |
| `liste[0]` | le premier élément |
| `liste[1:]` | tous les éléments sauf le premier |
| `liste[:5]` | les 5 premiers éléments |

### Les structures

| Structure | À quoi ça sert |
| :--- | :--- |
| `for x in liste:` | répéter pour chaque élément d'une liste |
| `while condition:` | répéter tant que la condition est vraie |
| `if` / `elif` / `else` | choisir selon les cas |
| `print(...)` | afficher |

### Si ça plante

| Message | Ce que ça veut dire |
| :--- | :--- |
| `IndentationError` | un bloc est mal aligné : sélectionne les lignes et Tab / Maj+Tab. Ne mélange jamais tabulations et espaces |
| `TypeError: ... 'str' and 'int'` | tu compares un texte et un nombre : il manque un `int(...)` |
| `IndexError: list index out of range` | tu demandes un élément qui n'existe pas ; vérifie tes numéros |
| `KeyError` | souvent le caractère invisible en début de fichier : vérifie ton `encoding` |
| `FileNotFoundError` | le chemin du fichier est faux |
| Le programme ne demande rien | tu utilises encore la liste de l'étape 3 |
