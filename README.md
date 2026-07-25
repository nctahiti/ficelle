# Ficelle

> *La ficelle du marionnettiste — invisible, essentielle, tendue entre celui qui guide et celui qui danse.*

**Ficelle** est un parseur auto-adaptatif pour LLMs. Le modèle apprend au parseur comment le lire — une seule fois, en un seul exemple. Le parseur devient la marionnette du modèle, animée par la ficelle du format qu'il a lui-même tissée.

---

## Principe

```
┌─────────────────────────────────────────┐
│           INITIALISATION (1 fois)        │
│                                          │
│  Parnasse → Modèle :                     │
│    « Structure ta réponse. Format libre. »│
│                                          │
│  Modèle → Ficelle :                      │
│    TAGS: poésie, navigation, mémoire      │
│    RÉSUMÉ: Le texte explore...            │
│                                          │
│  Ficelle → FormatProfile :               │
│    tagMarkers: ["TAGS:"]                  │
│    summaryMarkers: ["RÉSUMÉ:"]            │
│    tagDelim: ","                          │
└─────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────┐
│           UTILISATION (chaque appel)     │
│                                          │
│  raw → FormatParser.Parse(raw)           │
│        → tags, summary                   │
│                                          │
│  Aucune hypothèse — le modèle a choisi.  │
└─────────────────────────────────────────┘
```

## Architecture en couches

| Couche | Structure | Rôle |
|--------|-----------|------|
| **FormatProfile** | 6 champs | La structure apprise : marqueurs, délimiteurs, position |
| **FormatExtractor** | 1 méthode | Apprend le profil depuis un exemple de réponse |
| **FormatParser** | 1 méthode | Parse les réponses futures avec le profil appris |

## Intégration

```go
// Dans le Jardinier Parnasse — une seule fois, paresseusement
func (j *Jardinier) parseResponse(raw string) (tags, summary) {
    j.formatOnce.Do(j.learnFormat)  // 1 appel LLM, 1 fois

    if j.formatParser != nil {
        tags, summary = j.formatParser.Parse(raw)
        if success { return }
    }
    return ParseJardinierResponse(raw)  // fallback universel
}
```

## Généralisation

Ficelle n'est pas limité aux tags+résumés. Le même mécanisme s'applique à :

- **Geppetto** : outils, actions, navigation
- **Scanner** : rôle, patterns, décisions
- **Indexeur** : chunks, vecteurs, métadonnées

Chaque rôle a son propre `FormatProfile`, appris une fois, réutilisé indéfiniment. Un nouveau modèle arrive, il apprend son format en un appel.

## Taille

~150 lignes de Go. Zéro duplication. Le parseur universel `ParseJardinierResponse` reste en fallback.

---

*Ficelle — le parseur qui apprend à danser.*
