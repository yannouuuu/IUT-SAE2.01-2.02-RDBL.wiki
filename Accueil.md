> BUT Informatique — IUT Lille, promo 2026  
> Plateforme Java de comparaison d'itinéraires multimodaux (Train, Avion, Bus) selon le prix, le temps et le CO₂.

---

##  Navigation

| Page | Description |
|------|-------------|
| [Démarrage Rapide](Démarrage-Rapide) | Installer les prérequis et lancer le projet en 3 commandes |
| [Architecture du Projet](Architecture-du-Projet) | Structure des dossiers, packages Java et conventions |
| [Modèle de Données](Modèle-de-Données) | Les classes métier : `Plateforme`, `Voyageur`, `Voyage`, `Trajet`… |
| [Format des Données CSV](Format-des-Données-CSV) | Spécification des fichiers d'entrée (réseau + correspondances) |
| [Algorithme & Graphes](Algorithme-et-Graphes) | Modélisation JGraphT, k plus courts chemins, sommets dupliqués |
| [Interface IHM JavaFX](Interface-IHM-JavaFX) | Architecture MVC, FXML, contrôleurs |
| [Historique & Sérialisation](Historique-et-Sérialisation) | Persistance de l'historique via `HistoriqueManager` |
| [Tests Unitaires](Tests-Unitaires) | JUnit 5, couverture, lancement des tests |
| [Versions du Projet](Versions-du-Projet) | Évolution fonctionnelle V1 → V2 → V3 |
| [Répartition des Tâches](Répartition-des-Tâches) | Qui a fait quoi |

---

## Lancer le projet

```bash
# Cloner et lancer l'interface graphique
git clone <url-du-repo>
cd IUT-SAE2.01-2.02
mvn clean javafx:run
```

```bash
# Ou en mode terminal (sans GUI)
mvn clean exec:java
```

---

## Stack Technique

| Composant | Technologie | Version |
|-----------|------------|---------|
| Langage | Java | 17 |
| Build | Maven | 3.9 |
| Interface graphique | JavaFX | 21.0.7 |
| Graphes | JGraphT | 1.5.1 |
| Algorithme KPCC | `sae-s2-2026.jar` (IUT) | 2026 |
| Tests | JUnit Jupiter | 5.10.0 |
| CI/CD | GitLab CI → GitHub Mirror | — |

---

##  Équipe

| Nom | Rôle principal |
|-----|---------------|
| **Yann Renard** | Architecture, UML, Graphes, IHM (design), Tests |
| **Tom Cox** | FXML/IHM, Algorithmes, Tests, Rapports |
| **Alexandre Sorel** | Parsing CSV, Algorithmes, Historique |

---

>  Voir aussi la **[Javadoc en ligne (GitLab Pages)](http://gitlabpages.univ-lille.fr/e5-3d7e40/)** et la **[Javadoc (GitHub Pages)](http://yannouuuu.github.io/IUT-SAE2.01-2.02-RDBL/)**.
