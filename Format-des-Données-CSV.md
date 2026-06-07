L'application accepte deux types de fichiers d'entrée en CSV (séparateur `;`), correspondant aux deux phases du projet.

---

## Format 1 — Réseau de transport (V1 et V2)

Utilisé pour initialiser `Plateforme` via `chargerDepuisTableau()` ou `chargerDepuisCSV()`.

```
villeDépart;villeArrivée;modalité;prix(€);émissions(kgCO2e);durée(min)
```

### Colonnes

| # | Champ | Type | Unité | Contrainte |
|---|-------|------|-------|------------|
| 1 | `villeDépart` | `String` | — | Non vide |
| 2 | `villeArrivée` | `String` | — | Non vide |
| 3 | `modalité` | `String` | — | `TRAIN`, `AVION` ou `BUS` (insensible à la casse) |
| 4 | `prix` | `double` | € | ≥ 0 |
| 5 | `émissions` | `double` | kg CO₂e | ≥ 0 |
| 6 | `durée` | `double` | minutes | ≥ 0 |

### Exemple complet

```csv
Lille;Dunkerque;TRAIN;18;0.8;65
Dunkerque;Lille;TRAIN;18;0.8;65
Lille;Cambrai;TRAIN;14;0.7;55
Cambrai;Lille;TRAIN;14;0.7;55
Cambrai;Paris;TRAIN;35;1.8;95
Paris;Cambrai;TRAIN;35;1.8;95
Paris;Crépy-en-Valois;TRAIN;12;0.5;45
Crépy-en-Valois;Paris;TRAIN;12;0.5;45
Lille;Paris;TRAIN;55;2.4;60
Paris;Lille;TRAIN;55;2.4;60
Dunkerque;Cambrai;TRAIN;22;1.0;80
Cambrai;Dunkerque;TRAIN;22;1.0;80
Dunkerque;Crépy-en-Valois;TRAIN;45;2.0;150
Dunkerque;Cambrai;BUS;12;2.1;110
Cambrai;Crépy-en-Valois;BUS;18;2.8;130
Paris;Crépy-en-Valois;BUS;8;1.2;75
Lille;Paris;AVION;120;85.0;55
Dunkerque;Paris;AVION;110;80.0;50
```

> **Note :** Le réseau est **non orienté** dans le scénario du projet, mais les connexions retour sont **déclarées explicitement** (une ligne par sens). `Trajet` modélise une connexion **orientée**.

---

### Règles de validité

Le parseur (`Plateforme.chargerDepuisTableau()`) lève une `DonneesInvalidesException` dans les cas suivants :

```java
// Mauvais nombre de colonnes (≠ 6)
"Lille;Paris;TRAIN;55;2.4"  // → Exception

// Coût négatif
"Lille;Paris;TRAIN;-10;2.4;60"  // → Exception

// Modalité inconnue
"Lille;Paris;VELO;10;0;30"  // → IllegalArgumentException (valueOf)
```

---

## Format 2 — Coûts de correspondance (V2)

Introduit en **Version 2** pour modéliser le surcoût lié à un changement de moyen de transport au sein d'une même ville.

```
ville;transport1;transport2;durée(min);émissions(kgCO2e);prix(€)
```

> **Attention :** L'ordre des champs de coût est différent du format 1 — `durée` avant `prix`.

### Colonnes

| # | Champ | Type | Description |
|---|-------|------|-------------|
| 1 | `ville` | `String` | Ville où s'effectue la correspondance |
| 2 | `transport1` | `String` | Mode de départ (celui qu'on quitte) |
| 3 | `transport2` | `String` | Mode d'arrivée (celui qu'on prend) |
| 4 | `durée` | `double` | Temps d'attente / de transfert (min) |
| 5 | `émissions` | `double` | CO₂ du transfert (kg CO₂e) |
| 6 | `prix` | `double` | Coût du transfert (€) |

### Exemple

```csv
Lille;Train;Avion;130;0.1;20
Lille;Train;Bus;20;0;0
Lille;Avion;Bus;20;0;20
Paris;Train;Avion;20;0.1;20
Paris;Train;Bus;0;0;0
Paris;Avion;Bus;20;0;20
```

**Interprétation :** À Lille, passer d'un Train à un Avion coûte 130 minutes de transfert, 0.1 kg de CO₂ et 20 €. Ces coûts sont représentés comme des **arêtes de correspondance** dans le graphe V2 (même ville, deux sommets dupliqués différents).

---

## Utilisation dans le code

### Depuis un tableau (données embarquées)

```java
String[] data = {
    "Lille;Paris;TRAIN;55;2.4;60",
    "Paris;Lille;TRAIN;55;2.4;60"
};
Plateforme p = new Plateforme();
p.chargerDepuisTableau(data);
```

### Depuis un fichier CSV externe

```java
Plateforme p = new Plateforme();
try {
    p.chargerDepuisCSV("src/test/resources/reseau.csv");
} catch (DonneesInvalidesException e) {
    System.err.println(e.getMessage());
}
```

---

## Emplacement des fichiers CSV dans le projet

```
src/test/resources/       ← Fichiers CSV utilisés dans les tests JUnit
docs/graphes/             ← Données CSV du scénario du rapport Graphes
```

---

*→ Suite : [[Algorithme & Graphes]]*
