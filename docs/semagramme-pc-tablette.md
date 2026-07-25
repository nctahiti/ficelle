# Sémagramme Ficelle — PC vs Tablette

*25 juillet 2026 — Mesure des flux de tokens et de prompts*

## Pipeline mesuré

```
Note créée → Jardinier.enrich()
  ├─ [1] learnFormat()        → discovery prompt → Ollama → format appris
  ├─ [2] buildTagPrompt()     → enrich prompt    → Ollama → tags + résumé
  └─ [3] enrichBloc()         → bloc prompt      → Ollama → bloc tags + résumé
```

---

## PC (localhost, Mistral 7B Q4_K_M, Ollama direct)

| Étape | Prompt (chars) | Réponse (chars) | Latence | Tokens estimés |
|-------|---------------|-----------------|---------|---------------|
| [1] Discovery | 1 401 | ~300 | 7s | ~150 entrée / ~40 sortie |
| [2] Enrich note | 874 | ~250 | 3s | ~120 entrée / ~35 sortie |
| [3] Bloc | 624 | ~400 | 3s | ~80 entrée / ~50 sortie |
| **Total** | **2 899** | **~950** | **13s** | **~350 entrée / ~125 sortie** |

### Format appris

```
tags=[Intention précise : Tension sémantique : Thème traversant :]
résumé=[Résumé :]
multiligne=true
```

### Résultat

```
condensed_desc: « La note suggère une intrigue théâtrale mettant en scène
des personnages contrôlés par des forces extérieures, tels que le capitaine
et la ficelle, dans un contexte de pensée et de danse. »
```

✅ 3 tags, résumé cohérent, bloc enrichi (3 tags, 239 chars)

---

## Tablette (NoteAir5C, Mistral via adb reverse)

| Étape | Prompt (chars) | Réponse (chars) | Latence | Notes |
|-------|---------------|-----------------|---------|-------|
| [1] Discovery | 1 401 | — | 23s (cold) | « The following is a conversation... » → échec |
| [2] Enrich | non appelé | — | — | Abandon après échec discovery |

### Problème identifié

Le **premier appel** (cold start) via adb reverse + Mistral prend 23s et produit
une réponse hors format. Les appels suivants fonctionnent (test direct : 5-10s).

### Cause probable

- Cold start Ollama : chargement du modèle Mistral (4.4 Go) au premier appel
- adb reverse ajoute ~50-100ms de latence par requête
- Le premier appel timeout partiellement → réponse tronquée → garbage

### Solution

Pre-warm Mistral avant le premier enrichissement :

```go
// Dans Start() ou learnFormat() :
go func() {
    j.provider.Generate("Dis OK.", j.settings()) // pre-warm
}()
```

---

## Ratio PC / Tablette

| Métrique | PC | Tablette | Ratio |
|----------|-----|----------|-------|
| Discovery (1er appel) | 7s | 23s | 3.3× |
| Enrich (appel suivant) | 3s | 5-10s | 2-3× |
| Tokens/s (entrée) | ~50 t/s | ~15 t/s | 3.3× |
| Taux de succès format | 100% | 0% (cold) | — |

---

## Recommandations

1. **Pre-warm Mistral** au démarrage du Cœur (1 appel court)
2. **Timeout généreux** pour le 1er appel (≥30s)
3. **Retry** si `learnFormat` échoue (max 2 tentatives)
4. **Fallback** vers `ParseJardinierResponse` si le format n'est pas appris
