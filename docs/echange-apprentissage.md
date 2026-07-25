# Échange d'apprentissage — Ficelle × Mistral

*25 juillet 2026, PC localhost*

## Acte 1 : La question (prompt de découverte)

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

*1 401 caractères · Mistral 7B Q4_K_M · 7 secondes*

---

## Acte 2 : La réponse (Mistral)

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

*~300 caractères · 7 secondes*

---

## Acte 3 : L'apprentissage (Ficelle)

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

## Acte 4 : L'enrichissement (même format, contenu réel)

**Prompt** (identique au précédent, mais avec le contenu de la note) :

```
[...même préambule MDM...]

@Capitaine @miroir @pensee @ficelle @marionnette @danse
```

**Réponse** (Mistral, avec le format appris) :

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

**Résultat** : 3 tags extraits, condensed_desc sauvegardé, bloc enrichi.

---

## Ce qui s'est passé

1. Ficelle a demandé à Mistral : « Comment structures-tu ta réponse ? »
2. Mistral a répondu avec son format naturel : `Intention précise :` / `Tension sémantique :` / `Thème traversant :` / `Résumé :`
3. Ficelle a mémorisé ces marqueurs
4. Pour chaque note future, Ficelle parse la réponse avec ces marqueurs
5. Plus jamais besoin de deviner le format — le modèle l'a choisi
