## La bibliothèque IUT : `sae-s2-2026.jar`

| Élément | Rôle |
|---------|------|
| `Lieu` | Interface — sommet du graphe |
| `Connexion` | Interface — arête (trajet) |
| `ModaliteTransport` | Enum : `TRAIN`, `AVION`, `BUS` |
| `MultiGrapheOrienteValue` | Graphe orienté valué |
| `AlgorithmeKPCC` | Calcul des k plus courts chemins |
| `Chemin` | Résultat : liste d'arêtes + poids total |

`Ville` implémente `Lieu`, `Trajet` implémente `Connexion` — ils s'intègrent directement dans le graphe.

---

## Version 1 — Graphe mono-modal (`GraphesV1`)

Un seul mode de transport (TRAIN), 5 sommets, 13 arêtes orientées.

**Scénario :** Lille → Crépy-en-Valois, TRAIN, critère PRIX, k = 4

```java
List<Chemin> chemins = AlgorithmeKPCC.kpcc(graphe, lille, crepy, 4);
```

**Résultat :**
```
Itinéraire 1 - 61 € - Lille -> Cambrai -> Paris -> Crépy-en-Valois
Itinéraire 2 - 67 € - Lille -> Paris -> Crépy-en-Valois
Itinéraire 3 - 81 € - Lille -> Dunkerque -> Cambrai -> Paris -> Crépy-en-Valois
Itinéraire 4 - 83 € - Lille -> Dunkerque -> Crépy-en-Valois
```

---

## Version 2 — Graphe multi-modal avec sommets dupliqués (`GraphesV2`)

### Le principe

En multi-modal, changer de mode dans une ville a un coût. Pour modéliser ça, chaque ville est **éclatée** en autant de sommets que de modes disponibles :

```
Lille → Lille_TRAIN / Lille_AVION / Lille_BUS
```

- **Arêtes de transport** : entre deux villes, même mode
```
Lille_TRAIN ──55€──► Paris_TRAIN
```
- **Arêtes de correspondance** : même ville, mode différent
```
Lille_TRAIN ──20€──► Lille_AVION
Lille_TRAIN ──0€───► Lille_BUS
```

### Calcul

La destination peut être atteinte par plusieurs modes → on lance un KPCC par sommet-destination et on fusionne :

```java
List<Chemin> versCrepyTrain = AlgorithmeKPCC.kpcc(graphe, lilleTrain, crepyTrain, 4);
List<Chemin> versCrepyBus   = AlgorithmeKPCC.kpcc(graphe, lilleTrain, crepyBus,   4);

List<Chemin> tous = new ArrayList<>();
tous.addAll(versCrepyTrain);
tous.addAll(versCrepyBus);
trierParPoidsAscendant(tous);
List<Chemin> top4 = garderLesK(tous, 4);
```

**Résultat :**
```
Itinéraire 1 — 69 € — Lille (TRAIN) → Cambrai (TRAIN) → [corresp. TRAIN→BUS] → Crépy (BUS)
Itinéraire 2 — 73 € — Lille (TRAIN) → Paris (TRAIN) → Crépy (BUS)
Itinéraire 3 — 73 € — Lille (TRAIN) → Paris (TRAIN) → Crépy (TRAIN)
Itinéraire 4 — 75 € — Lille (TRAIN) → Cambrai (TRAIN) → Paris (TRAIN) → Crépy (BUS)
```

---

## Tri manuel

Exigence SAE : pas de `Collections.sort()`. Le tri est un tri par sélection classique :

```java
private static void trierParPoidsAscendant(List<Chemin> chemins) {
    for (int i = 0; i < chemins.size() - 1; i++) {
        int indexMin = i;
        for (int j = i + 1; j < chemins.size(); j++) {
            if (chemins.get(j).poids() < chemins.get(indexMin).poids())
                indexMin = j;
        }
        Chemin tmp = chemins.get(i);
        chemins.set(i, chemins.get(indexMin));
        chemins.set(indexMin, tmp);
    }
}
```

---

## V1 vs V2 — résumé

| Aspect | V1 | V2 |
|--------|----|----|
| Modalités | 1 (TRAIN) | TRAIN, AVION, BUS |
| Sommets | 1 par ville | 1 par (ville × mode) |
| Correspondances | Non | Oui, avec coût |
| Appels KPCC | 1 | N (un par mode de la destination) |

---

*→ Suite : [[Interface IHM JavaFX]]*
