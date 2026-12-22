# ThermoGuard – Temperature Monitoring System

**Projet académique : Design Patterns en Java**

**Réalisé par :** Yasmina Elhnot et Insaf Hamdane

**Encadré par :** LACHKAR Abdelmonaime

**Établissement :** École Nationale des Sciences Appliquées

## 1. Présentation du projet

ThermoGuard est une application Java de surveillance de température permettant de simuler le fonctionnement d'un système de contrôle thermique.

L'application reçoit une température, la convertit si nécessaire, puis la compare à un seuil prédéfini. Lorsque la température dépasse ce seuil, une alerte est déclenchée et une notification est générée par Email ou SMS.

L'objectif principal du projet est de mettre en pratique trois Design Patterns afin de proposer une architecture modulaire, flexible et facile à maintenir.

## 2. Problématiques et solutions apportées par les Design Patterns

### 1. Adapter Pattern (Structurel)

**Problématique :** Le système peut recevoir des températures provenant de sources utilisant différentes unités, notamment Fahrenheit et Celsius. Ces formats sont incompatibles avec l'interface attendue par l'application.

**Solution :** Le pattern Adapter permet d'adapter les données reçues en convertissant les températures Fahrenheit en Celsius, sans modifier le composant d'origine.

### 2. Command Pattern (Comportemental)

**Problématique :** Les différentes actions de l'application, comme lire la température, acquitter une alerte ou vider l'historique, peuvent rendre l'interface graphique fortement dépendante de la logique métier.

**Solution :** Le pattern Command encapsule chaque action dans un objet indépendant, permettant de séparer le déclenchement d'une opération de son exécution.

### 3. Factory Method Pattern (Créationnel)

**Problématique :** Le système doit pouvoir générer différents types de notifications, notamment Email et SMS, sans dépendre directement de leurs classes concrètes.

**Solution :** Le pattern Factory Method délègue la création des objets de notification à des méthodes de fabrication, facilitant l'ajout de nouveaux moyens de communication.

## 3. Fonctionnement général

1. L'utilisateur saisit une température pour simuler une mesure de capteur.
2. L'application adapte la température en Celsius si nécessaire.
3. La température est comparée au seuil configuré.
4. Si le seuil est dépassé, une alerte est déclenchée.
5. Une notification Email ou SMS est créée selon le choix de l'utilisateur.

## 4. Technologies utilisées

- Java 21
- Java Swing
- Programmation orientée objet
- UML
- Design Patterns

**Remarque :** Les mesures du capteur et les notifications sont simulées dans cette version du projet.