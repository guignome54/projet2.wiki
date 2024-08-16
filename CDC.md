# Cahier des Charges : Gestion du Cheptel pour Mr. Dupont

## 1. Présentation du Contexte de la Problématique

### 1.1 Client

- **Nom**: Mr. Dupont
- **Profession**: Éleveur

### 1.2 Métier et Besoin

Mr. Dupont est un éleveur qui souhaite rationaliser la gestion de son cheptel pour gagner du temps dans la partie administrative et optimiser le travail en centralisant les informations.

### 1.3 Prestataire

- **Nom**: Guillaume Ladrière

## 2. Profil des Utilisateurs

- **Utilisateur Principal**: Un éleveur cherchant une interface intuitive, riche en informations, mais pas trop complexe.

## 3. Objectif du Projet

- Centraliser les informations relatives aux animaux du cheptel.
- Visualisation des fiches médicales et vaccinations.
- Offrir une interface graphique facile à utiliser pour une gestion simplifiée.

## 4. Fonctionnalités Détaillées

### 4.1 Gestion des Animaux

- **Enregistrement d’un animal** :
  - Informations de base : nom, race, âge, état de santé.
  - Attribution d'un ID unique pour chaque nouvel animal.

- **Modification des informations d’un animal** :
  - Mettre à jour les informations existantes concernant un animal.

- **Voir les informations sur un animal** :
  - Afficher un détail complet des données de l’animal sélectionné.

### 4.2 Gestion des Soins

- **Ajout d’un soin** :
  - Enregistrement des soins médicaux, vaccinations, et traitements administrés à chaque animal.
  - Possibilité d’ajouter des détails : type de soin, date, description.

- **Consultation des soins** :
  - Visualisation de l’historique des soins pour tous les animaux.

- **Suppression des soins** :
  - Supprimer un dossier médical associé à un animal.

### 4.3 Génération de Rapports

- **Rapports sur les animaux** :
  - Génération de rapports sur la composition du cheptel.

- **Rapports sur les soins** :
  - Historique des soins administrés, par période ou par animal.

- **Exportation des rapports** :
  - Conversion des rapports en format PDF.

### 4.4 Interface Utilisateur

- **Interface Graphique (GUI)** :
  - Interface simple et intuitive pour accéder à toutes les données.
  - Organisation claire et intuitive.

- **Système d’Options et de Commandes** :
  - Possibilité d'exécuter des commandes en ligne pour générer les PDF, et définir des alertes.

## 5. Contraintes Techniques

- **Langage de Programmation** : Python 3
- **Base de Données** : SQLite
- **Interface Graphique** : Tkinter
- **Format de Sortie** : PDF (pour les rapports)

## 6. Planning

- **Semaine du 29 juillet** : Rédaction du cahier des charges.
- **Semaine du 5 août** : Développement du projet + méthode pré/post.
- **Semaine du 12 août** : Développement des tests + création du diagramme.

## 7. Budget et Coût

- **Estimation des Coûts** :
  - 1 programmeur junior pendant une semaine = 1200 euros
  - Logiciels et matériels = 100 euros
  - Imprévus (10%) = 120 euros

- **Coût Total Estimé** : 1420 euros
