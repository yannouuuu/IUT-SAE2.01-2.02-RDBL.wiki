Toutes les classes métier sont dans `sae.transport.comparison.models`, sans aucune dépendance vers JavaFX.

---

## Vue d'ensemble

```
Plateforme
  ├── List<Ville>
  └── List<Trajet>
        ├── Ville départ / arrivée  → implémente Lieu (IUT)
        ├── Cout { PRIX, TEMPS, CO2 }
        └── ModaliteTransport

Voyageur
  ├── TypeCout (V1/V2) ou Map<TypeCout, Double> (V3)
  └── List<Voyage>
        └── List<Trajet>

HistoriqueManager → fichier .ser (sérialisation)
```

---

## `TypeCout`

```java
public enum TypeCout { CO2, TEMPS, PRIX }
```

Utilisé comme clé partout : dans `Cout`, dans les méthodes de tri/filtrage de `Plateforme`, dans les préférences de `Voyageur`.

---

## `Cout`

```java
public class Cout implements Serializable {
    private final Map<TypeCout, Double> valeurs;
    // Cout(prix, temps, co2)
    public double getValeur(TypeCout type) { ... }
}
```

Stocke les trois valeurs d'un trajet dans une `HashMap`. Chaque `Trajet` en a un.

---

## `Ville` et `Trajet`

`Ville` implémente `Lieu` (JAR IUT) et `Trajet` implémente `Connexion` (JAR IUT), ce qui les rend utilisables directement dans `MultiGrapheOrienteValue`. L'égalité de `Ville` est basée sur le nom.

```java
public class Trajet implements Connexion, Serializable {
    private final Lieu depart, arrivee;
    private final Cout cout;
    private final ModaliteTransport modalite;
}
```

---

## `Plateforme`

Le point central du modèle — elle stocke tout et expose les opérations de haut niveau.

| Méthode | Description |
|---------|-------------|
| `chargerDepuisTableau(String[])` | Parse les lignes CSV et peuple le réseau |
| `chargerDepuisCSV(String)` | Charge depuis un fichier |
| `filtrerParModalite(ModaliteTransport)` | Trajets d'un mode donné |
| `getTrajetsTries(TypeCout)` | Tri croissant par critère |
| `filtrerParBorne(List, TypeCout, double)` | Garde les trajets sous un seuil |
| `cheminExiste(String, String, ModaliteTransport)` | Vérifie une connexion directe |
| `getPointsInteret(List<Trajet>)` | Étapes clés d'un itinéraire (départ, arrivée, changements de mode) |
| `getTrajetsTriesParPreferences(Voyageur)` | Tri par score composite pondéré (V3) |

Le parsing valide que chaque ligne a 6 colonnes et que les coûts sont ≥ 0. Sinon : `DonneesInvalidesException`.

---

## `Voyage`

Liste immuable de `Trajet` représentant un chemin complet. Expose les totaux par critère.

```java
voyage.getCoutTotal(TypeCout.PRIX);  // somme des prix de tous les trajets
// toString() → "Lille → Crépy-en-Valois | Prix: 61.00€ | Temps: 155min | CO2: 3.60kg"
```

---

## `Voyageur`

```java
// V1/V2 — critère unique
Voyageur alice = new Voyageur("Alice", TypeCout.PRIX);

// V3 — poids relatifs (normalisés automatiquement)
Map<TypeCout, Double> poids = new EnumMap<>(TypeCout.class);
poids.put(TypeCout.PRIX, 2.0);
poids.put(TypeCout.TEMPS, 1.0);
poids.put(TypeCout.CO2, 0.5);
Voyageur bob = new Voyageur("Bob", poids);
// → PRIX ≈ 57%, TEMPS ≈ 28%, CO2 ≈ 14%
```

Le score composite utilisé pour le tri V3 : `Σ (poids[critère] × cout[critère])`.

---

*→ Suite : [[Format des Données CSV]]*
