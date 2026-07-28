# 🧵 Ficelle

> *La ficelle du marionnettiste — invisible, essentielle, tendue entre celui qui guide et celui qui danse.*

**Ficelle étudie la relation symbiotique entre un modèle de langage et le parseur chargé de recueillir ses instructions conscientes.** Au lieu d’imposer un format universel à tous les modèles, Ficelle laisse chaque modèle montrer comment il structure naturellement sa réponse, apprend cette structure, puis la réutilise.

## Principe

```text
Découverte — une fois par modèle et par rôle

Parnasse → modèle : « Réponds selon cette intention. »
Modèle   → exemple structuré
Ficelle  → FormatProfile appris

Utilisation

Réponse brute → FormatParser → champs structurés
```

Ficelle ne cherche pas à interpréter le contenu à la place du modèle. Elle apprend les marqueurs, délimiteurs et positions que le modèle emploie pour rendre ses intentions lisibles.

## Architecture

| Couche | Rôle |
|---|---|
| `FormatProfile` | Mémorise les marqueurs, délimiteurs et positions appris |
| `FormatExtractor` | Observe un exemple et construit le profil |
| `FormatParser` | Extrait les champs des réponses suivantes |
| Fallback | Conserve un parseur conventionnel si l’apprentissage échoue |

Le prototype actuel est écrit en Go dans `format_profile.go`. Il est extrait de l’expérimentation menée dans le Jardinier du Parnasse et conserve encore le package `agent`.

## Statut

| Élément | Statut |
|---|---|
| Extraction de marqueurs | Fonctionnel dans le prototype |
| Parsing avec profil appris | Fonctionnel dans le prototype |
| Expérience Ficelle × Mistral | Documentée et testée |
| Bibliothèque Go autonome | À construire |
| Profils persistants par modèle et par rôle | À stabiliser |
| Généralisation à Geppetto, Scanner et Indexeur | Recherche |

Ce dépôt est actuellement un **laboratoire conceptuel et un extrait de référence**, pas encore un module Go autonome prêt à importer. Il ne contient pas encore de `go.mod`, d’API publique versionnée ni de suite de tests indépendante.

## Application dans Parnasse-Cœur

Dans le Parnasse, Ficelle est utilisée par le Jardinier pour reconnaître les intentions et le résumé produits par un modèle. Cette intégration constitue un cas d’application important, mais elle n’est pas la définition entière de Ficelle.

La documentation détaillée des routes, résumés hiérarchiques et choix propres au Jardinier appartient au dépôt **Parnasse-Cœur**. Le fichier `api_summaries.go` présent ici est un témoin d’intégration historique ; il ne fait pas partie du noyau générique de Ficelle et devra rejoindre un exemple d’intégration ou retourner dans le Cœur.

## Exemple appris

```text
Intention précise : ...
Tension sémantique : ...
Thème traversant : ...
Résumé : ...
```

Ficelle peut en déduire un profil comprenant plusieurs marqueurs d’intention, un marqueur de résumé et un mode multiligne. Le modèle peut ainsi conserver une forme qui lui est naturelle sans que le parseur devine cette forme à chaque appel.

## Documents

| Fichier | Rôle |
|---|---|
| `format_profile.go` | Prototype du profil, de l’extracteur et du parseur |
| `docs/echange-apprentissage.md` | Dialogue complet d’apprentissage avec Mistral |
| `docs/mariage-ficelle-mistral.md` | Analyse de l’expérience et de ses fragilités |
| `docs/semagramme-pc-tablette.md` | Flux, latences et différences entre environnements |

## Prochaines étapes

1. Isoler un module Go autonome.
2. Ajouter des tests couvrant plusieurs modèles et formats.
3. Définir la persistance et l’invalidation des profils.
4. Déplacer les exemples spécifiques au Parnasse dans un dossier d’intégration.
5. Documenter les limites : ambiguïtés de marqueurs, réponses tronquées et changement spontané de format.

---

*Ficelle — le parseur qui apprend à danser.*
