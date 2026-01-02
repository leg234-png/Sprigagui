# Documentation Complète de l'Interface Graphique - SPIGA

## Table des Matières
1. [Architecture Générale](#architecture-générale)
2. [FenetrePrincipaleController](#fenetreprincipalecontroller)
3. [EssaimsPannelController](#essaimspannelcontroller)
4. [MissionsPannelController](#missionspannelcontroller)
5. [CreationPannelController](#creationpannelcontroller)
6. [DetailsActifPannelController](#detailsactifpannelcontroller)
7. [MapController](#mapcontroller)
8. [AlertesPannelController](#alertespannelcontroller)
9. [Système de Persistance](#système-de-persistance)
10. [Flux de Données](#flux-de-données)

---

## Architecture Générale

L'interface graphique utilise le pattern **MVC (Model-View-Controller)** avec JavaFX :
- **Model** : Classes métier (`ActifMobile`, `EssaimHeterogene`, `Mission`, etc.)
- **View** : Fichiers FXML définissant l'interface utilisateur
- **Controller** : Classes Java gérant la logique et l'interaction

### Structure des Contrôleurs

Tous les contrôleurs sont dans le package `com.spiga.project.interfaces.gui.controllers` et suivent cette structure :
1. **Champs `@FXML`** : Références aux éléments UI définis dans les FXML
2. **Méthode `initialize()`** : Appelée automatiquement par JavaFX après le chargement du FXML
3. **Méthodes publiques `setXxx()`** : Permettent la connexion entre contrôleurs
4. **Méthodes privées** : Logique métier et manipulation des données

---

## FenetrePrincipaleController

### Rôle
**Contrôleur principal** qui orchestre tous les autres panneaux. Il crée une instance unique de `GestionnaireEssaim` et la partage entre tous les sous-contrôleurs.

### Code Détaillé

```java
public class FenetrePrincipaleController {
    // Déclarations des sous-contrôleurs injectés par FXML
    @FXML
    private EssaimsPannelController essaimsPannelController;
    // ... autres contrôleurs
```

**Ligne 16-32** : Déclarations `@FXML` des sous-contrôleurs
- `@FXML` : Annotation JavaFX indiquant que ces champs sont injectés depuis le FXML
- Ces contrôleurs sont automatiquement instanciés par JavaFX lors du chargement du FXML parent
- Ils correspondent aux `<fx:include>` dans `FenetrePrincipale.fxml`

```java
private GestionnaireEssaim gestionnaireEssaim;
```
**Ligne 34** : Instance unique du gestionnaire d'essaims
- **Singleton implicite** : Une seule instance partagée entre tous les panneaux
- Permet la cohérence des données entre tous les panneaux

```java
@FXML
private void initialize() {
    gestionnaireEssaim = new GestionnaireEssaim();
```
**Ligne 43-45** : Méthode `initialize()` appelée automatiquement
- `@FXML` : Indique que cette méthode est appelée après l'injection des champs `@FXML`
- Création de l'instance unique du gestionnaire

```java
Platform.runLater(() -> {
```
**Ligne 47** : `Platform.runLater()` - Pourquoi ?
- **Problème** : Les contrôleurs FXML ne sont pas tous initialisés au même moment
- **Solution** : `Platform.runLater()` exécute le code sur le thread JavaFX après que tous les FXML soient chargés
- **Alternative** : On pourrait utiliser des listeners, mais `runLater` est plus simple ici

```java
if (creationPannelController != null) {
    creationPannelController.setGestionnaireEssaim(gestionnaireEssaim);
}
```
**Ligne 48-50** : Initialisation du contrôleur de création EN PREMIER
- **Ordre important** : Les actifs doivent être chargés avant les essaims
- `creationPannelController.setGestionnaireEssaim()` appelle `chargerActifs()`
- Les essaims ont besoin des actifs pour être reconstruits depuis le fichier

```java
if (essaimsPannelController != null) {
    if (creationPannelController != null) {
        essaimsPannelController.setCreationPannelController(creationPannelController);
    }
```
**Ligne 52-55** : Connexion bidirectionnelle entre contrôleurs
- `essaimsPannelController` a besoin de `creationPannelController` pour trouver les actifs
- Permet à `EssaimsPannelController.trouverActifParNom()` de chercher dans les actifs disponibles

```java
essaimsPannelController.setGestionnaireEssaim(gestionnaireEssaim);
```
**Ligne 56** : Passage du gestionnaire au contrôleur d'essaims
- Appelle `chargerEssaims()` qui lit `data/essaims.txt`
- Appelle `remplirTreeTableView()` pour afficher les essaims

**Lignes 58-60, 62-67** : Connexions en chaîne
- Chaque contrôleur reçoit les références dont il a besoin
- Pattern de **dépendances injectées** : les contrôleurs ne se créent pas eux-mêmes leurs dépendances

**Lignes 70-87** : Initialisation des autres contrôleurs
- Chaque contrôleur reçoit le `gestionnaireEssaim` pour accéder aux données
- `detailsActifPannelController` reçoit aussi la liste des missions pour afficher la mission d'un actif

### Points Clés à Retenir
1. **Ordre d'initialisation** : Actifs → Essaims → Missions
2. **Platform.runLater()** : Nécessaire car les FXML se chargent de manière asynchrone
3. **Singleton pattern** : Un seul `GestionnaireEssaim` partagé
4. **Injection de dépendances** : Les contrôleurs reçoivent leurs dépendances via des setters

---

## EssaimsPannelController

### Rôle
Affiche la liste des essaims et leurs actifs dans un `TreeTableView`. Gère la persistance des essaims dans `data/essaims.txt`.

### Structure des Données

```java
@FXML
private TreeTableView<EssaimData> essaimsTreeTable;
```
**Ligne 22** : `TreeTableView` - Structure hiérarchique
- **Racine invisible** : `setShowRoot(false)` cache le nœud racine
- **Niveau 1** : Essaims (nom, formation, position)
- **Niveau 2** : Actifs (nom, position)

### Code Détaillé

```java
@FXML
private void initialize() {
    essaimsTreeTable.getSelectionModel().selectedItemProperty().addListener(...)
```
**Ligne 31-52** : Listener de sélection
- `selectedItemProperty()` : Propriété observable JavaFX qui change quand l'utilisateur sélectionne un élément
- **Pattern Observer** : Le listener est notifié automatiquement lors d'un changement

```java
if (data.getNom().isEmpty() && !data.getTypeFormation().isEmpty()) {
    String nomActif = data.getTypeFormation();
```
**Ligne 36-37** : Détection d'un actif (pas un essaim)
- **Pour un actif** : `nom` est vide, `typeFormation` contient le nom de l'actif
- **Pour un essaim** : `nom` contient le nom de l'essaim, `typeFormation` contient la formation
- Cette logique vient de `remplirTreeTableView()` ligne 121

```java
ActifMobile actif = trouverActifParNom(nomActif);
if (actif != null && detailsActifPannelController != null) {
    detailsActifPannelController.setActifSelectionne(actif);
}
```
**Ligne 38-40** : Communication avec `DetailsActifPannelController`
- Recherche de l'actif par son nom
- Si trouvé, mise à jour du panneau de détails
- **Découplage** : Les contrôleurs communiquent via des méthodes publiques, pas directement

```java
private ActifMobile trouverActifParNom(String nom) {
    if (nom == null || nom.isEmpty()) return null;
    
    if (creationPannelController != null) {
        ActifMobile actif = creationPannelController.trouverActifParNom(nom);
```
**Ligne 76-84** : Recherche dans les actifs disponibles
- **Pourquoi deux sources ?** : Les actifs peuvent être dans `actifsDisponibles` (pas encore dans un essaim) ou dans un essaim
- Cherche d'abord dans `creationPannelController` (actifs libres)
- Puis dans les essaims chargés

```java
private void remplirTreeTableView() {
    TreeItem<EssaimData> root = new TreeItem<>();
    root.setExpanded(true);
```
**Ligne 97-129** : Construction de l'arbre
- `TreeItem<EssaimData>` : Nœud de l'arbre contenant les données
- `root.setExpanded(true)` : La racine est toujours développée (mais invisible)

```java
for (EssaimHeterogene essaim : gestionnaireEssaim.getListEssaim()) {
    String nomEssaim = essaim.getNom();
    var formationDeBase = essaim.getFormation();
    String typeFormation = formationDeBase.getForme().toString();
```
**Ligne 103-106** : Extraction des données de l'essaim
- `essaim.getFormation()` : Retourne un `FormationDeBase` contenant la forme (ROND, CARRE, etc.)
- `getForme().toString()` : Convertit l'enum `Forme` en String

```java
List<float[]> positions = formationDeBase.getPositionsRelatives();
float[] centre = calculerCentre(positions);
```
**Ligne 107-108** : Calcul du centre de l'essaim
- `getPositionsRelatives()` : Liste des positions relatives des actifs dans la formation
- `calculerCentre()` : Calcule le barycentre (moyenne des positions)

```java
TreeItem<EssaimData> essaimItem = new TreeItem<>(
    new EssaimData(nomEssaim, typeFormation, positionEssaim)
);
```
**Ligne 111-113** : Création du nœud essaim
- `EssaimData` : Classe wrapper pour afficher les données dans le TreeTableView
- Utilise `StringProperty` pour la liaison de données JavaFX (binding)

```java
for (ActifMobile actif : essaim.getEssaim()) {
    TreeItem<EssaimData> actifItem = new TreeItem<>(
        new EssaimData("", nomActif, positionActif)
    );
```
**Ligne 116-122** : Création des nœuds enfants (actifs)
- **Note importante** : Le premier paramètre (nom) est vide pour les actifs
- Le deuxième paramètre (formation) contient le nom de l'actif
- C'est cette convention qui permet de distinguer essaims et actifs dans le listener

```java
essaimsTreeTable.setShowRoot(false);
```
**Ligne 128** : Cache la racine
- Sans cela, il y aurait une ligne vide en haut du TreeTableView

### Chargement depuis Fichier

```java
private void chargerEssaims() {
    Path filePath = Paths.get(ESSAIMS_FILE);
    if (!Files.exists(filePath)) {
        return;
    }
```
**Ligne 131-135** : Vérification de l'existence du fichier
- `Paths.get()` : Crée un chemin de fichier (cross-platform)
- Si le fichier n'existe pas, on retourne (pas d'erreur, c'est normal au premier lancement)

```java
try (BufferedReader reader = Files.newBufferedReader(filePath)) {
```
**Ligne 137** : Try-with-resources
- **Automatique** : Le fichier est fermé automatiquement à la fin du bloc try
- Évite les fuites de ressources

```java
String[] parts = line.split("\\|");
```
**Ligne 143** : Parsing du format pipe-delimited
- Format : `Nom|Forme|CentreX|CentreY|CentreZ|Distance|Actif1,Actif2,...`
- `\\|` : Échappement du pipe (caractère spécial en regex)

```java
List<ActifMobile> actifs = new ArrayList<>();
if (parts.length > 6 && !parts[6].isEmpty()) {
    String[] nomsActifs = parts[6].split(",");
    for (String nomActif : nomsActifs) {
        ActifMobile actif = trouverActifParNom(nomActif.trim());
```
**Ligne 153-161** : Reconstruction de la liste d'actifs
- Les actifs sont stockés par leur nom dans le fichier
- On doit les retrouver dans la liste des actifs disponibles
- `trim()` : Enlève les espaces avant/après

```java
if (actifs.isEmpty()) {
    System.err.println("Avertissement: ...");
    continue;
}
```
**Ligne 164-167** : Protection contre les essaims vides
- Un essaim doit avoir au moins un actif (contrainte métier)
- Si aucun actif n'est trouvé, on ignore cette ligne

### Sauvegarde

```java
public void sauvegarderEssaims() {
    float[] centre = formation.getCentre();
    if (centre == null) {
        List<float[]> positions = formation.getPositionsRelatives();
        centre = calculerCentre(positions);
    }
```
**Ligne 195-199** : Gestion du centre null
- Parfois `getCentre()` retourne null (bug dans `FormationDeBase`)
- Solution de contournement : recalculer le centre depuis les positions

```java
sb.append(String.join(",", nomsActifs));
```
**Ligne 213** : Formatage de la liste d'actifs
- `String.join()` : Joint les noms avec des virgules
- Format final : `Actif1,Actif2,Actif3`

### Points Clés
1. **TreeTableView** : Structure hiérarchique essaims → actifs
2. **Convention de données** : Actifs ont `nom` vide, essaims ont `formation` vide
3. **Recherche d'actifs** : Deux sources (disponibles + essaims)
4. **Persistance** : Format pipe-delimited simple

---

## MissionsPannelController

### Rôle
Affiche les missions dans un `TreeTableView` et gère leur persistance.

### Code Détaillé

```java
private List<Mission> missions;
```
**Ligne 26** : Liste interne des missions
- **Pourquoi une liste séparée ?** : Les missions ne sont pas dans `GestionnaireEssaim`
- Stockage local dans le contrôleur

```java
@FXML
private void initialize() {
    missions = new ArrayList<>();
    remplirTreeTableView();
}
```
**Ligne 32-36** : Initialisation
- Création de la liste vide
- Affichage initial (vide au démarrage)

```java
private void remplirTreeTableView() {
    TreeItem<MissionData> root = new TreeItem<>();
    root.setExpanded(true);
```
**Ligne 44-46** : Construction de l'arbre (simplifié)
- Pas de hiérarchie ici, juste une liste plate
- Chaque mission est un enfant direct de la racine

```java
String intitule = mission.getObjectif().toString();
String essaim = (mission.getEssaimHeterogene() != null) ? mission.getEssaimHeterogene().getNom() : "Non assigné";
String status = mission.getSuivi().toString();
```
**Ligne 50-52** : Extraction des données
- `getObjectif()` : Enum `Objectif` (RECONNAISSANCE, SURVEILLANCE, LOGISTIQUE)
- Gestion du cas null pour l'essaim

### Chargement avec Réflexion

```java
private Timeline getTimeline(Mission mission) {
    try {
        java.lang.reflect.Field field = Mission.class.getDeclaredField("timeline");
        field.setAccessible(true);
        return (Timeline) field.get(mission);
```
**Ligne 169-173** : Utilisation de la réflexion
- **Pourquoi ?** : Le champ `timeline` est privé dans `Mission` et n'a pas de getter public
- `getDeclaredField()` : Accède au champ même s'il est privé
- `setAccessible(true)` : Permet l'accès au champ privé
- **Alternative** : Ajouter un getter public dans `Mission`, mais on ne peut pas modifier le modèle

```java
Timeline timeline = new Timeline();
timeline.setDebut(debutAnnee, debutMois, debutJour);
timeline.setFin(finAnnee, finMois, finJour);
```
**Ligne 94-96** : Reconstruction de la Timeline
- `Timeline` a deux constructeurs : un avec `LocalDate`, un avec int (année, mois, jour)
- On utilise les setters avec int car c'est ce qui est stocké dans le fichier

### Format de Fichier

Format : `AnneeDebut|MoisDebut|JourDebut|AnneeFin|MoisFin|JourFin|NomEssaim|Objectif|Suivi|ResultatsAttendus|ResultatsObserves`

**Ligne 140-152** : Construction de la ligne
- Tous les champs séparés par `|`
- Gestion des valeurs null avec des chaînes vides

### Points Clés
1. **Liste locale** : Missions stockées dans le contrôleur, pas dans le gestionnaire
2. **Réflexion** : Accès au champ privé `timeline`
3. **Format date** : Stockage en année/mois/jour séparés

---

## CreationPannelController

### Rôle
Gère la création d'actifs, d'essaims et de missions. C'est le contrôleur le plus complexe avec 3 onglets.

### Structure

```java
@FXML private TextField paysField;
@FXML private TextField nomField;
@FXML private ComboBox<String> typeActifComboBox;
```
**Lignes 34-40** : Champs pour la création d'actif
- `TextField` : Saisie de texte simple
- `ComboBox` : Liste déroulante avec choix prédéfinis

```java
@FXML private VBox actifsListContainer;
```
**Ligne 48** : Conteneur pour les checkboxes d'actifs
- **Dynamique** : Les checkboxes sont créées à l'exécution
- Permet la sélection multiple d'actifs pour un essaim

### Initialisation

```java
@FXML
private void initialize() {
    typeActifComboBox.getItems().addAll("Camion 25T", "Drone Reconnaissance", "Bateau");
    formationComboBox.getItems().addAll(Arrays.stream(Forme.values()).map(Enum::toString).collect(Collectors.toList()));
```
**Lignes 68-72** : Remplissage des ComboBox
- `getItems().addAll()` : Ajoute des éléments à la liste
- `Arrays.stream(Forme.values())` : Convertit l'enum en stream
- `.map(Enum::toString)` : Convertit chaque valeur enum en String
- `.collect(Collectors.toList())` : Collecte dans une liste

```java
creerActifButton.setOnAction(event -> creerActif());
```
**Ligne 76** : Liaison bouton → méthode
- `setOnAction()` : Définit l'action lors du clic
- Lambda expression : `event -> creerActif()`

### Création d'Actif

```java
private void creerActif() {
    String pays = paysField.getText().trim();
```
**Ligne 126-132** : Récupération des valeurs
- `getText()` : Récupère le texte du champ
- `trim()` : Enlève les espaces avant/après

```java
if (pays.isEmpty() || nom.isEmpty() || type == null || ...) {
    showAlert(Alert.AlertType.ERROR, "Erreur", "...");
    return;
}
```
**Ligne 134-138** : Validation des champs
- Vérifie que tous les champs sont remplis
- `showAlert()` : Méthode utilitaire pour afficher des dialogues

```java
float coordX = Float.parseFloat(coordXStr);
float coordY = Float.parseFloat(coordYStr);
float coordZ = Float.parseFloat(coordZStr);
float[] coordonnees = {coordX, coordY, coordZ};
```
**Ligne 141-144** : Conversion String → float
- `Float.parseFloat()` : Parse une chaîne en float
- Peut lever `NumberFormatException` si le format est invalide

```java
switch (type) {
    case "Camion 25T":
        nouvelActif = new Camion25T(coordonnees);
        nouvelActif.setNom(nom);
        break;
```
**Ligne 148-152** : Création selon le type
- `Camion25T` : Constructeur simple, puis `setNom()`
- Les autres types ont des constructeurs plus complexes

```java
case "Drone Reconnaissance":
    nouvelActif = new DroneReconnaissance(
        coordonnees, 
        120.0f,  // vitesseMax
        8.0f,    // autonomieMax
        ...
    );
```
**Ligne 153-166** : Création avec paramètres
- **Valeurs par défaut** : Ces valeurs sont hardcodées (pourrait être dans un fichier de config)
- Tous les paramètres nécessaires au constructeur

```java
actifsDisponibles.add(nouvelActif);
sauvegarderActifs();
rafraichirListeActifsDisponibles();
```
**Ligne 189-192** : Après création
- Ajout à la liste interne
- Sauvegarde immédiate dans le fichier
- Rafraîchissement de l'affichage (checkboxes)

```java
if (mapController != null) mapController.rafraichirAffichage();
if (alertesPannelController != null) alertesPannelController.rafraichirAffichage();
```
**Ligne 203-204** : Notification des autres panneaux
- **Pattern Observer** : Les autres panneaux sont notifiés du changement
- `null` check : Protection si le contrôleur n'est pas encore initialisé

### Création d'Essaim

```java
List<ActifMobile> actifsSelectionnes = new ArrayList<>();
if (actifsListContainer != null) {
    for (javafx.scene.Node node : actifsListContainer.getChildren()) {
        if (node instanceof CheckBox) {
            CheckBox checkBox = (CheckBox) node;
            if (checkBox.isSelected()) {
                ActifMobile actif = (ActifMobile) checkBox.getUserData();
```
**Ligne 226-232** : Récupération des actifs sélectionnés
- Parcours de tous les nœuds enfants du VBox
- `instanceof CheckBox` : Vérifie que c'est une checkbox
- `getUserData()` : Récupère l'objet stocké (l'actif) lors de la création de la checkbox

```java
EssaimHeterogene nouvelEssaim = new EssaimHeterogene(nomEssaim, forme, actifsSelectionnes, centre, distance);
gestionnaireEssaim.ajouterEssaim(nouvelEssaim);
```
**Ligne 260-261** : Création et ajout
- `new EssaimHeterogene(...)` : Crée l'essaim avec tous ses paramètres
- `ajouterEssaim()` : Ajoute à la liste du gestionnaire

```java
rafraichirListeActifsDisponibles();
rafraichirListeEssaims();
```
**Ligne 287-288** : Mise à jour des listes
- Les actifs utilisés ne sont plus disponibles (logiquement)
- La liste des essaims dans le ComboBox de création de mission est mise à jour

### Chargement d'Actifs

```java
private void chargerActifs() {
    Path filePath = Paths.get(ACTIFS_FILE);
    if (!Files.exists(filePath)) {
        return;
    }
```
**Ligne 296-300** : Vérification du fichier
- Si le fichier n'existe pas, on retourne (normal au premier lancement)

```java
String[] parts = line.split("\\|");
if (parts.length < 7) continue;
```
**Ligne 308-309** : Validation du format
- Au moins 7 champs requis (type, nom, pays, x, y, z, état)
- `continue` : Ignore les lignes invalides

```java
switch (type) {
    case "Camion25T":
        actif = new Camion25T(coordonnees);
        actif.setNom(nom);
        break;
    case "DroneReconnaissance":
        if (parts.length >= 14) {
            float vitesseMax = Float.parseFloat(parts[7]);
            ...
```
**Ligne 322-361** : Reconstruction selon le type
- **Camion25T** : Simple, juste les coordonnées
- **DroneReconnaissance** : 14 champs (7 de base + 7 spécifiques)
- **Bateau** : 17 champs (7 de base + 10 spécifiques)

### Sauvegarde d'Actifs

```java
if (actif instanceof DroneReconnaissance) {
    DroneReconnaissance drone = (DroneReconnaissance) actif;
    ActifAerien aerien = (ActifAerien) actif;
    sb.append(drone.getVitesseMax()).append("|");
```
**Ligne 398-407** : Sauvegarde des paramètres spécifiques
- `instanceof` : Vérifie le type réel de l'objet
- Cast multiple : Un `DroneReconnaissance` est aussi un `ActifAerien`
- Chaque paramètre est ajouté avec `append()`

### Création de Mission

```java
if (dateFin.isBefore(dateDebut) || dateFin.isEqual(dateDebut)) {
    showAlert(Alert.AlertType.ERROR, "Erreur", "La date de fin doit être postérieure à la date de début.");
    return;
}
```
**Ligne 454-457** : Validation des dates
- `isBefore()` : Vérifie si une date est avant une autre
- `isEqual()` : Vérifie l'égalité
- Contrainte métier : La fin doit être après le début

```java
Timeline timeline = new Timeline(dateDebut, dateFin);
Mission nouvelleMission = new Mission(timeline, essaim, objectif, resultatsAttendus);
```
**Ligne 479-480** : Création de la mission
- `Timeline` : Classe utilitaire pour gérer les périodes
- `Mission` : Constructeur avec tous les paramètres

```java
missionsPannelController.getMissions().add(nouvelleMission);
missionsPannelController.sauvegarderMissions();
missionsPannelController.rafraichirAffichage();
```
**Ligne 483-485** : Ajout et sauvegarde
- Ajout à la liste du contrôleur de missions
- Sauvegarde immédiate
- Rafraîchissement de l'affichage

### Méthode Utilitaire

```java
private void showAlert(Alert.AlertType type, String title, String message) {
    Alert alert = new Alert(type);
    alert.setTitle(title);
    alert.setHeaderText(null);
    alert.setContentText(message);
    alert.showAndWait();
}
```
**Ligne 501-507** : Méthode centralisée pour les alertes
- **DRY (Don't Repeat Yourself)** : Évite la duplication de code
- `showAndWait()` : Bloque jusqu'à ce que l'utilisateur ferme la boîte de dialogue

### Points Clés
1. **3 onglets** : Actif, Essaim, Mission
2. **Checkboxes dynamiques** : Créées à l'exécution pour les actifs
3. **Validation** : Vérification des champs avant création
4. **Persistance immédiate** : Sauvegarde après chaque création
5. **Notification** : Rafraîchissement des autres panneaux

---

## DetailsActifPannelController

### Rôle
Affiche les détails d'un actif sélectionné avec des options d'affichage configurables via des checkboxes.

### Code Détaillé

```java
@FXML
private void initialize() {
    energieCheckBox.selectedProperty().addListener((obs, oldVal, newVal) -> updateDisplay());
```
**Ligne 43-51** : Listeners sur les checkboxes
- `selectedProperty()` : Propriété observable qui change quand la checkbox est cochée/décochée
- **Lambda** : `(obs, oldVal, newVal) -> updateDisplay()`
  - `obs` : Observable (la propriété)
  - `oldVal` : Ancienne valeur (boolean)
  - `newVal` : Nouvelle valeur (boolean)
- `updateDisplay()` : Méthode appelée à chaque changement

```java
private void clearDisplay() {
    nomActifLabel.setText("Aucun actif sélectionné");
    ...
    energieLabel.setVisible(false);
```
**Ligne 69-88** : Réinitialisation de l'affichage
- Remet tous les labels à leur état initial
- Cache tous les labels (sauf le nom qui reste visible)

```java
private void updateDisplay() {
    if (actifSelectionne == null) {
        clearDisplay();
        return;
    }
```
**Ligne 90-94** : Vérification de null
- Si aucun actif n'est sélectionné, on affiche l'état vide

```java
nomActifLabel.setText("Nom: " + actifSelectionne.getNom());
nomActifLabel.setVisible(true);
```
**Ligne 96-97** : Affichage du nom (toujours visible)
- Le nom est toujours affiché, pas conditionné par une checkbox

```java
if (imageCheckBox.isSelected()) {
    String imageName = getImageNameForActif(actifSelectionne);
    String imagePath = "/com/spiga/project/gui/images/" + imageName;
    try {
        Image image = new Image(Objects.requireNonNull(getClass().getResourceAsStream(imagePath)));
```
**Ligne 99-103** : Chargement d'image
- `getImageNameForActif()` : Mapping classe → nom de fichier
- `getResourceAsStream()` : Charge une ressource depuis le classpath
- `Objects.requireNonNull()` : Lance une exception si null (protection)

```java
if (energieCheckBox.isSelected()) {
    energieLabel.setText(String.format("Énergie: %.2f / %.2f", actifSelectionne.getAutonomieActuelle(), actifSelectionne.getAutonomieMax()));
    energieLabel.setVisible(true);
}
```
**Ligne 116-119** : Affichage conditionnel
- `String.format()` : Formatage avec 2 décimales (%.2f)
- Affichage seulement si la checkbox est cochée

```java
coordonneesLabel.setText("Coordonnées: " + Arrays.toString(actifSelectionne.getCoordonnees()));
coordonneesLabel.setVisible(true);
```
**Ligne 133-134** : Coordonnées toujours visibles
- `Arrays.toString()` : Convertit le tableau en String "[x, y, z]"
- Toujours affiché (pas de checkbox)

```java
EssaimHeterogene essaimParent = null;
if (gestionnaireEssaim != null) {
    for (EssaimHeterogene essaim : gestionnaireEssaim.getListEssaim()) {
        if (essaim.getEssaim().contains(actifSelectionne)) {
            essaimParent = essaim;
            break;
        }
    }
}
```
**Ligne 136-144** : Recherche de l'essaim parent
- Parcourt tous les essaims
- `contains()` : Vérifie si l'actif est dans la liste de l'essaim
- **Complexité** : O(n*m) où n = nombre d'essaims, m = nombre d'actifs par essaim

```java
private String getImageNameForActif(ActifMobile actif) {
    String className = actif.getClass().getSimpleName();
    if (className.equals("Camion25T")) {
        return "camion.jpg";
```
**Ligne 167-177** : Mapping classe → image
- `getSimpleName()` : Nom de la classe sans le package
- Mapping explicite pour chaque type
- Fallback : `className.toLowerCase() + ".jpg"`

### Points Clés
1. **Affichage conditionnel** : Basé sur les checkboxes
2. **Nom toujours visible** : Pas de checkbox pour le nom
3. **Recherche d'essaim** : Parcours linéaire (pourrait être optimisé avec un Map)
4. **Gestion d'images** : Mapping classe → fichier

---

## MapController

### Rôle
Affiche les actifs et environnements sur une carte 2D. Le centre de la carte représente la coordonnée (0, 0).

### Code Détaillé

```java
private List<LieuTerrestre> environnements;
```
**Ligne 34** : Liste des environnements chargés
- Stockée dans le contrôleur (pas dans le gestionnaire)

```java
public void rafraichirAffichage() {
    mapPane.getChildren().removeIf(node -> node instanceof Circle || node instanceof Rectangle || node instanceof Text);
```
**Ligne 46-51** : Nettoyage de l'affichage
- `removeIf()` : Supprime tous les nœuds qui sont des cercles, rectangles ou textes
- **Pourquoi ?** : Avant de redessiner, on supprime l'ancien affichage

```java
double paneWidth = mapPane.getWidth() > 0 ? mapPane.getWidth() : mapPane.getPrefWidth();
double paneHeight = mapPane.getHeight() > 0 ? mapPane.getHeight() : mapPane.getPrefHeight();
```
**Ligne 53-54** : Récupération des dimensions
- `getWidth()` : Largeur réelle (peut être 0 si pas encore calculée)
- `getPrefWidth()` : Largeur préférée (définie dans le FXML)
- **Fallback** : Si les deux sont 0, on utilise 800x600 par défaut

```java
double centreX = paneWidth / 2.0;
double centreY = paneHeight / 2.0;
```
**Ligne 61-62** : Calcul du centre de la carte
- **Point clé** : Le centre de la carte représente (0, 0) dans le système de coordonnées

```java
for (LieuTerrestre env : environnements) {
    float[] pos = env.getPosition();
    if (pos != null && pos.length >= 2) {
        double displayX = centreX + pos[0];
        double displayY = centreY - pos[1];
```
**Ligne 64-68** : Transformation des coordonnées
- `displayX = centreX + pos[0]` : Translation sur X (le centre est à 0)
- `displayY = centreY - pos[1]` : **Inversion sur Y** car JavaFX a Y vers le bas
  - En mathématiques, Y augmente vers le haut
  - En JavaFX, Y augmente vers le bas
  - Donc on soustrait pour inverser

```java
Rectangle rect = new Rectangle(displayX - 10, displayY - 10, 20, 20);
if (env instanceof Ville) {
    rect.setFill(Color.ORANGE);
```
**Ligne 70-73** : Création du rectangle
- `displayX - 10` : Centre le rectangle sur la position (taille 20x20)
- Couleurs différentes selon le type d'environnement

```java
for (EssaimHeterogene essaim : gestionnaireEssaim.getListEssaim()) {
    for (ActifMobile actif : essaim.getEssaim()) {
        float[] coords = actif.getCoordonnees();
        if (coords != null && coords.length >= 2) {
            double displayX = centreX + coords[0];
            double displayY = centreY - coords[1];
```
**Ligne 94-99** : Affichage des actifs
- Même transformation de coordonnées que pour les environnements
- Parcourt tous les essaims, puis tous les actifs de chaque essaim

```java
Circle circle = new Circle(displayX, displayY, 5);
if (actif instanceof ActifAerien) {
    circle.setFill(Color.BLUE);
```
**Ligne 101-104** : Création du cercle
- Rayon de 5 pixels
- Couleurs selon le type : Bleu (aérien), Vert (marin), Rouge (terrestre)

### Chargement des Environnements

```java
private void chargerEnvironnements() {
    Path filePath = Paths.get(ENVIRONNEMENTS_FILE);
```
**Ligne 119-123** : Vérification du fichier
- Format : `Type|Nom|X|Y` ou `Type|Nom|X|Y|MaxAerien|MaxTerrestre|MaxMarin`

```java
switch (type) {
    case "Ville":
        env = new Ville(nom, position);
        break;
    case "HubCommercial":
        int maxAerien = parts.length > 4 ? Integer.parseInt(parts[4]) : 10;
```
**Ligne 142-153** : Création selon le type
- `HubCommercial` : Paramètres optionnels avec valeurs par défaut
- `parts.length > 4 ? ... : 10` : Opérateur ternaire pour les valeurs par défaut

### Points Clés
1. **Système de coordonnées** : Centre = (0, 0)
2. **Inversion Y** : Soustraire Y car JavaFX a Y vers le bas
3. **Nettoyage** : Suppression de tous les éléments graphiques avant redessin
4. **Couleurs** : Différentes selon le type (environnements et actifs)

---

## AlertesPannelController

### Rôle
Affiche les alertes concernant les actifs (autonomie faible, charge élevée, etc.).

### Code Détaillé

```java
public void rafraichirAffichage() {
    alertesVBox.getChildren().clear();
```
**Ligne 24-29** : Nettoyage
- Supprime toutes les alertes précédentes

```java
for (EssaimHeterogene essaim : gestionnaireEssaim.getListEssaim()) {
    for (ActifMobile actif : essaim.getEssaim()) {
        if (actif.getAutonomieActuelle() < (actif.getAutonomieMax() * 0.2)) {
            addAlert(actif.getNom() + ": Autonomie faible!", Color.ORANGE);
```
**Ligne 31-35** : Détection d'autonomie faible
- **Seuil** : 20% de l'autonomie maximale
- `0.2` : Constante magique (devrait être dans une constante)

```java
if (actif.getCharge() > (actif.getChargeTransportable() * 0.8)) {
    addAlert(actif.getNom() + ": Charge élevée!", Color.YELLOW);
```
**Ligne 36-38** : Détection de charge élevée
- **Seuil** : 80% de la charge transportable

```java
if (actif.getEtatOperationnel() == EtatOperationnel.EN_REPARATION || 
    actif.getEtatOperationnel() == EtatOperationnel.HORS_SERVICE) {
    addAlert(actif.getNom() + ": Actif en réparation/hors service!", Color.RED);
```
**Ligne 39-42** : Détection d'état problématique
- Vérifie deux états spécifiques

```java
if (alertesVBox.getChildren().isEmpty()) {
    addAlert("Aucune alerte active.", Color.GREEN);
}
```
**Ligne 46-48** : Message par défaut
- Si aucune alerte, affiche un message positif

```java
private void addAlert(String message, Color color) {
    Label alertLabel = new Label(message);
    alertLabel.setTextFill(color);
    alertesVBox.getChildren().add(alertLabel);
}
```
**Ligne 51-55** : Création dynamique de labels
- `new Label()` : Crée un label JavaFX
- `setTextFill()` : Définit la couleur du texte
- `getChildren().add()` : Ajoute au conteneur VBox

### Points Clés
1. **Alertes dynamiques** : Labels créés à l'exécution
2. **Seuils** : 20% pour autonomie, 80% pour charge
3. **Couleurs** : Orange (avertissement), Rouge (critique), Vert (OK)

---

## Système de Persistance

### Format des Fichiers

#### `data/actifs.txt`
Format : `Type|Nom|Pays|X|Y|Z|Etat|ParamètresSpécifiques...`

**Exemple Camion25T** :
```
Camion25T|Camion1|France|100.0|50.0|0.0|DISPONIBLE
```

**Exemple DroneReconnaissance** :
```
DroneReconnaissance|Drone1|France|100.0|50.0|50.0|DISPONIBLE|120.0|8.0|50.0|0.0|0|500.0|1000.0
```
- Paramètres : vitesseMax|autonomieMax|chargeTransportable|charge|nbPassagers|hauteurMax|distanceEmetteur

**Exemple Bateau** :
```
Bateau|Bateau1|France|100.0|50.0|0.0|DISPONIBLE|60.0|2000.0|5000.0|0.0|10|50.0|3.0|15.0|8.0|25.0
```
- Paramètres : vitesseMax|autonomieMax|chargeTransportable|charge|nbPassagers|distanceCote|tirantDEau|tirantDAir|maitreBau|horsTout

#### `data/essaims.txt`
Format : `Nom|Forme|CentreX|CentreY|CentreZ|Distance|Actif1,Actif2,...`

**Exemple** :
```
Essaim Alpha|ROND|0.0|0.0|0.0|50.0|Drone1,Camion1
```

#### `data/missions.txt`
Format : `AnneeDebut|MoisDebut|JourDebut|AnneeFin|MoisFin|JourFin|NomEssaim|Objectif|Suivi|ResultatsAttendus|ResultatsObserves`

**Exemple** :
```
2024|1|15|2024|1|20|Essaim Alpha|RECONNAISSANCE|PLANIFIEE|Surveiller zone A|null
```

#### `data/environnements.txt`
Format : `Type|Nom|X|Y` ou `Type|Nom|X|Y|MaxAerien|MaxTerrestre|MaxMarin`

**Exemple** :
```
Ville|Paris|100.0|50.0
HubCommercial|Hub Central|0.0|0.0|20|30|15
```

### Pourquoi TXT et pas JSON ?

1. **Classes abstraites** : JSON nécessite des sérialiseurs complexes pour les hiérarchies
2. **Simplicité** : Format pipe-delimited facile à parser
3. **Lisible** : Facile à éditer manuellement si besoin
4. **Pas de dépendances** : Pas besoin de bibliothèque externe

---

## Flux de Données

### Au Démarrage

1. `SPIGAGui.start()` : Charge `FenetrePrincipale.fxml`
2. `FenetrePrincipaleController.initialize()` : Crée `GestionnaireEssaim`
3. `Platform.runLater()` : Attend que tous les FXML soient chargés
4. `CreationPannelController.setGestionnaireEssaim()` :
   - Appelle `chargerActifs()` → Lit `data/actifs.txt`
   - Remplit `actifsDisponibles`
5. `EssaimsPannelController.setGestionnaireEssaim()` :
   - Appelle `chargerEssaims()` → Lit `data/essaims.txt`
   - Utilise `trouverActifParNom()` pour reconstruire les essaims
6. `MissionsPannelController.setGestionnaireEssaim()` :
   - Appelle `chargerMissions()` → Lit `data/missions.txt`
7. `MapController.setGestionnaireEssaim()` :
   - Appelle `chargerEnvironnements()` → Lit `data/environnements.txt`

### Lors de la Création d'un Actif

1. Utilisateur remplit les champs et clique "Créer"
2. `creerActif()` : Valide, crée l'objet, ajoute à `actifsDisponibles`
3. `sauvegarderActifs()` : Écrit dans `data/actifs.txt`
4. `rafraichirListeActifsDisponibles()` : Met à jour les checkboxes
5. `mapController.rafraichirAffichage()` : Met à jour la carte
6. `alertesPannelController.rafraichirAffichage()` : Met à jour les alertes

### Lors de la Création d'un Essaim

1. Utilisateur sélectionne des actifs (checkboxes) et clique "Créer"
2. `creerEssaim()` : Récupère les actifs sélectionnés, crée l'essaim
3. `gestionnaireEssaim.ajouterEssaim()` : Ajoute à la liste du gestionnaire
4. `essaimsPannelController.sauvegarderEssaims()` : Sauvegarde dans `data/essaims.txt`
5. `essaimsPannelController.rafraichirAffichage()` : Met à jour le TreeTableView
6. `rafraichirListeEssaims()` : Met à jour le ComboBox de création de mission

### Lors de la Sélection d'un Actif

1. Utilisateur clique sur un actif dans le TreeTableView
2. `EssaimsPannelController.initialize()` listener détecte le changement
3. `trouverActifParNom()` : Recherche l'actif
4. `detailsActifPannelController.setActifSelectionne()` : Met à jour l'affichage
5. `updateDisplay()` : Affiche les informations selon les checkboxes

---

## Concepts Techniques Importants

### JavaFX FXML

- **FXML** : Format XML pour définir l'interface utilisateur
- **@FXML** : Annotation pour l'injection de dépendances
- **fx:id** : Identifiant dans le FXML correspondant au champ dans le contrôleur
- **fx:include** : Inclusion d'un autre FXML (sous-contrôleur)

### Propriétés Observables

- `StringProperty`, `IntegerProperty`, etc. : Propriétés observables JavaFX
- Permettent le **data binding** : Liaison automatique entre modèle et vue
- Les changements sont propagés automatiquement

### Try-with-Resources

```java
try (BufferedReader reader = Files.newBufferedReader(filePath)) {
    // Utilisation
} // Fermeture automatique
```
- Garantit la fermeture des ressources même en cas d'exception
- Évite les fuites de ressources

### Réflexion Java

```java
Field field = Mission.class.getDeclaredField("timeline");
field.setAccessible(true);
Timeline timeline = (Timeline) field.get(mission);
```
- Accès aux membres privés
- Utilisé ici car le champ `timeline` n'a pas de getter public
- **Attention** : Peut casser si la structure change

### Pattern Observer

- Les listeners JavaFX suivent le pattern Observer
- Quand une propriété change, tous les listeners sont notifiés
- Exemple : `selectedItemProperty().addListener(...)`

---

## Questions Potentielles du Professeur

### Q: Pourquoi utiliser Platform.runLater() ?

**R:** Les fichiers FXML se chargent de manière asynchrone. `Platform.runLater()` garantit que le code s'exécute après que tous les FXML soient chargés et que tous les contrôleurs soient initialisés. Sans cela, on risquerait d'avoir des `NullPointerException` car les sous-contrôleurs ne seraient pas encore injectés.

### Q: Pourquoi deux sources pour trouver un actif (CreationPannelController et EssaimsPannelController) ?

**R:** Les actifs peuvent être dans deux états :
1. **Disponibles** : Dans `actifsDisponibles` de `CreationPannelController` (pas encore dans un essaim)
2. **Assignés** : Dans un essaim du `GestionnaireEssaim`

Lors du chargement des essaims, on doit pouvoir trouver les actifs même s'ils ne sont pas encore dans un essaim. D'où la recherche dans les deux sources.

### Q: Pourquoi utiliser la réflexion pour accéder à `timeline` ?

**R:** Le champ `timeline` dans `Mission` est privé et n'a pas de getter public. On ne peut pas modifier le modèle (contrainte du projet). La réflexion permet d'accéder au champ privé sans modifier le modèle.

### Q: Pourquoi le format TXT et pas JSON ou une base de données ?

**R:** 
1. **Classes abstraites** : JSON nécessite des sérialiseurs complexes pour gérer l'héritage
2. **Simplicité** : Format pipe-delimited facile à parser et à déboguer
3. **Pas de dépendances** : Pas besoin de bibliothèque externe
4. **Lisible** : Facile à éditer manuellement si besoin

### Q: Pourquoi inverser l'axe Y dans MapController ?

**R:** En mathématiques et dans notre modèle, Y augmente vers le haut. En JavaFX (et la plupart des systèmes graphiques), Y augmente vers le bas. Donc on soustrait Y pour inverser : `displayY = centreY - pos[1]`.

### Q: Pourquoi utiliser TreeTableView au lieu de TableView ?

**R:** On a une structure hiérarchique : Essaims → Actifs. `TreeTableView` permet d'afficher cette hiérarchie naturellement avec des nœuds développables/réductibles.

### Q: Comment fonctionne la persistance ?

**R:** 
1. **Chargement** : Au démarrage, chaque contrôleur lit son fichier TXT
2. **Parsing** : Chaque ligne est parsée selon le format pipe-delimited
3. **Reconstruction** : Les objets sont recréés depuis les données parsées
4. **Sauvegarde** : Après chaque modification, le fichier est réécrit complètement

### Q: Pourquoi EssaimData et MissionData ?

**R:** `TreeTableView` nécessite des objets avec des propriétés observables (`StringProperty`). Les classes métier (`EssaimHeterogene`, `Mission`) n'ont pas ces propriétés. Les classes `Data` servent de **wrappers** pour l'affichage.

---

## Conclusion

Cette interface graphique suit les principes SOLID :
- **S**ingle Responsibility : Chaque contrôleur a une responsabilité unique
- **O**pen/Closed : Extensible via les fichiers de configuration
- **D**ependency Inversion : Les contrôleurs dépendent d'abstractions (interfaces)

Le code est modulaire, maintenable et suit les bonnes pratiques JavaFX.

