# Mariage Ficelle × Mistral — Échange complet

*25 juillet 2026 — PC localhost, Mistral 7B Q4_K_M*

Cet échange montre le dialogue d'apprentissage entre Ficelle (le parseur)
et Mistral (le LLM). Le modèle CHOISIT son format, le parseur l'apprend.
Une seule fois, au premier enrichissement.

---

## Étape 1 : La demande (prompt de découverte)

**Envoyé par** : `Jardinier.learnFormat()` — 1 401 caractères

```
Tu analyses des notes produites par reconnaissance d'écriture manuscrite (ML Kit).
Le contenu peut prendre trois formes. Adapte-toi :

1. TEXTE LIBRE — phrases normales.
   → Analyse sémantique classique.

2. ANCRES MDM — @mot ou @'mot{5s/120p} où :
   @ = ancre sémantique, le mot reconnu par ML Kit
   Plusieurs ancres forment un CHAMP SÉMANTIQUE — une esquisse de pensée.

3. SIGNAL FAIBLE — très court, fragments.
   → Formule une hypothèse minimale sans inventer.

RÈGLE ABSOLUE : ne JAMAIS inventer de contenu externe.

Circonscris cette note en trois intentions, de la plus précise à la plus générale,
suivies d'un résumé.

Format EXACT: intention précise, tension sémantique, thème traversant || résumé en deux ou trois phrases

Rien d'autre.

le geste de l'écriture manuscrite comme une trace poétique entre la pensée et le papier
```

**Log Cœur** :
```
[Provider] Ollama → http://localhost:11434 (model=mistral, 1401 chars prompt)
[Provider] Ollama ✓ 7s — 300 chars réponse
```

---

## Étape 2 : La réponse (Mistral choisit son format)

```
Intention précise : Analyse des ancreurs MDM pour identifier les mots clés
sémantiques et les liens entre eux dans chaque champ sémantique.

Tension sémantique : Détecter les relations et interactions entre les concepts
identifiés par les ancreurs MDM.

Thème traversant : Analyse de la structure de la pensée à travers l'écriture
manuscrite comme une trace poétique.

Résumé : L'écriture manuscrite est analysée comme un processus de reconnaissance
de formes où les ancres MDM capturent les mots clés et leurs relations sémantiques,
révélant ainsi la structure de la pensée qui se déploie à travers le geste d'écriture.
```

---

## Étape 3 : Ficelle apprend

**Log Cœur** :
```
[Jardinier] format appris de mistral:
  tags=[Intention précise : Tension sémantique : Thème traversant :]
  résumé=[Résumé :]
  multiligne=true
```

**Profil résultant** (JSON) :
```json
{
  "model": "mistral",
  "tagMarkers": [
    "Intention précise :",
    "Tension sémantique :",
    "Thème traversant :"
  ],
  "summaryMarkers": ["Résumé :"],
  "tagMultiline": true,
  "tagDelimiter": "\n"
}
```

---

## Étape 4 : Premier enrichissement réel

**Prompt** (identique structurellement, contenu différent) :

```
[...même préambule MDM...]

@Capitaine @ficelle @danse @miroir @pensee @marionnette
```

**Log Cœur** :
```
[Provider] Ollama → http://localhost:11434 (model=mistral, 874 chars prompt)
```

**Réponse** (Mistral, format identique à l'apprentissage) :

```
Intention précise : Analyse de la relation entre le capitaine, le miroir,
la pensée et la ficelle dans un contexte de marionnette et de danse.

Tension sémantique : Tension entre le contrôle (capitaine, ficelle) et
la liberté (danse, pensée).

Thème traversant : La marionnette comme métaphore de la relation entre
le créateur et sa création.

Résumé : La note suggère une intrigue théâtrale mettant en scène des
personnages contrôlés par des forces extérieures, tels que le capitaine
et la ficelle, dans un contexte de pensée et de danse.
```

---

## Résultat final

**Log Cœur** :
```
[Jardinier] note ... ("Ficelle v4"): 3 tags, 1 sections résumées
[Jardinier] bloc Test Jardinier enrichi (régime=direct): 3 tags, résumé 239 chars
```

**condensed_desc sauvegardé** dans le `.txt` :
```
La note suggère une intrigue théâtrale mettant en scène des personnages
contrôlés par des forces extérieures, tels que le capitaine et la ficelle,
dans un contexte de pensée et de danse.
```

---

## Fragilités identifiées

| Friction | Cause | Statut |
|----------|-------|--------|
| Cold start tablette | 1er appel Mistral = 23s via adb reverse → timeout/garbage | ✅ Direct HTTP fixe la latence |
| `max_tokens=0` | Registre par défaut → Mistral génère 5000 chars | ✅ Fixé à 200 |
| Tags dupliqués | FormatParser multilingue capturait 2× | ✅ Fixé (matched flag) |
| Prompt découverte ≠ enrichissement | Mistral promet `TAGS:` mais produit `Intention précise :` | ✅ Prompt identique |
| net/http Go vs curl Android | Même prompt, réponse différente | ⚠️ À investiguer |
| Synthèse bloc : prompt template visible | Ancien prompt `@tag` parfois dans le résumé | ⚠️ Prompt Markdown déployé |
| Étagère metadata manquante | PC data path incomplet | ⚠️ Données, pas code |
