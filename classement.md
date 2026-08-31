# Le classement

Ton calcul marche pour un métier. Deux étapes pour qu'il marche pour tous, et pour qu'il en sorte
une recommandation.

## Étape 5 : L'écart avec tous les métiers
<!-- ws: {type: exercise, id: ecart-tous} -->

<!-- ws:resume -->
- entourer le calcul de l'étape 4 par une boucle sur les métiers
- `resultats = []` avant la boucle, `.append(...)` dedans
- `ecart` repart de 0 à chaque métier
<!-- /ws:resume -->

**Tu as déjà écrit le plus dur.** Ton calcul fonctionne pour un métier ; il faut maintenant le
faire pour tous les autres.

**La question à te poser :** qu'est-ce qui change d'un métier à l'autre, et qu'est-ce qui reste
identique ?

**But :** obtenir une liste contenant, pour chaque métier, son écart **et** son nom.

**Où :** rien à ajouter à la fin, tu transformes sur place le calcul de l'étape 4.

**Nouvel outil : `.append()`, pour construire une liste petit à petit.**

`[]` crée une liste **vide**, `.append(...)` y ajoute un élément à la fin :

| Ce qu'on écrit | Ce que la liste contient ensuite |
| :--- | :--- |
| `ma_liste = []` | `[]` |
| `ma_liste.append("a")` | `["a"]` |
| `ma_liste.append("b")` | `["a", "b"]` |
| `ma_liste.append("c")` | `["a", "b", "c"]` |

Crée ta liste vide **avant** la boucle, et ajoute-lui un élément à chaque tour.

**Affiche pour vérifier :** le nombre de résultats, puis le premier.

**Exemple :**

```
30 resultats
[4, 'Ingenieur IA/ML']
```

**C'est réussi si :** le nombre de résultats est égal à ton nombre de métiers.

<!-- ws: {type: hint} -->
<details><summary>Coup de pouce</summary>

Entoure ton calcul de l'étape 4 par une boucle qui passe sur chaque métier :

```
etape 4                    etape 5
-----------------          ----------------------------
calcul de l'ecart          pour chaque metier :
                               calcul de l'ecart
                               stocker le resultat
```

Pour décaler un bloc entier : sélectionne les lignes et appuie sur **Tab**. `Maj+Tab` les ramène
vers la gauche. Ça marche dans la plupart des éditeurs.

Tu obtiens **une boucle dans une boucle**. Un exemple, sans rapport avec ton programme :

```python
for lettre in ["A", "B", "C"]:
    for chiffre in [1, 2]:
        print(lettre, chiffre)
```

affiche :

```
A 1
A 2
B 1
B 2
C 1
C 2
```

**La boucle du dessous fait tous ses tours pour chaque tour de celle du dessus.** Chez toi : celle
du dessus parcourt les métiers, celle du dessous parcourt les tags.

- `ecart` doit **repartir de 0** à chaque nouveau métier. Où faut-il le remettre à zéro ?
- Stocke l'écart et le nom ensemble dans une petite liste à deux éléments. **Réfléchis à
  l'ordre** : ça aura son importance à l'étape suivante.

</details>

## Étape 6 : Le classement
<!-- ws: {type: exercise, id: classement, points: 50} -->

<!-- ws:resume -->
- `.sort()` sur tes résultats
- `[:5]` pour n'en garder que 5
- l'écart est un score à l'envers : le plus petit gagne
<!-- /ws:resume -->

**But :** trier tes résultats et n'afficher que les 5 meilleurs.

**Où :** à la fin, après ta boucle de l'étape 5.

**Le point à comprendre avant de coder :** l'écart est un score **à l'envers**. Plus il est
**petit**, plus le métier te ressemble.

**Donc : faut-il trier du plus grand au plus petit, ou l'inverse ?**

**Exemple :**

```
Les metiers qui te ressemblent le plus :
Ingenieur IA/ML - ecart : 4
Data scientist - ecart : 6
Data scientist sante - ecart : 6
Developpeur full-stack - ecart : 6
Expert Big Data - ecart : 6
```

**C'est réussi si :** exactement 5 métiers s'affichent, et si les écarts vont **du plus petit au
plus grand**.

Si ce sont les plus **grands** écarts, ton tri est à l'envers.

**Ton programme est complet.** Il ne lui manque plus qu'à te poser les questions pour de vrai.
C'est le deuxième point de rendez-vous de l'atelier : annonce ton métier n° 1 à voix haute.

<!-- ws: {type: hint} -->
<details><summary>Coup de pouce</summary>

`.sort()` trie une liste sur place :

```
avant   [[8, 'B'], [4, 'A'], [6, 'C']]
                    |  .sort()
apres   [[4, 'A'], [6, 'C'], [8, 'B']]
```

C'est le **premier élément** de chaque liste qui décide. D'où l'ordre choisi à l'étape 5.

`.sort()` range du plus petit au plus grand. Si c'est ce que tu veux, tu n'as rien de plus à
écrire.

Des crochets contenant `:5` gardent les 5 premiers :

| numéro | 0 | 1 | 2 | 3 | 4 | 5 | ... |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `[:5]` | 🟩 | 🟩 | 🟩 | 🟩 | 🟩 | 🟦 | 🟦 |

Tu connais déjà `[1:]` depuis l'étape 1. Le deux-points est la coupure, et **le chiffre est du
côté où on coupe**.

</details>
