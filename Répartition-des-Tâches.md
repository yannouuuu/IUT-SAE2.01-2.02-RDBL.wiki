Cette page documente la distribution du travail au sein de l'équipe pour les trois versions de la SAE.

---

## Membres de l'équipe

| Membre | GitHub / GitLab |
|--------|----------------|
| **Yann Renard** | `@yannouuuu` |
| **Tom Cox** | — |
| **Alexandre Sorel** | — |

---

## Répartition par domaine

| Domaine | Description | Assigné à |
|---------|-------------|-----------|
| **Conception UML** | Création et itération des diagrammes de classes (V1, V2, V3) | Yann |
| **Classes métier (POO)** | Interfaces `Lieu`/`Connexion`, classes `Voyage`, `Plateforme`, `Cout` | Yann |
| **Parsing & Données** | Parsing CSV (liaisons + correspondances), gestion des exceptions | Yann, Alexandre |
| **Graphes (R2.07)** | Modélisation JGraphT, pondération dynamique, sommets dupliqués (V2) | Yann |
| **Algorithme KPCC** | Utilisation du JAR IUT, fusion des chemins, tri, sélection des k meilleurs | Yann, Tom, Alexandre |
| **Historique & Sérialisation** | `HistoriqueManager`, `Voyage`, sérialisation binaire (V3) | Yann, Tom, Alexandre |
| **Multi-critères (V3)** | Poids relatifs, normalisation, coût composite, tri adapté | Yann, Tom, Alexandre |
| **IHM — Maquettes & Nudging** | Conception des maquettes basse/haute fidélité, éco-conception | Yann (design) |
| **IHM — JavaFX** | FXML, `MainController`, liaison modèle-vue | Tom (FXML) |
| **Tests Unitaires** | Scénarios JUnit 5 pour V1 à V3 | Yann, Tom |
| **CI/CD GitLab** | Pipeline, miroir GitHub, déploiement Pages | Yann |
| **Rapports & Vidéo** | Rédaction des rapports (Graphes, IHM) + vidéo de démo (2-3 min) | Yann, Tom |

---

## Répartition par livrable

### Livrable 1 — Rapport POO (Version 1)

| Tâche | Responsable |
|-------|------------|
| Diagramme UML V1 | Yann |
| Classes `Plateforme`, `Trajet`, `Ville`, `Cout` | Yann |
| Parsing CSV (format 1) | Yann |
| Méthodes de filtrage et tri | Yann |
| Tests JUnit V1 | Yann, Tom |
| Rédaction du rapport | Yann, Tom |

---

### Livrable 2 — Rapport Graphes (Version 2)

| Tâche | Responsable |
|-------|------------|
| `GraphesV1` (mono-modal, KPCC) | Yann |
| `GraphesV2` (multi-modal, sommets dupliqués) | Yann |
| Parsing CSV format correspondances | Yann, Alexandre |
| Fusion et tri des chemins | Yann, Tom, Alexandre |
| Diagramme UML V2 | Yann |
| Rédaction du rapport Graphes | Yann, Tom |

---

### Livrable 3 — Rapport IHM & Rendu Final (Version 3)

| Tâche | Responsable |
|-------|------------|
| `Voyageur` V3 (multi-critères) | Yann, Tom, Alexandre |
| `HistoriqueManager` + sérialisation | Yann, Tom, Alexandre |
| Maquettes IHM basse fidélité | Yann |
| Maquettes IHM haute fidélité | Yann |
| FXML (`primary.fxml`, `secondary.fxml`) | Tom |
| `MainController` | Tom |
| Nudging écoresponsable (UI) | Yann |
| Pipeline CI/CD GitLab | Yann |
| Javadoc complète | Yann |
| Rapport IHM | Yann, Tom |
| Vidéo de démonstration | Yann, Tom |

---

## Notes

> Le projet a été géré avec Git dès le début, les commits GitLab permettent de retracer précisément la contribution de chaque membre au niveau du fichier et de la ligne de code.
>
>  Voir aussi la [Javadoc (GitLab Pages)](http://gitlabpages.univ-lille.fr/e5-3d7e40/) pour la documentation exhaustive de l'API.

---

*← Retour : [[Home]]*
