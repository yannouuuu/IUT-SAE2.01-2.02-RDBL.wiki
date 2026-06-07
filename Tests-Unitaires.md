Le projet utilise **JUnit Jupiter 5**. Les tests couvrent `Plateforme`, `Voyageur`, `Voyage` et `HistoriqueManager`.

---

## Lancer les tests

```bash
mvn test
```

Les rapports XML sont dans `target/surefire-reports/`.

---

## Structure

```
src/test/
├── java/sae/transport/comparison/
│   ├── models/
│   │   ├── PlateformeTest.java
│   │   ├── VoyageurTest.java
│   │   ├── VoyageTest.java
│   │   └── HistoriqueManagerTest.java
│   └── graphs/
│       └── GraphesTest.java
└── resources/
    └── reseau_test.csv
```

---

## Scénarios couverts

### `PlateformeTest`

| Test | Ce qu'il vérifie |
|------|-----------------|
| `chargerDepuisTableau_OK` | Chargement nominal |
| `chargerDepuisTableau_colonneManquante` | `DonneesInvalidesException` si < 6 colonnes |
| `chargerDepuisTableau_coutNegatif` | `DonneesInvalidesException` si prix < 0 |
| `filtrerParModalite_TRAIN` | Uniquement les trajets TRAIN |
| `getTrajetsTries_parPrix` | Ordre croissant respecté |
| `filtrerParBorne_maxPrix` | Aucun trajet au-dessus de la borne |
| `cheminExiste_OK` / `_villeInexistante` | Connexion directe / `AucunCheminException` |
| `getPointsInteret_avecChangement` | Détection des correspondances |

### `VoyageurTest`

| Test | Ce qu'il vérifie |
|------|-----------------|
| `constructeurV1_criterePrix` | `getTypeCout()` → `PRIX` |
| `constructeurV3_preferencesNormalisees` | Somme des poids = 1.0 |
| `calculerCoutComposite_coherent` | Score composite correct |
| `ajouterVoyage_historique` | Voyage présent dans l'historique |

### `HistoriqueManagerTest`

| Test | Ce qu'il vérifie |
|------|-----------------|
| `sauvegarder_puis_charger` | Round-trip sans perte |
| `charger_fichierAbsent` | Liste vide retournée |
| `ajouterEtSauvegarder_accumule` | Persistance cumulative |

---

## Exemple

```java
@Test
void chargerDepuisTableau_coutNegatif_leveException() {
    Plateforme p = new Plateforme();
    assertThrows(DonneesInvalidesException.class, () ->
        p.chargerDepuisTableau(new String[]{ "Lille;Paris;TRAIN;-10;2.4;60" })
    );
}
```

Chaque test instancie ses propres objets — pas de state partagé. Les fichiers temporaires pour `HistoriqueManagerTest` sont nettoyés avec `@AfterEach`.

---

*→ Suite : [[Versions du Projet]]*
