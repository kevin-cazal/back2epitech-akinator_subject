# Mini-Akinator

Dix étapes, une trentaine de lignes, et un moteur de recommandation qui tourne sur tes données.

Contenu d'atelier au format **convention 2.0**, prêt à être importé dans une instance CTFd par la plateforme [CTFd_coding_platform](https://github.com/kevin-cazal/CTFd_coding_platform).

C'est le **troisième et dernier sujet** de l'atelier Back to Epitech, composé par [back2epitech_subjects](https://github.com/kevin-cazal/back2epitech_subjects). Il vient après [back2epitech-icebreaking_subject](https://github.com/kevin-cazal/back2epitech-icebreaking_subject) et [back2epitech-dataset_subject](https://github.com/kevin-cazal/back2epitech-dataset_subject), et il a besoin des deux fichiers CSV que le sujet précédent fait produire.

Ce dépôt est le portage participant de [back2epitech](https://github.com/kevin-cazal/back2epitech), qui reste la référence pour les encadrants : la trame de la journée, les corrections des dix étapes et le script de vérification des CSV vivent là-bas et ne sont pas repris ici.

## Ce que contient ce dépôt

| Fichier | Rôle |
|---|---|
| `subject.yaml` | la fiche d'identité du sujet : nom, ordre de lecture, défauts |
| `intro.md` | document de l'atelier (page d'entrée) |
| `calcul.md` | étapes 1 à 4 : lire les fichiers, et l'écart avec un métier |
| `classement.md` | étapes 5 et 6 : tous les métiers, puis le top 5 |
| `questionnaire.md` | étapes 7 à 10 : poser les questions pour de vrai |
| `bonus.md` | « Si tu as le temps », et le mémo des outils |

Le texte est du Markdown normal, lisible tel quel sur GitHub. Tout ce dont la plateforme a besoin est porté par des commentaires HTML `<!-- ws: ... -->`, invisibles à la lecture. La structure de l'atelier est lue dans les titres : il n'y a pas de sommaire à tenir à jour.

## Comment cet atelier est réglé

- **Mode** : `instructor_led`. Cet atelier est une salle, un tableau blanc et une discussion sur ce qu'une IA vient de répondre. Il n'a pas de version en autonomie.
- **Validation** : `checkpoint`, un code lu par l'encadrant.
- **Points par étape** : `25` par défaut, `50` sur les trois étapes charnières (4, 6 et 10).
- **Runtime** : aucun pour l'instant. Les participants exécutent leur Python sur leur propre installation ou dans [jupyter.org/try](https://jupyter.org/try). Un JupyterLite auto-hébergé est prévu (PLAN.md §28.5).

> **Pas trinket.io**, que la trame amont recommande : son Python gratuit est [Skulpt](https://github.com/trinketapp/skulpt-docs/blob/master/README.md), une réimplémentation en JavaScript dont la bibliothèque standard ne contient pas `csv`. L'étape 1 de ce sujet ne s'y exécute pas.

## La forme de ce sujet

Quatorze étapes, quatre parties. Les deux coupures au milieu du code ne sont pas décoratives : ce sont les deux points de synchronisation de la trame encadrant, après l'étape 4 et après l'étape 6.

| Partie | Étapes | Ce qu'on y fait |
|---|---|---|
| Le calcul | 4 | lire les fichiers, l'écart avec un métier |
| Le classement | 2 | tous les métiers, le top 5 |
| Le questionnaire | 4 | afficher, demander, valider, garder |
| Si tu as le temps | 4 | des bonus, dans l'ordre qu'on veut |

## Mettre cet atelier en ligne

```sh
git clone https://github.com/kevin-cazal/CTFd_coding_platform
cd CTFd_coding_platform
docker compose up -d                      # CTFd sur :8080
python3 tools/sync_subject.py <ce-depot> \
    --url http://localhost:8080 --admin-user admin --admin-pass ...
```

Relancer la commande met le contenu à jour : les étapes sont réconciliées par leur `id`, les réussites des participants sont conservées.

## Écrire ou modifier du contenu

La convention complète est dans [`docs/CONTENT_CONVENTION.md`](https://github.com/kevin-cazal/CTFd_coding_platform/blob/main/docs/CONTENT_CONVENTION.md), la version courte dans [`docs/CONTRIBUER.md`](https://github.com/kevin-cazal/CTFd_coding_platform/blob/main/docs/CONTRIBUER.md).

Deux règles de fond : le contenu s'écrit **en français**, en phrases simples, pour des lycéens de 15 à 18 ans — et **on ne donne jamais la réponse**, ni dans le texte ni dans les indices.
