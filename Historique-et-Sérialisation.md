En V3, les voyages effectués sont persistés entre les sessions via la sérialisation binaire Java.

---

## `HistoriqueManager`

Gère la lecture/écriture d'un fichier `.ser` contenant une `List<Voyage>`.

```java
public class HistoriqueManager {
    private final String cheminFichier;
}
```

### `sauvegarder(List<Voyage>)`

```java
public void sauvegarder(List<Voyage> voyages) throws IOException {
    try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(cheminFichier))) {
        oos.writeObject(voyages);
    }
}
```

La liste entière est réécrite à chaque sauvegarde.

### `charger()`

```java
public List<Voyage> charger() throws IOException {
    File fichier = new File(cheminFichier);
    if (!fichier.exists()) return new ArrayList<>();
    try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream(cheminFichier))) {
        return (List<Voyage>) ois.readObject();
    } catch (ClassNotFoundException e) {
        throw new IOException("Format de fichier invalide", e);
    }
}
```

Retourne une liste vide si le fichier n'existe pas encore.

### `ajouterEtSauvegarder(Voyage)`

Charge → ajoute → sauvegarde en une seule opération.

---

## Classes sérialisables

Toutes les classes dans le graphe d'objets implémentent `Serializable` : `Voyage`, `Trajet`, `Cout`, `Ville`, `Voyageur`. Les enums (`TypeCout`) le sont nativement.

---

## Utilisation

```java
HistoriqueManager manager = new HistoriqueManager("historique.ser");

// Chargement au démarrage
for (Voyage v : manager.charger()) alice.ajouterVoyage(v);

// Sauvegarde après un voyage
manager.ajouterEtSauvegarder(nouveauVoyage);

// Consultation
double totalCO2 = alice.getTotalHistorique(TypeCout.CO2);
```

---

## À noter

Si la structure d'une classe sérialisée change (ajout de champ…), les anciens fichiers `.ser` peuvent devenir illisibles. Déclarer un `serialVersionUID` explicite protège contre ça.

---

*→ Suite : [[Tests Unitaires]]*
