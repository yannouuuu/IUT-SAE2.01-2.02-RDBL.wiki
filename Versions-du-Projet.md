Le projet a été développé en **3 versions progressives**, chacune ajoutant une couche de complexité fonctionnelle. Cette page retrace l'évolution des fonctionnalités et des choix techniques à chaque étape.

---

## Vue d'ensemble

```
V1 ──────────────────────────────────────►
   Réseau mono-modal, critère unique, graphe simple

     V2 ──────────────────────────────────►
        Multi-modal, coûts de correspondance,
        sommets dupliqués

           V3 ───────────────────────────►
              Voyageur persistant, multi-critères
              pondérés, IHM complète
```

---

## Version 1 — Fondations métier

### Objectifs

- Modéliser un réseau de transport **mono-modal** (Train uniquement)
- Calculer les **k plus courts chemins** entre deux villes selon un critère unique
- Implémenter les classes métier de base
- Produire les premières maquettes et diagrammes UML

### Ce qui a été fait

| Composant | Détail |
|-----------|--------|
| **Classes métier** | `Plateforme`, `Trajet`, `Ville`, `Cout`, `TypeCout` |
| **Parsing CSV** | `chargerDepuisTableau()` avec validation des données |
| **Filtrage et tri** | `filtrerParModalite()`, `getTrajetsTries()`, `filtrerParBorne()` |
| **Algorithme graphe** | `GraphesV1` : 5 sommets, 13 arêtes, KPCC avec JAR IUT |
| **Voyageur V1** | Constructeur à critère unique (`TypeCout`) |
| **Tests JUnit** | Couverture des cas nominaux et des exceptions |
| **UML V1** | Diagramme de classes initial (dans `docs/poo/`) |
| **Rapport graphes V1** | Scénario Lille → Crépy-en-Valois, TRAIN, k=4 |

### Scénario de référence (V1)

> Trouver les **4 meilleurs itinéraires en Train** de Lille à Crépy-en-Valois selon le **prix**.

```
Itinéraire 1 - 61 € : Lille → Cambrai → Paris → Crépy-en-Valois
Itinéraire 2 - 67 € : Lille → Paris → Crépy-en-Valois
Itinéraire 3 - 81 € : Lille → Dunkerque → Cambrai → Paris → Crépy-en-Valois
Itinéraire 4 - 83 € : Lille → Dunkerque → Crépy-en-Valois
```

---

## Version 2 — Multi-modalité

### Objectifs

- Intégrer **plusieurs modes de transport** (Train, Avion, Bus)
- Modéliser les **coûts de correspondance** (changer de mode dans une ville)
- Adapter le graphe avec la technique des **sommets dupliqués**
- Charger les correspondances depuis un **second fichier CSV**

### Ce qui a été fait

| Composant | Détail |
|-----------|--------|
| **Graphe V2** | Sommets dupliqués `Ville_MODE`, arêtes de correspondance |
| **Format CSV V2** | `ville;transport1;transport2;durée;émissions;prix` |
| **Multi-KPCC** | Lancement du KPCC vers chaque sommet-destination possible |
| **Fusion + tri** | Agrégation des chemins, tri par poids, sélection des k meilleurs |
| **Points d'intérêt** | `getPointsInteret()` : seuls les changements de modalité sont affichés |
| **UML V2** | Diagramme de classes mis à jour |
| **Rapport graphes V2** | Scénario multi-modal Lille → Crépy-en-Valois, k=4, critère PRIX |

### Nouveau concept : les sommets dupliqués

> Chaque ville `V` accessible par N modes devient N sommets : `V_TRAIN`, `V_AVION`, `V_BUS`.  
> Les arêtes de correspondance (même ville, mode différent) ont un coût reflétant le surcoût réel du changement.

Voir [[Algorithme & Graphes]] pour le détail complet.

---

## Version 3 — Voyageur persistant et multi-critères

### Objectifs

- Permettre un **voyageur** avec des **préférences multi-critères pondérées**
- Persister l'**historique des voyages** entre les sessions
- Finaliser l'**interface JavaFX**
- Intégrer des éléments de **nudging écoresponsable** dans l'IHM
- Livrer le rapport final, la vidéo de démo et la Javadoc

### Ce qui a été fait

| Composant | Détail |
|-----------|--------|
| **Voyageur V3** | Constructeur `Map<TypeCout, Double>`, normalisation des poids |
| **Coût composite** | `calculerCoutComposite(Cout)` : score pondéré multi-critères |
| **Tri V3** | `getTrajetsTriesParPreferences(Voyageur)` |
| **Voyage** | Classe `Voyage` + `getCoutTotal(TypeCout)` |
| **HistoriqueManager** | Sérialisation/désérialisation binaire avec `ObjectOutputStream` |
| **IHM JavaFX** | Interface complète avec `primary.fxml` + `secondary.fxml` |
| **Nudging** | Affichage CO₂ systématique, mise en avant du trajet le plus vert |
| **CI/CD** | Pipeline GitLab → miroir GitHub → Pages Javadoc |
| **UML V3** | Diagramme final avec toutes les classes |
| **Rapport IHM** | Maquettes + justifications design |
| **Vidéo de démo** | Présentation de l'application (2-3 min) |

### Le calcul multi-critères

```java
// Exemple : Bob favorise le prix (x2), accepte le temps (x1), minimise le CO₂ (x0.5)
Map<TypeCout, Double> poids = new EnumMap<>(TypeCout.class);
poids.put(TypeCout.PRIX, 2.0);
poids.put(TypeCout.TEMPS, 1.0);
poids.put(TypeCout.CO2, 0.5);
Voyageur bob = new Voyageur("Bob", poids);
// Normalisation automatique : PRIX ≈ 57%, TEMPS ≈ 28%, CO2 ≈ 14%

// Tri des trajets selon le profil de Bob
List<Trajet> tris = plateforme.getTrajetsTriesParPreferences(bob);
```

---

## Tableau récapitulatif des fonctionnalités

| Fonctionnalité | V1 | V2 | V3 |
|----------------|----|----|-----|
| Réseau mono-modal (TRAIN) | Oui | Oui | Oui |
| Réseau multi-modal | Non | Oui | Oui |
| Coûts de correspondance | Non | Oui | Oui |
| Critère de tri unique | Oui | Oui | Oui |
| Critères pondérés multi | Non | Non | Oui |
| Historique des voyages | Non | Non | Oui |
| Persistance (sérialisation) | Non | Non | Oui |
| Interface JavaFX | Maquettes | Maquettes | Oui |
| Nudging écoresponsable | Non | Non | Oui |
| Javadoc complète | Non | Partielle | Oui |
| CI/CD GitLab | Non | Non | Oui |

---

*→ Suite : [[Répartition des Tâches]]*
