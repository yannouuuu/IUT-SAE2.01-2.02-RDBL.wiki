## Prérequis

| Outil | Version minimale | Vérification |
|-------|-----------------|--------------|
| Java (JDK) | 17 | `java -version` |
| Maven | 3.6+ | `mvn -version` |
| Git | n'importe | `git --version` |

```bash
brew install maven          # macOS
sudo apt install maven      # Linux
```

---

## Cloner le dépôt

```bash
# GitLab (dépôt principal)
git clone https://gitlab.univ-lille.fr/sae2.01-2.02/2026/E5.git

# GitHub (miroir)
git clone https://github.com/yannouuuu/IUT-SAE2.01-2.02-RDBL.git
```

---

## Lancer l'application

```bash
# Interface graphique JavaFX
mvn clean javafx:run

# Mode terminal (sans GUI)
mvn clean exec:java

# Compiler uniquement
mvn compile

# Lancer les tests
mvn test
```

> La première exécution peut prendre une minute le temps que Maven télécharge les dépendances.

---

## Troubleshooting

| Problème | Solution |
|----------|----------|
| `JAVA_HOME not set` | Définir `JAVA_HOME` vers le JDK |
| `Cannot find JavaFX` | Vérifier le profil Maven dans le `pom.xml` |
| `ClassNotFoundException sae_s2_2026` | Vérifier que `lib/sae-s2-2026.jar` est présent |

---

*→ Suite : [[Architecture du Projet]]*
