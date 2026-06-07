L'interface est construite avec **JavaFX 21**, suivant un pattern MVC avec les vues en FXML.

---

## Architecture MVC

```
VUE (fichiers FXML)
        │ @FXML bindings
        ▼
CONTRÔLEUR (MainController.java)
  - événements utilisateur
  - appels vers le modèle
        │
        ▼
MODÈLE (Plateforme / Voyageur / Voyage)
  - aucune dépendance JavaFX
```

---

## Point d'entrée : `AppFX`

```java
public class AppFX extends Application {
    @Override
    public void start(Stage primaryStage) throws Exception {
        FXMLLoader loader = new FXMLLoader(getClass().getResource("vue.fxml"));
        primaryStage.setScene(new Scene(loader.load()));
        primaryStage.show();
    }
}
```

---

## Les fichiers FXML

Les vues sont définies en FXML — chaque fichier décrit la hiérarchie des composants (boutons, listes…) et est lié à un contrôleur via `fx:controller`. `FXMLLoader` fait la connexion au démarrage et injecte les champs `@FXML` dans le contrôleur.

```xml
<AnchorPane fx:controller="sae.transport.comparison.controllers.MainController">
    <ComboBox fx:id="villeDepart" />
    <Button onAction="#onRechercher" text="Rechercher" />
</AnchorPane>
```

---

## `MainController`

```java
public class MainController {
    @FXML private ComboBox<String> villeDepart;
    @FXML private ComboBox<String> villeArrivee;
    @FXML private ToggleGroup critereTri;
    @FXML private ListView<String> listeResultats;

    @FXML
    private void onRechercher() {
        // Récupérer les inputs → déléguer à Plateforme/GraphesV2 → màj la ListView
    }
}
```

---

## `module-info.java`

La directive `opens` est obligatoire pour que `FXMLLoader` puisse injecter les `@FXML` par réflexion :

```java
module sae.transport.comparison {
    requires javafx.controls;
    requires javafx.fxml;
    requires fr.ulille.but.sae_s2_2026;
    requires org.jgrapht.core;

    opens sae.transport.comparison to javafx.fxml;
    opens sae.transport.comparison.controllers to javafx.fxml;
    exports sae.transport.comparison;
}
```

---

## Lancement

```bash
mvn clean javafx:run
```

---

## Maquettes

Disponibles dans `docs/ihm/`. Le design intègre du **nudging écoresponsable** : mise en avant des itinéraires les moins polluants, CO₂ affiché systématiquement.

---

*→ Suite : [[Historique & Sérialisation]]*
