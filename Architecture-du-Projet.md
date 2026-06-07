## Structure des dossiers

```
IUT-SAE2.01-2.02/
│
├── pom.xml                                   ← Config Maven
├── lib/                                      ← JARs locaux (hors Maven Central)
│   ├── sae-s2-2026.jar                       ← Algo KPCC fourni par l'IUT
│   ├── jgrapht-core-1.5.1.jar
│   └── jheaps-0.14.jar
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   ├── module-info.java
│   │   │   └── sae/transport/comparison/
│   │   │       ├── AppFX.java                ← Point d'entrée GUI
│   │   │       ├── AppTerminal.java          ← Point d'entrée CLI
│   │   │       ├── controllers/
│   │   │       ├── models/
│   │   │       ├── views/
│   │   │       ├── graphs/
│   │   │       └── exceptions/
│   │   └── resources/
│   │       └── sae/transport/comparison/     ← Fichiers FXML
│   │
│   └── test/
│       ├── java/                             ← Tests JUnit 5
│       └── resources/                        ← CSV de test
│
├── docs/
│   ├── graphes/                              ← Données CSV + rapports
│   ├── ihm/                                  ← Maquettes
│   └── poo/                                  ← Diagrammes UML
│
└── target/                                   ← Généré par Maven — ne pas commiter
```

---

## Packages Java

### `models/`

| Classe | Rôle |
|--------|------|
| `Plateforme` | Stocke villes + trajets, parsing CSV, filtrage, tri |
| `Trajet` | Connexion entre deux villes (implémente `Connexion` IUT) |
| `Ville` | Sommet du graphe (implémente `Lieu` IUT) |
| `Cout` | Conteneur prix/temps/CO₂ |
| `TypeCout` | Enum : `PRIX`, `TEMPS`, `CO2` |
| `Voyage` | Itinéraire complet = liste de `Trajet` |
| `Voyageur` | Profil utilisateur : critère(s), préférences (V3), historique |
| `HistoriqueManager` | Persistance via sérialisation Java |

### `graphs/`

| Classe | Rôle |
|--------|------|
| `GraphesV1` | Graphe mono-modal (TRAIN) — prototype V1 |
| `GraphesV2` | Graphe multi-modal avec sommets dupliqués — prototype V2 |

Chacune a un `main()` autonome pour tester l'algo sans passer par l'IHM.

### `exceptions/`

| Exception | Déclenchée quand |
|-----------|-----------------|
| `DonneesInvalidesException` | CSV malformé (colonnes manquantes, coût négatif, modalité inconnue) |
| `AucunCheminException` | Aucun itinéraire entre deux villes pour une modalité donnée |

---

## Dépendances

| Bibliothèque | Version | Via |
|-------------|---------|-----|
| JavaFX Controls / FXML / Graphics | 21.0.7 | Maven |
| JUnit Jupiter | 5.10.0 | Maven (test) |
| `sae-s2-2026.jar` | 2026 | `lib/` local |
| `jgrapht-core` | 1.5.1 | `lib/` local |
| `jheaps` | 0.14 | `lib/` local |

> `sae-s2-2026.jar` et JGraphT ne sont pas sur Maven Central, donc référencés via `<systemPath>` dans le `pom.xml`.

---

## Conventions

- Javadoc sur toutes les classes et méthodes publiques
- Tris implémentés manuellement (exigence SAE — pas de `Collections.sort()`)
- Classes persistées implémentent `Serializable`
- `models/` sans aucune dépendance vers JavaFX

---

*→ Suite : [[Modèle de Données]]*
