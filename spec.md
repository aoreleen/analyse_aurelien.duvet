# Document de Spécifications Fonctionnelles Détaillées (SRS)

## Système de Gestion d'Ateliers de Réparation de Vélos

**Version :** 1.1 - Post-Audit Qualité  
**Date :** 19 novembre 2025  
**Auteur :** Aurélien Duvet  
**Projet :** Analyse - Telecom Nancy SEM7


---

## Table des Matières

1. [Introduction](#1-introduction)
   - 1.1. [Objectif](#11-objectif)
   - 1.2. [Portée du Système](#12-portée-du-système)
   - 1.3. [Définitions, Acronymes et Abréviations](#13-définitions-acronymes-et-abréviations)
   - 1.4. [Références](#14-références)
   - 1.5. [Vue d'Ensemble du Document](#15-vue-densemble-du-document)
2. [Description Générale](#2-description-générale)
   - 2.1. [Perspective du Produit](#21-perspective-du-produit)
   - 2.2. [Fonctions du Produit](#22-fonctions-du-produit)
   - 2.3. [Caractéristiques des Utilisateurs](#23-caractéristiques-des-utilisateurs)
   - 2.4. [Contraintes Générales](#24-contraintes-générales)
   - 2.5. [Hypothèses et Dépendances](#25-hypothèses-et-dépendances)
3. [Exigences Spécifiques](#3-exigences-spécifiques)
   - 3.1. [Exigences Fonctionnelles](#31-exigences-fonctionnelles)
     - 3.1.1. [Priorisation Fonctionnelle (MoSCoW)](#311-priorisation-fonctionnelle-moscow)
     - 3.1.2. [Exigences d'Administration](#312-exigences-dadministration)
   - 3.2. [Exigences d'Interface Externe](#32-exigences-dinterface-externe)
   - 3.3. [Exigences Non Fonctionnelles](#33-exigences-non-fonctionnelles)
   - 3.4. [Exigences relatives à la Base de Données](#34-exigences-relatives-à-la-base-de-données)
   - 3.5. [Conformité Légale et Réglementaire](#35-conformité-légale-et-réglementaire)
4. [Modèle de Données](#4-modèle-de-données)
5. [Annexes](#5-annexes)
   - 5.1. [Glossaire](#51-glossaire)
   - 5.2. [Références aux Documents Sources](#52-références-aux-documents-sources)
   - 5.3. [Matrice de Traçabilité](#53-matrice-de-traçabilité)
   - 5.4. [Plan de Tests (Synthèse)](#54-plan-de-tests-synthèse)
   - 5.5. [Dictionnaire de Données (Tabulaire)](#55-dictionnaire-de-données-tabulaire)

---

## 1. Introduction

### 1.1. Objectif

Ce document de spécifications fonctionnelles détaillées (SRS) définit les exigences complètes pour le développement d'un système de gestion intégré destiné aux ateliers de réparation de vélos. Le système vise à optimiser la gestion des rendez-vous, des interventions, des stocks de pièces détachées, de la relation client et des opérations commerciales.

### 1.2. Portée du Système

Le système couvrira les domaines fonctionnels suivants :

- **Gestion des rendez-vous** : Prise de rendez-vous en ligne, planification et affectation des techniciens
- **Gestion des interventions** : Suivi des réparations, historique, gestion des tâches quotidiennes
- **Gestion des stocks** : Suivi des pièces détachées, alertes de seuils critiques, suggestions de commandes
- **Gestion commerciale** : Devis, facturation, paiements en ligne et mobiles
- **Optimisation des tournées** : Calcul d'itinéraires optimisés pour les interventions à domicile
- **Reporting et analyses** : Génération de rapports sur les stocks, les fournisseurs, les coûts
- **Fidélisation client** : Collecte d'avis, programme de fidélité
- **Mode hors-ligne** : Accès aux données essentielles sans connexion internet

Le système supportera jusqu'à **200 ateliers** et **300 utilisateurs simultanés** en période de pointe.

### 1.3. Définitions, Acronymes et Abréviations

- **SRS** : Software Requirements Specification (Spécifications des Exigences Logicielles)
- **ETA** : Estimated Time of Arrival (Temps d'Arrivée Estimé)
- **RGPD** : Règlement Général sur la Protection des Données
- **TPE** : Terminal de Paiement Électronique
- **API** : Application Programming Interface
- **PCI-DSS** : Payment Card Industry Data Security Standard
- **MTTR** : Mean Time To Repair (Temps Moyen de Réparation)
- **SLA** : Service Level Agreement
- **CSV/XLSX/PDF** : Formats de fichiers d'export
- **MoSCoW** : Must have, Should have, Could have, Won't have (Méthode de Priorisation)

### 1.4. Références

- Document des besoins fonctionnels (`besoinsfonctionnels.md`)
- Document des besoins non fonctionnels (`besoinsnonfonctionnels.md`)
- Modèle de données UML (`modeldedonnees.puml`)
- Entretiens utilisateurs (`interviews.md`, `report_interview.md`)

### 1.5. Vue d'Ensemble du Document

Ce document est structuré selon le standard IEEE 830 pour les spécifications d'exigences logicielles. La section 2 présente une vue d'ensemble du système, la section 3 détaille les exigences fonctionnelles et non fonctionnelles, et la section 4 présente le modèle de données.

---

## 2. Description Générale

### 2.1. Perspective du Produit

Le système de gestion d'ateliers de réparation de vélos est une solution intégrée qui remplacera les processus manuels et les outils disparates actuellement utilisés. Il s'intégrera avec :

- Des API de cartographie et de calcul de trafic (pour l'optimisation des tournées)
- Des prestataires de paiement en ligne sécurisés
- Des terminaux de paiement électronique (TPE) mobiles
- D'éventuels systèmes CRM/ERP existants

Le système sera déployé **on-premise** sur infrastructure Debian/open-source.

### 2.2. Fonctions du Produit

Les principales fonctions du système sont organisées en modules :

#### **Module Rendez-vous et Planning**
- Prise de rendez-vous en ligne par les clients
- Gestion du planning des interventions
- Affectation automatique ou manuelle des techniciens
- Notifications et rappels automatiques

#### **Module Interventions**
- Gestion des interventions (atelier et domicile)
- Liste de tâches quotidiennes pour les mécaniciens
- Historique des réparations par vélo/client
- Mode hors-ligne pour les techniciens mobiles

#### **Module Stocks**
- Suivi en temps réel des stocks de pièces détachées
- Décrémentation automatique lors des interventions
- Alertes de seuils critiques
- Suggestions et validation de commandes fournisseurs
- Rapports de rotation, d'utilisation et de coûts

#### **Module Commercial**
- Génération et acceptation de devis en ligne
- Facturation automatique
- Paiement en ligne et via TPE mobile
- Gestion des encaissements

#### **Module Logistique**
- Optimisation des tournées des techniciens
- Calcul d'ETA (temps d'arrivée estimé)
- Information client en temps réel

#### **Module Reporting et Analyse**
- Rapports de stock (rotation, articles utilisés, coûts)
- Rapports fournisseurs (délais, qualité, prix)
- Exports en CSV, XLSX, PDF

#### **Module Fidélisation**
- Collecte d'avis et notes clients
- Programme de fidélité (points)

#### **Module Administration (Nouveau)**
- Gestion des comptes employés et rôles
- Paramétrage des ateliers et véhicules

### 2.3. Caractéristiques des Utilisateurs

| Profil Utilisateur | Description | Compétences Techniques | Fonctions Principales |
|:-------------------|:------------|:----------------------|:---------------------|
| **Client** | Particulier souhaitant faire réparer son vélo | Utilisation web/mobile basique | Prise de RDV, suivi, paiement, avis |
| **Technicien/Mécanicien** | Professionnel effectuant les réparations | Utilisation d'applications mobiles | Interventions, consultation planning, historique |
| **Apprenti** | Technicien en formation | Utilisation d'applications mobiles | Interventions assistées, tâches quotidiennes |
| **Responsable des ateliers** | Gestionnaire du planning et des affectations | Utilisation d'outils de gestion | Planification, affectation, supervision, administration |
| **Responsable des stocks** | Gestionnaire des pièces et fournisseurs | Utilisation d'outils de gestion | Stocks, commandes, rapports |
| **Directeur des ateliers** | Direction opérationnelle | Consultation de tableaux de bord | Vision globale, reporting, décisions |
| **Administrateur IT** | Responsable technique du système | Compétences techniques avancées | Configuration, intégrations, maintenance, administration |

### 2.4. Contraintes Générales

- **CO-001** : Le système doit être déployable on-premise sur infrastructure Debian/open-source
- **CO-002** : Toutes les données sensibles doivent être chiffrées en transit (TLS) et au repos (AES)
- **CO-003** : Le système doit être conforme RGPD
- **CO-004** : Les intégrations de paiement doivent respecter les standards PCI-DSS
- **CO-005** : L'architecture doit supporter 200 ateliers et 300 utilisateurs simultanés
- **CO-006** : Le mode hors-ligne doit fonctionner au minimum **60 minutes**

### 2.5. Hypothèses et Dépendances

- **HY-001** : Les ateliers disposent d'une connexion internet stable
- **HY-002** : Les techniciens mobiles disposent de smartphones ou tablettes
- **HY-003** : Les API de cartographie tierces (ex: OpenStreetMap, Google Maps) sont accessibles. **Choix de l'API de cartographie (ex: OpenStreetMap) sera figé en phase de conception.**
- **HY-004** : Un prestataire de paiement en ligne compatible est disponible. **Choix du prestataire de paiement (ex: Stripe) sera figé en phase de conception.**
- **HY-005** : Les TPE mobiles peuvent s'intégrer via API ou SDK standard

---

## 3. Exigences Spécifiques

### 3.1. Exigences Fonctionnelles

#### FR1 - Prendre un rendez-vous (Must Have)

**Description** : Le système doit permettre à un client de réserver un créneau pour une réparation et obtenir une confirmation explicite sans appel téléphonique.

**Acteurs** : Client, Responsable des ateliers, Technicien

**Prérequis** :
- Client authentifié ou ayant renseigné ses coordonnées
- Disponibilité d'au moins un créneau libre dans le planning

**Postconditions** :
- Rendez-vous créé et affiché dans le planning
- Notification de confirmation envoyée au client et au technicien

**Contraintes** :
- Empêcher les doubles réservations sur le même créneau et ressource

**Cas alternatifs** :
- Si le client utilise un formulaire web sans choix de créneau, le système propose des créneaux disponibles et déclenche un appel ou un message de confirmation.
- **Annulation/Report (Nouveau)** : Le client doit pouvoir annuler ou reporter un RDV via un lien sécurisé. Le Responsable des ateliers reçoit une notification de l'action pour valider la libération du créneau.

**Critères d'acceptation** :
- **Critère 1** : Le client peut sélectionner un créneau disponible et le valider.
- **Critère 2** : Une confirmation est envoyée en moins de **5 minutes**.
- **Critère 3** : Le système doit garantir l'absence de double réservation sur la même ressource (technicien/atelier) et le même créneau.
- **Critère 4 (Nouveau)** : Le RDV annulé/reporté doit mettre à jour le statut du RDV (`RendezVous.statut`) dans les **60 secondes** suivant l'action.

---

#### FR2 - Gérer le planning des interventions (Must Have)

**Description** : Le système doit permettre au Responsable des ateliers de planifier et d'affecter des interventions à des techniciens.

**Acteurs** : Responsable des ateliers, Technicien, Directeur des ateliers

**Prérequis** :
- Liste des techniciens et leurs disponibilités
- Vue des créneaux déjà réservés

**Postconditions** :
- Planning mis à jour en temps réel
- Techniciens notifiés des modifications

**Contraintes** :
- Respecter les compétences/contraintes horaires des techniciens
- Gérer ateliers et interventions à domicile séparément

**Cas alternatifs** :
- Le système propose une affectation automatique basée sur compétences et disponibilité ; le responsable peut la valider ou la modifier.

**Critères d'acceptation** :
- **Critère 1** : L'interface de planification doit afficher les disponibilités et contraintes en temps réel (< 1 seconde de latence).
- **Critère 2** : L'affectation manuelle ou automatique d'une intervention doit être enregistrée et visible sur le planning du technicien en moins de **5 secondes**.

---

#### FR3 - Notifier un nouveau rendez-vous (Must Have)

**Description** : Le système doit permettre au technicien de recevoir une notification pour chaque nouveau rendez-vous.

**Acteurs** : Technicien, Responsable des ateliers

**Prérequis** :
- Technicien inscrit et configuré pour notifications
- Canal de notification disponible (application ou email)

**Postconditions** :
- Notification délivrée et affichée sur le dispositif du technicien

**Contraintes** :
- Notifications critiques livrées en temps quasi réel (< 60s)

**Cas alternatifs** :
- Si l'application n'est pas disponible, le système envoie une notification par email.

**Critères d'acceptation** :
- **Critère 1** : 95% des notifications pour un nouveau RDV doivent être délivrées en moins de **60 secondes** (selon PERF-001).
- **Critère 2** : L'alerte doit être visible dans l'application mobile même si celle-ci n'est pas au premier plan.

---

#### FR4 - Proposer une liste de tâches quotidienne (Must Have)

**Description** : Le système doit permettre au mécanicien de consulter une liste de tâches proposée pour la journée.

**Acteurs** : Mécanicien, Apprenti

**Prérequis** :
- Planning du jour publié
- Statut des interventions et priorités renseignés

**Postconditions** :
- Liste de tâches affichée et actualisable
- Possibilité de marquer les tâches comme réalisées

**Contraintes** :
- La liste doit tenir compte des urgences et des indisponibilités

**Cas alternatifs** :
- L'utilisateur peut filtrer la liste par urgence, type d'intervention ou atelier.

**Critères d'acceptation** :
- **Critère 1** : La liste des tâches quotidiennes doit s'afficher en moins de **2 secondes** lors du chargement initial (selon PERF-003).
- **Critère 2** : La modification du statut d'une tâche doit être enregistrée et répercutée dans le planning du ResponsableAtelier en moins de **5 secondes**.

---

#### FR5 - Envoyer confirmations et rappels (Must Have)

**Description** : Le système doit envoyer automatiquement des confirmations et rappels de rendez-vous aux clients.

**Acteurs** : Client, Technicien

**Prérequis** :
- Coordonnées client enregistrées
- Canal de notification choisi (email, SMS, app)

**Postconditions** :
- Confirmation envoyée peu après la réservation
- Rappels programmés (la veille, quelques heures avant)

**Contraintes** :
- Confirmation initiale livrée en quelques minutes
- Rappels adaptables par canal

**Cas alternatifs** :
- Le système peut émettre un appel automatisé si configuré.

**Critères d'acceptation** :
- **Critère 1** : La confirmation initiale doit être livrée au client en moins de **3 minutes** après la validation du RDV.
- **Critère 2** : Le système doit pouvoir être configuré pour envoyer des rappels par SMS, Email et/ou Notification Push.

---

#### FR6 - Consulter l'historique des réparations (Must Have)

**Description** : Le système doit permettre de consulter l'historique complet des interventions d'un vélo ou d'un client.

**Acteurs** : Mécanicien, Responsable des ateliers, Client (accès restreint)

**Prérequis** :
- Fiches d'intervention numérisées et associées au vélo/client

**Postconditions** :
- Historique affiché avec dates, pièces et opérations effectuées

**Contraintes** :
- Accès soumis aux droits et RGPD

**Cas alternatifs** :
- L'utilisateur peut exporter l'historique en PDF.

**Critères d'acceptation** :
- **Critère 1** : L'historique complet pour un vélo/client donné doit être affiché en moins de **1 seconde** (selon PERF-003).
- **Critère 2** : L'export de l'historique en PDF doit être généré et téléchargeable en moins de **5 secondes**.

---

#### FR7 - Décrementer automatiquement le stock (Must Have)

**Description** : Le système doit déclencher automatiquement la décrémentation des quantités de pièces lors d'une intervention.

**Acteurs** : Mécanicien, Responsable des stocks

**Prérequis** :
- Pièces utilisées correctement sélectionnées dans la fiche d'intervention
- Accès au module stock

**Postconditions** :
- Quantités en stock mises à jour immédiatement
- Journal d'opération enregistré

**Contraintes** :
- Le mécanicien doit confirmer l'utilisation des pièces
- Opération horodatée et traçable

**Cas alternatifs** :
- Le responsable peut valider manuellement les sorties de stock.

**Critères d'acceptation** :
- **Critère 1** : La décrémentation des quantités doit être effective dans la base de données en moins de **300ms** après validation (transaction ACID).
- **Critère 2** : Le solde du stock affiché dans l'interface doit être précis à **100%** après chaque décrémentation.

---

#### FR8 - Alerter en cas de seuil critique de stock (Must Have)

**Description** : Le système doit envoyer une alerte lorsqu'une référence atteint un seuil critique.

**Acteurs** : Responsable des stocks, Responsable des ateliers

**Prérequis** :
- Seuils de stock configurés pour chaque référence
- Mécanisme de notification actif

**Postconditions** :
- Alerte envoyée au responsable et affichée dans le tableau de bord
- Action recommandée (commande, transfert) proposée

**Contraintes** :
- Alertes critiques livrées en temps quasi réel

**Cas alternatifs** :
- Le système peut escalader vers un supérieur si l'alerte n'est pas traitée dans les 24 heures.

**Critères d'acceptation** :
- **Critère 1** : L'alerte doit être déclenchée et livrée au Responsable des stocks en moins de **60 secondes** après le dépassement du seuil (selon PERF-002).
- **Critère 2** : Le tableau de bord du Responsable des stocks doit afficher un compteur d'alertes non traitées.

---

#### FR9 - Proposer des suggestions de commande (Should Have)

**Description** : Le système doit générer des suggestions de commande pour les références sous seuil.

**Acteurs** : Responsable des stocks, Approvisionnement

**Prérequis** :
- Algorithme de suggestion basé sur seuils et rotation activé
- Données historiques de consommation disponibles

**Postconditions** :
- Liste de suggestions affichée avec quantités recommandées
- Possibilité de modifier ou d'approuver chaque suggestion

**Contraintes** :
- Le responsable conserve la validation finale des commandes

**Cas alternatifs** :
- Le système peut être configuré pour des commandes automatiques avec SLA.

**Critères d'acceptation** :
- **Critère 1** : La génération de la liste de suggestions pour 10 000 références doit prendre moins de **5 secondes**.
- **Critère 2** : La quantité suggérée doit être calculée sur la base de la moyenne de consommation des 3 derniers mois + la quantité critique.

---

#### FR10 - Valider une commande fournisseur (Must Have)

**Description** : Le système doit permettre la validation manuelle d'une commande proposée.

**Acteurs** : Responsable des stocks, Fournisseur

**Prérequis** :
- Suggestion de commande générée
- Fournisseurs configurés

**Postconditions** :
- Commande envoyée au fournisseur ou mise en file d'attente
- Statut de la commande journalisé

**Contraintes** :
- Validation requise pour déclencher l'envoi effectif

**Cas alternatifs** :
- Configuration possible de règles de pré-approbation pour références récurrentes.

**Critères d'acceptation** :
- **Critère 1** : La validation et l'envoi (ou mise en file d'attente) de la commande doivent s'effectuer en moins de **1 seconde**.
- **Critère 2** : Le statut de la commande (`Commande.statut`) doit passer à "Envoyée" (ou équivalent) après validation.

---

#### FR11 - Générer rapport de rotation des stocks (Should Have)

**Description** : Le système doit générer un rapport sur le taux de rotation des références.

**Acteurs** : Responsable des stocks

**Prérequis** :
- Historique des sorties et entrées disponible

**Postconditions** :
- Rapport exportable et affiché dans l'interface

**Contraintes** :
- Période de calcul configurable (mensuelle, trimestrielle)

**Cas alternatifs** :
- Le rapport peut être généré automatiquement et envoyé par email.

**Critères d'acceptation** :
- **Critère 1** : Le rapport (y compris les calculs) doit être généré et affiché en moins de **5 secondes**.
- **Critère 2** : Le taux de rotation doit être calculé selon la formule (Coût des marchandises vendues / Valeur moyenne du stock).

---

#### FR12 - Générer rapport des articles les plus utilisés (Must Have)

**Description** : Le système doit lister les articles les plus utilisés pour prioriser les achats.

**Acteurs** : Responsable des stocks

**Prérequis** :
- Données d'utilisation des pièces sur la période sélectionnée

**Postconditions** :
- Classement affiché et exportable

**Contraintes** :
- Tri possible par atelier, par période ou global

**Cas alternatifs** :
- Présentation sous forme de graphique.

**Critères d'acceptation** :
- **Critère 1** : Le classement des 100 articles les plus utilisés doit être affiché en moins de **1 seconde**.
- **Critère 2** : Le rapport doit permettre un tri par quantité utilisée et par valeur financière.

---

#### FR13 - Générer rapport fournisseurs (Should Have)

**Description** : Le système doit produire un rapport sur les fournisseurs (délais, qualité, prix).

**Acteurs** : Responsable des stocks, Achats

**Prérequis** :
- Historique des commandes et réceptions
- Évaluations qualité saisies

**Postconditions** :
- Rapport montrant délais moyens, taux de respect et évolution des prix

**Contraintes** :
- Données consolidées par référence et période

**Cas alternatifs** :
- Rapport formaté pour négociations fournisseurs.

**Critères d'acceptation** :
- **Critère 1** : Le délai de livraison moyen (DLM) des 10 principaux fournisseurs doit être calculé sur les 6 derniers mois.
- **Critère 2** : Le taux de conformité doit être affiché (Quantité conforme/Quantité totale reçue).

---

#### FR14 - Générer rapport des coûts de stock (Must Have)

**Description** : Le système doit générer un rapport sur le coût moyen des pièces en stock.

**Acteurs** : Responsable des stocks, Direction financière

**Prérequis** :
- Coûts d'achat enregistrés
- Valeur des sorties et entrées

**Postconditions** :
- Rapport exportable montrant coût moyen et valeur totale du stock

**Contraintes** :
- Calcul basé sur méthode de valorisation configurable (ex: Coût Moyen Unitaire Pondéré - CMUP)

**Cas alternatifs** :
- Rapport mensuel automatique envoyé à la direction.

**Critères d'acceptation** :
- **Critère 1** : La valeur totale du stock doit être calculée et affichée avec une précision d'au moins 2 décimales.
- **Critère 2** : Le rapport doit être exportable en XLSX.

---

#### FR15 - Optimiser les tournées des techniciens (Should Have)

**Description** : Le système doit calculer un itinéraire optimisé pour les rendez-vous du jour.

**Acteurs** : Technicien, Responsable des ateliers, Administrateur IT

**Prérequis** :
- API de cartographie configurée
- Liste des rendez-vous du jour et contraintes horaires

**Postconditions** :
- Itinéraire optimisé communiqué au technicien
- Temps estimés et ordre de tournée affichés

**Contraintes** :
- Prendre en compte données trafic si disponible

**Cas alternatifs** :
- L'utilisateur peut choisir d'optimiser pour distance ou durée.

**Critères d'acceptation** :
- **Critère 1** : L'itinéraire calculé pour une tournée de 10 arrêts doit être retourné en moins de **3 secondes**.
- **Critère 2** : L'ordre de passage proposé doit réduire la distance totale de l'itinéraire initial de plus de **10%**.

---

#### FR16 - Estimer le temps de trajet (ETA) (Must Have)

**Description** : Le système doit fournir une estimation du temps de trajet entre rendez-vous.

**Acteurs** : Technicien, Client

**Prérequis** :
- API de routage et données trafic accessibles
- Position de départ connue

**Postconditions** :
- ETA affiché par segment et pour l'arrivée prévue

**Contraintes** :
- Estimation doit prendre en compte le trafic en temps réel si disponible

**Cas alternatifs** :
- ETA basé sur conditions historiques si données trafic indisponibles.

**Critères d'acceptation** :
- **Critère 1** : L'affichage de l'ETA doit être rafraîchi toutes les **60 secondes** si le technicien est en déplacement.
- **Critère 2** : La précision de l'ETA doit être de +/- **10 minutes** (selon FR17).

---

#### FR17 - Informer le client de l'ETA du technicien (Should Have)

**Description** : Le système doit communiquer l'estimation d'arrivée du technicien au client.

**Acteurs** : Client, Technicien

**Prérequis** :
- Technicien a partagé sa position ou le planning
- Canal de notification configuré

**Postconditions** :
- Client reçoit ETA actualisé
- Marge d'erreur communiquée

**Contraintes** :
- Marge d'erreur acceptable : +/- 10 minutes

**Cas alternatifs** :
- Alerte si l'ETA change de plus de 10 minutes.

**Critères d'acceptation** :
- **Critère 1** : Le client reçoit une notification (SMS/Email) si l'ETA est dans l'heure suivante.
- **Critère 2** : L'alerte de changement d'ETA doit être envoyée si la modification est supérieure à **10 minutes** par rapport à l'ETA précédent.

---

#### FR18 - Accéder hors-ligne aux données essentielles (Must Have)

**Description** : Le système doit permettre l'accès hors-ligne au planning, coordonnées clients et historique.

**Acteurs** : Technicien, Administrateur IT

**Prérequis** :
- Cache local initialisé et synchronisé avant déconnection
- Autorisation et chiffrement local configurés

**Postconditions** :
- Données essentielles disponibles localement
- Actions saisies en local mises en queue de synchronisation

**Contraintes** :
- Durée opérationnelle hors-ligne : au moins **60 minutes** (Valeur fixée)
- Données locales chiffrées (SEC-001)

**Cas alternatifs** :
- Mode lecture seule si espace local limité.

**Critères d'acceptation** :
- **Critère 1** : Le technicien doit pouvoir consulter 100% du planning du jour et des coordonnées clients sans connexion pendant **60 minutes** (selon ACCESS-001).
- **Critère 2** : La saisie d'une intervention hors ligne doit être possible et mise en file d'attente (queue de synchronisation).

---

#### FR19 - Synchroniser les données après offline (Must Have)

**Description** : Le système doit synchroniser les données locales avec le serveur après reconnexion.

**Acteurs** : Technicien, Administrateur IT

**Prérequis** :
- Connexion réseau disponible
- Mécanisme de résolution de conflits défini

**Postconditions** :
- Données locales envoyées et intégrées au système central
- Conflits détectés et présentés pour résolution

**Contraintes** :
- Synchronisation contrôlable par l'utilisateur avec option d'auto-sync
- Processus journalisé pour audit

**Cas alternatifs** :
- Un administrateur peut forcer une synchronisation.
- **Résolution de Conflits (CRITIQUE)** : En cas de modification concurrente (Offline vs. Serveur), la règle appliquée par défaut est **Priorité à la dernière écriture (Last Write Wins - LWW)**, l'événement étant déterminé par l'`horodatage` du log de modification. Si l'utilisateur est `ResponsableAtelier`, le conflit est signalé pour résolution manuelle.

**Critères d'acceptation** :
- **Critère 1** : Après reconnexion, 100% des données saisies hors-ligne doivent être synchronisées avec le serveur en moins de **10 secondes** (pour un lot de 5 interventions).
- **Critère 2** : En cas de conflit (LWW), le log doit conserver l'enregistrement de l'opération perdue pour audit (MAINT-001).

---

#### FR20 - Générer un devis en ligne (Must Have)

**Description** : Le système doit permettre la génération et l'acceptation de devis en ligne.

**Acteurs** : Client, Technicien, Responsable des ateliers

**Prérequis** :
- Catalogue pièces et tarifs actualisés
- Modèle de devis configuré

**Postconditions** :
- Devis envoyé au client et possibilité d'acceptation en ligne
- Acceptation journalisée

**Contraintes** :
- Devis lié à la fiche d'intervention
- Modification du devis déclenche une notification

**Cas alternatifs** :
- Le client peut accepter partiellement le devis.

**Critères d'acceptation** :
- **Critère 1** : Un devis doit être généré en PDF et envoyé au client par email en moins de **5 secondes**.
- **Critère 2** : L'acceptation en ligne par le client doit mettre à jour le statut du devis (`Devis.statut`) immédiatement.

---

#### FR21 - Proposer paiement en ligne (Must Have)

**Description** : Le système doit permettre le paiement en ligne lors de la prise ou confirmation du rendez-vous.

**Acteurs** : Client, Administrateur IT

**Prérequis** :
- Intégration d'un prestataire de paiement sécurisé (HY-004)
- Page de paiement conforme aux standards

**Postconditions** :
- Paiement enregistré et facture générée
- Statut du rendez-vous mis à jour

**Contraintes** :
- Respect des standards bancaires et sécurité des flux (PCI-DSS)

**Cas alternatifs** :
- Réservation sans paiement avec rappel/facturation ultérieure.
- **Échec de Paiement (Nouveau)** : En cas d'échec de paiement, la facture est mise à jour au statut "Imp unpaid" et un système de relance client (email/SMS) est déclenché 15 minutes après l'échec.

**Critères d'acceptation** :
- **Critère 1** : L'enregistrement d'un paiement réussi doit être effectué en moins de **500ms** (selon PERF-003).
- **Critère 2** : Le système ne doit stocker aucune donnée de carte bancaire (SEC-002).

---

#### FR22 - Encaisser via TPE mobile (Must Have)

**Description** : Le système doit permettre l'encaissement sur place via un TPE mobile.

**Acteurs** : Technicien, Administrateur IT

**Prérequis** :
- TPE mobile intégré et configuré
- Connexion sécurisée entre TPE et système

**Postconditions** :
- Paiement confirmé et enregistré dans la fiche intervention
- Reçu/facture remis au client

**Contraintes** :
- Conformité aux protocoles bancaires
- Journalisation des transactions

**Cas alternatifs** :
- Paiement manuel temporaire si TPE indisponible.
- **Remboursement/Annulation (Nouveau)** : Le Technicien ou le Responsable des ateliers doit pouvoir initier un remboursement partiel ou total via le TPE/l'application. Le statut de la facture associée (`Facture.statut`) doit être mis à jour à "Remboursée" ou "Partiellement remboursée" et l'action journalisée.

**Critères d'acceptation** :
- **Critère 1** : L'encaissement via TPE doit être validé et enregistré dans le système en moins de **2 secondes**.
- **Critère 2** : Chaque transaction TPE doit générer une entrée dans la table `Paiement` et la table `Log`.

---

#### FR23 - Émettre une facture après intervention (Must Have)

**Description** : Le système doit générer une facture après chaque intervention.

**Acteurs** : Technicien, Responsable des ateliers, Client

**Prérequis** :
- Détails de l'intervention et pièces utilisées enregistrés
- Tarifs et TVA configurés

**Postconditions** :
- Facture générée en PDF et envoyée au client
- Enregistrement comptable possible

**Contraintes** :
- Format PDF standard
- Conservation conforme RGPD

**Cas alternatifs** :
- Facture proforma temporaire pour accord sur place.

**Critères d'acceptation** :
- **Critère 1** : La génération de la facture doit être instantanée après la clôture de l'intervention (< 1 seconde).
- **Critère 2** : Le numéro de facture doit être séquentiel et unique (LEGAL-002).

---

#### FR24 - Exporter des rapports (Must Have)

**Description** : Le système doit permettre le téléchargement de rapports en CSV, XLSX et PDF.

**Acteurs** : Responsable marketing, Responsable des stocks, Technicien

**Prérequis** :
- Données filtrées ou période sélectionnée
- Format d'export choisi

**Postconditions** :
- Fichier exporté téléchargeable
- Métadonnées d'export conservées

**Contraintes** :
- Exports conformes aux formats standards

**Cas alternatifs** :
- Exports programmés périodiques par email.

**Critères d'acceptation** :
- **Critère 1** : L'export d'un jeu de données de 5 000 lignes doit être initié en moins de **3 secondes**.
- **Critère 2** : Les fichiers exportés doivent s'ouvrir correctement avec Microsoft Excel, LibreOffice et un éditeur de texte standard.

---

#### FR25 - Collecter avis et notes clients (Could Have)

**Description** : Le système doit permettre aux clients de laisser une note et un commentaire après intervention.

**Acteurs** : Client, Responsable marketing, Directeur des ateliers

**Prérequis** :
- Envoi automatique d'enquête après clôture
- Canal de retour configuré

**Postconditions** :
- Avis enregistré et consultable
- Notification au responsable marketing

**Contraintes** :
- Respect de l'anonymat si demandé

**Cas alternatifs** :
- Relance si pas de réponse après X jours.

**Critères d'acceptation** :
- **Critère 1** : Le client doit pouvoir laisser une note de 1 à 5 étoiles (champ `AvisClient.note`) sans autre information obligatoire.
- **Critère 2** : La notification au Responsable marketing doit être envoyée immédiatement si la note est inférieure à 3/5.

---

### 3.1.1. Priorisation Fonctionnelle (MoSCoW)

| Exigence | Priorisation (MoSCoW) | Rationale |
|:---|:---|:---|
| FR1 - Prendre un rendez-vous | **Must Have** | Cœur du service client. |
| FR2 - Gérer le planning | **Must Have** | Opérationnel critique, organisation du travail. |
| FR3 - Notifier un nouveau RDV | **Must Have** | Permet l'exécution immédiate du travail. |
| FR4 - Liste de tâches quotidienne | **Must Have** | Outil essentiel pour l'exécution du travail du mécanicien. |
| FR5 - Envoyer confirmations | **Must Have** | Relation client et réduction des 'no-show'. |
| FR6 - Consulter l'historique | **Must Have** | Essentiel pour le diagnostic et la traçabilité. |
| FR7 - Décrémenter stock | **Must Have** | Maintien de l'inventaire précis. |
| FR8 - Alerter seuil critique | **Must Have** | Évite la rupture de stock. |
| FR9 - Suggérer commande | **Should Have** | Optimisation des achats (non bloquant). |
| FR10 - Valider commande | **Must Have** | Processus d'achat de pièces. |
| FR11 - Rapport rotation | **Should Have** | Optimisation de la gestion (non bloquant pour l'opérationnel). |
| FR12 - Rapport articles utilisés | **Must Have** | Aide à la décision pour les achats prioritaires. |
| FR13 - Rapport fournisseurs | **Should Have** | Aide à la négociation (non bloquant). |
| FR14 - Rapport des coûts | **Must Have** | Essentiel pour le suivi financier. |
| FR15 - Optimiser les tournées | **Should Have** | Optimisation logistique (non critique pour la prise de RDV). |
| FR16 - Estimer le temps de trajet | **Must Have** | Information vitale pour la planification et le client. |
| FR17 - Informer le client de l'ETA | **Should Have** | Amélioration de l'expérience client. |
| FR18 - Accès hors-ligne | **Must Have** | Nécessaire pour les techniciens mobiles (CO-006). |
| FR19 - Synchronisation offline | **Must Have** | Assure l'intégrité des données saisies hors ligne. |
| FR20 - Générer un devis | **Must Have** | Processus commercial standard. |
| FR21 - Paiement en ligne | **Must Have** | Nécessaire pour les flux de paiement (PCI-DSS). |
| FR22 - Encaisser TPE mobile | **Must Have** | Nécessaire pour les flux de paiement (PCI-DSS) en mobilité. |
| FR23 - Émettre une facture | **Must Have** | Obligation légale (LEGAL-002). |
| FR24 - Exporter des rapports | **Must Have** | Permet l'analyse et la communication des données. |
| FR25 - Collecter avis | **Could Have** | Fonctionnalité de fidélisation (non critique V1). |
| **FR26 - Gestion des Comptes** | **Must Have** | Administration et sécurité (SEC-004). |
| **FR27 - Récupération et Sécurité** | **Must Have** | Sécurité et continuité de service. |
| **FR28 - Paramétrage des Ateliers** | **Must Have** | Configuration initiale et maintenance des référentiels. |

---

### 3.1.2. Exigences d'Administration

#### FR26 - Gestion des Comptes Employés (Must Have)

**Description** : Le système doit permettre à l'Administrateur IT ou au Responsable des ateliers de gérer le cycle de vie des comptes Employe, y compris l'attribution de rôles/permissions et le verrouillage de compte en cas d'inactivité ou de problème.

**Acteurs** : Administrateur IT, Responsable des ateliers

**Prérequis** :
- Utilisateur avec rôle administrateur ou gestion des comptes
- Politique de mots de passe robuste (SEC-004)

**Postconditions** :
- Compte créé, modifié, supprimé ou verrouillé/déverrouillé
- Historique des modifications journalisé (Log)

**Contraintes** :
- Les permissions doivent être granulaires et basées sur le rôle (SEC-004)

**Critères d'acceptation** :
- **Critère 1** : L'Administrateur doit pouvoir assigner un ou plusieurs `Role` à un `Employe` et cette attribution doit être effective en moins de **1 seconde**.
- **Critère 2** : Le système doit verrouiller un compte après **5 tentatives** de connexion infructueuses (SEC-004).
- **Critère 3** : La création d'un nouvel employé doit mettre à jour les tables `Employe` et `UserRole`.

#### FR27 - Récupération et Sécurité (Must Have)

**Description** : Le système doit implémenter un processus de récupération de mot de passe sécurisé et journaliser tous les événements de connexion et déconnexion des employés.

**Acteurs** : Employe, Administrateur IT

**Prérequis** :
- Email ou téléphone valide enregistré pour l'utilisateur
- Logs actifs (MAINT-001)

**Postconditions** :
- Réinitialisation sécurisée du mot de passe
- Journalisation de la connexion/déconnexion et des tentatives d'accès

**Contraintes** :
- Le lien de réinitialisation doit expirer après **15 minutes**.
- Les mots de passe ne doivent jamais être stockés en clair.

**Critères d'acceptation** :
- **Critère 1** : Le processus de récupération de mot de passe doit utiliser un jeton unique envoyé par email.
- **Critère 2** : Chaque connexion et déconnexion d'un `Employe` doit générer une entrée horodatée dans la table `Log`.

#### FR28 - Paramétrage des Ateliers (Must Have)

**Description** : Le système doit permettre la création, la modification et la suppression des entités `Atelier` et `Vehicule`, et l'affectation des `Employe` et des `Stock` à ces entités.

**Acteurs** : Responsable des ateliers, Administrateur IT

**Prérequis** :
- Accès au module d'administration du référentiel
- Données géographiques pour l'adresse de l'Atelier

**Postconditions** :
- Référentiel des ateliers et véhicules à jour
- Les employés et stocks sont correctement associés à leur lieu de travail/véhicule

**Contraintes** :
- Un `Atelier` doit avoir une `Adresse` (DB-002)

**Critères d'acceptation** :
- **Critère 1** : Le formulaire de création d'un nouvel `Atelier` doit être validé en moins de **1 seconde**.
- **Critère 2** : L'affectation d'un `Employe` ou d'un `Stock` à un `Atelier` doit être enregistrée correctement dans les associations.

---

### 3.2. Exigences d'Interface Externe

#### 3.2.1. Interfaces Utilisateur (UI)

**UI-001 : Interface Web Responsive**
- Le système doit fournir une interface web responsive accessible depuis navigateurs modernes (Chrome, Firefox, Safari, Edge)
- Support des résolutions desktop (1920x1080) et mobile (375x667 minimum)

**UI-002 : Application Mobile**
- Application native ou progressive (PWA) pour iOS et Android
- Support du mode hors-ligne
- Interface optimisée pour l'utilisation sur le terrain

**UI-003 : Accessibilité**
- Conformité aux standards WCAG 2.1 niveau AA
- Support des lecteurs d'écran
- Contraste et taille de police configurables

#### 3.2.2. Interfaces Matérielles

**HW-001 : TPE Mobile**
- Intégration avec terminaux de paiement mobiles standards
- Support des protocoles Bluetooth et/ou USB
- Compatibilité avec lecteurs de cartes bancaires certifiés

#### 3.2.3. Interfaces Logicielles

**SI-001 : API de Cartographie**
- Intégration avec API de cartographie (OpenStreetMap, Google Maps, etc.). **Choix technique à figer : OpenStreetMap est le choix par défaut.**
- Support du calcul d'itinéraires optimisés
- Accès aux données de trafic en temps réel

**SI-002 : API de Paiement**
- Intégration avec prestataire de paiement en ligne (Stripe, PayPal, etc.). **Choix technique à figer : Stripe est le choix par défaut.**
- Support des paiements par carte bancaire
- Conformité PCI-DSS

**SI-003 : API CRM/ERP (optionnel)**
- Exposition d'API REST pour intégration avec systèmes existants
- Support des formats JSON et XML
- Documentation OpenAPI/Swagger

#### 3.2.4. Interfaces de Communication

**CI-001 : HTTPS**
- Toutes les communications chiffrées via HTTPS/TLS 1.3 minimum
- Certificats SSL/TLS valides

**CI-002 : Notifications**
- Support des notifications push (Firebase Cloud Messaging, APNs)
- Support des notifications email (SMTP)
- Support des notifications SMS (API Twilio ou équivalent)

---

### 3.3. Exigences Non Fonctionnelles

#### 3.3.1. Fiabilité

**REL-001 : Disponibilité du système**
- Disponibilité de **99,9%** sur les services critiques (prise de RDV, planning, stocks)
- Vérification : Mesure d'uptime sur 30 jours $\ge 99,9\%$
- MTTR (temps moyen de rétablissement) < 1 heure

**REL-002 : Précision des stocks**
- Tolérance d'erreur des quantités de stock $\le 1\%$
- Vérification : Audit mensuel comparant stock physique et applicatif
- Tests d'intégrité après opérations massives

#### 3.3.2. Performance

**PERF-001 : Notifications critiques**
- **95%** des notifications délivrées en moins de **60 secondes**
- Vérification : Tests de charge et mesure de latence

**PERF-002 : Synchronisation des stocks**
- Latence de synchronisation $\le 1$ heure pour mises à jour standard
- Latence $\le 60$ secondes pour alertes critiques
- Vérification : Mesure de latence sur échantillons d'opérations

**PERF-003 : Temps de réponse**
- Pages web : $\lt 2$ secondes (95e percentile)
- API : $\lt 500$ms (95e percentile)
- Recherche : $\lt 1$ seconde (95e percentile)

#### 3.3.3. Accessibilité

**ACCESS-001 : Mode hors-ligne**
- Fonctionnement hors connexion minimum **60 minutes** (Valeur fixée)
- Accès au planning, coordonnées clients, historique
- Saisie d'interventions en mode déconnecté
- Synchronisation automatique à la reconnexion
- Vérification : Tests fonctionnels hors ligne, taux de réussite $\ge 99\%$

#### 3.3.4. Scalabilité

**SCAL-001 : Montée en charge**
- Support de **200 ateliers** simultanément
- Support de **300 utilisateurs simultanés** en période de pointe
- Vérification : Tests de charge avec 300 connexions simultanées
- Temps de réponse conformes aux SLA sous charge

#### 3.3.5. Sécurité

**SEC-001 : Environnement d'hébergement**
- Compatibilité avec déploiement on-premise Debian/open-source
- Chiffrement des données en transit (TLS 1.3)
- Chiffrement des données au repos (AES-256)
- Journalisation horodatée de toutes les actions sensibles
- Vérification : Audit de sécurité (pentest), revue des configurations

**SEC-002 : Paiement sécurisé**
- Respect des standards PCI-DSS
- Aucune donnée de carte bancaire stockée dans le système
- Vérification : Certification du prestataire, audits réguliers

**SEC-003 : Conformité RGPD**
- Restriction d'accès aux données personnelles selon rôles
- Journalisation des accès aux données sensibles
- Extraction/effacement des données sur demande
- Conservation des traces d'audit
- Vérification : Revue de conformité RGPD, tests de suppression/portabilité

**SEC-004 : Authentification et autorisation**
- Authentification multi-facteurs pour accès administrateur
- Gestion des rôles et permissions granulaire
- Politique de mots de passe robuste
- Verrouillage après tentatives infructueuses

#### 3.3.6. Compatibilité

**COMPAT-001 : Intégrations API**
- Exposition et consommation d'API standard REST
- Documentation OpenAPI 3.0
- Vérification : Tests d'intégration avec API de cartographie et paiement

**COMPAT-002 : Navigateurs**
- Support des navigateurs : Chrome, Firefox, Safari, Edge (2 dernières versions)
- Support mobile : iOS 14+, Android 10+

#### 3.3.7. Ergonomie

**USAB-001 : Exports et documents**
- Exports disponibles en PDF, CSV, XLSX
- Documents clients en PDF standard
- Vérification : Validation d'ouverture des fichiers, tests utilisateurs

**USAB-002 : Interface intuitive**
- Navigation intuitive maximum **3 clics** pour actions courantes
- Aide contextuelle disponible
- Messages d'erreur clairs et exploitables

**USAB-003 : Taux d'Erreurs (Nouveau)**
- Le taux d'erreurs utilisateur (clics incorrects, annulation de saisie, etc.) sur les 3 actions principales (Prise de RDV, Clôture d'Intervention, Commande de Stock) ne doit pas dépasser **2%** après la phase de formation.
- Vérification : Tests d'utilisabilité (UX testing) avec enregistrement des interactions.

#### 3.3.8. Maintenabilité

**MAINT-001 : Traçabilité et auditabilité**
- Toutes les synchronisations journalisées
- Toutes les modifications de stock journalisées
- Toutes les transactions critiques journalisées
- Logs horodatés conservés minimum **1 an**
- Vérification : Présence de journaux, processus d'export pour audit

**MAINT-002 : Code et documentation**
- Code source documenté
- Documentation technique à jour
- Tests unitaires et d'intégration
- Couverture de code $\gt 80\%$

---

### 3.4. Exigences relatives à la Base de Données

**DB-001 : SGBDR**
- Utilisation d'un SGBDR relationnel open-source (PostgreSQL recommandé)
- Support des transactions ACID
- Sauvegardes automatiques quotidiennes
- Plan de reprise d'activité (PRA) documenté

**DB-002 : Modèle de données**
- Schéma normalisé (**3NF minimum**)
- Intégrité référentielle respectée
- Indexation appropriée pour performance
- Migration de schéma gérée par outils de versioning (ex: Liquibase, Flyway)

**DB-003 : Archivage**
- Archivage des données anciennes ($\gt 2$ ans)
- Conservation des données factures/paiements selon obligations légales (**10 ans**)

---

### 3.5. Conformité Légale et Réglementaire

**LEGAL-001 : RGPD**
- Conformité complète au Règlement Général sur la Protection des Données
- Registre des traitements
- DPO (Data Protection Officer) désigné si applicable
- Consentement explicite pour collecte de données
- Droit d'accès, rectification, effacement, portabilité

**LEGAL-002 : Facturation**
- Conformité aux obligations légales de facturation française
- Numérotation séquentielle des factures
- Mentions légales obligatoires
- Conservation **10 ans**

**LEGAL-003 : Paiement**
- Conformité PCI-DSS pour traitement des paiements
- Traçabilité complète des transactions
- Sécurisation des données de paiement

---

## 4. Modèle de Données

Le modèle de données détaillé est représenté dans le diagramme UML ci-dessous.

### Diagramme UML du Modèle de Données

![Diagramme UML du Modèle de Données](./diagramme.png)

### Code PlantUML du Modèle de Données

```plantuml
@startuml diagramme

package "Gestion des Utilisateurs et Rôles" {
  abstract class Utilisateur {
    +id: int
    +nom: String
    +prenom: String
    +email: String
    +telephone: String
    +motDePasse: String
    +dateCreation: DateTime
    +actif: boolean
  }

  class Client extends Utilisateur {
    +pointsFidelite: int
    +datePremiereVisite: DateTime
  }

  abstract class Employe extends Utilisateur {
    +dateEmbauche: DateTime
    +salaire: float
  }

  class Technicien extends Employe {
    +disponible: boolean
    +mobile: boolean
    +lastSyncDate: DateTime
  }

  class Mecanicien extends Technicien {
    +certifications: String[]
    +niveauExperience: String
  }

  class Apprenti extends Technicien {
    +dateDebutFormation: DateTime
    +tuteur: String
    +niveauFormation: String
  }

  class ResponsableAtelier extends Employe {}
  class ResponsableStock extends Employe {}
  class Directeur extends Employe {}
  class AdministrateurIT extends Employe {}

  class Role {
    +id: int
    +nom: String
    +description: String
    +permissions: String[]
  }

  class UserRole {
    +dateAttribution: DateTime
    +actif: boolean
  }
}

package "Gestion des Rendez-vous et Interventions" {
  class RendezVous {
    +id: int
    +dateCreation: DateTime
    +dateHeure: DateTime
    +statut: StatutRendezVous
    +canalReservation: String
    +confirmationEnvoyee: boolean
    +typeLieu: TypeLieu
    +commentaire: String
    +etaEstimee: DateTime
  }

  class Intervention {
    +id: int
    +description: String
    +dureeEstimee: float
    +dureeReelle: float
    +dateRealisation: DateTime
    +statut: StatutIntervention
    +priorite: int
    +commentaireTechnicien: String
    +kilometrage: int
  }

  class AffectationTechnicien {
    +role: RoleSurIntervention
    +dateAffectation: DateTime
  }

  class Tournee {
    +id: int
    +date: Date
    +ordrePassage: int[]
    +kmParcourus: float
    +heureDebut: DateTime
    +heureFin: DateTime
  }
}

package "Équipements et Référentiels Métier" {
  abstract class EquipementReparable {
    +id: int
    +numeroSerie: String
    +marque: String
    +modele: String
    +dateAchat: Date
    +notes: String
  }

  class Velo extends EquipementReparable {}

  class TypeIntervention {
    +id: int
    +nom: String
    +description: String
    +dureeStandard: float
  }

  class Competence {
    +id: int
    +nom: String
    +description: String
  }

  class TechnicienCompetence {
    +niveau: int
    +dateEvaluation: DateTime
  }
  
  class Adresse {
    +id: int
    +libelle: String
    +rue: String
    +ville: String
    +codePostal: String
    +pays: String
  }
}

package "Gestion Commerciale" {
  class Devis {
    +id: int
    +numero: String
    +dateEmission: DateTime
    +dateValidite: DateTime
    +montantEstime: float
    +statut: StatutDevis
    +commentaire: String
  }

  class Facture {
    +id: int
    +numero: String
    +dateEmission: DateTime
    +montantHT: float
    +montantTTC: float
    +tva: float
    +statut: StatutFacture
  }

  class Paiement {
    +id: int
    +montant: float
    +moyen: String
    +datePaiement: DateTime
    +statut: String
    +reference: String
  }
}

package "Gestion des Stocks et Fournisseurs" {
  class Atelier {
    +id: int
    +nom: String
    +capacite: int
    +telephone: String
  }

  class Vehicule {
    +id: int
    +immatriculation: String
    +type: String
    +capaciteCharge: float
    +kmTotal: int
  }

  class Stock {
    +id: int
    +nom: String
    +type: String
    +capaciteMax: int
    +dateMaj: DateTime
  }

  class Piece {
    +id: int
    +reference: String
    +nom: String
    +description: String
    +seuilCritique: int
    +prixUnitaire: float
    +poidsPiece: float
  }

  class PieceUtilisee {
    +quantite: int
    +prixUnitaireAuMomentIntervention: float
    +dateUtilisation: DateTime
    +commentaire: String
  }

  class LigneStock {
    +quantiteDisponible: int
    +quantiteReservee: int
    +emplacementPrecis: String
    +dateModification: DateTime
  }

  class Commande {
    +id: int
    +numero: String
    +dateCreation: DateTime
    +dateLivraisonPrevue: DateTime
    +dateLivraisonReelle: DateTime
    +statut: StatutCommande
    +montantHT: float
    +montantTTC: float
  }

  class LigneCommande {
    +quantiteCommandee: int
    +quantiteLivree: int
    +prixUnitaireAchat: float
    +dateModification: DateTime
  }

  class Fournisseur {
    +id: int
    +nom: String
    +contact: String
    +email: String
    +telephone: String
    +delaiLivraisonMoyen: int
    +noteQualite: int
  }

  class CatalogueFournisseur {
    +referenceFournisseur: String
    +prixAchat: float
    +delaiLivraison: int
    +quantiteMinimale: int
    +estPrincipal: boolean
    +dateModification: DateTime
  }
}

package "Marketing et Fidélisation" {
  class AvisClient {
    +id: int
    +note: int
    +commentaire: String
    +date: DateTime
    +reponse: String
    +dateReponse: DateTime
  }

  class CampagneMarketing {
    +id: int
    +nom: String
    +type: String
    +dateDebut: DateTime
    +dateFin: DateTime
    +tauxOuverture: float
    +budget: float
    +cible: String
  }

  class ProgrammeFidelite {
    +id: int
    +nom: String
    +regles: String
    +pointsParEuro: int
    +seuilRecompense: int
    +actif: boolean
  }
}

package "Système et Notifications" {
  class Notification {
    +id: int
    +type: String
    +message: String
    +canal: String
    +dateEnvoi: DateTime
    +statut: String
  }

  class Rapport {
    +id: int
    +type: String
    +periode: String
    +dateGeneration: DateTime
    +contenu: String
  }

  class Log {
    +id: int
    +date: DateTime
    +type: String
    +details: String
    +adresseIP: String
  }
}


Utilisateur "1" -- "0..*" UserRole
Role "1" -- "0..*" UserRole
Client "1" -- "1..*" Adresse
Technicien "0..*" -- "0..*" TechnicienCompetence
Competence "1" -- "0..*" TechnicienCompetence
Atelier "1" -- "0..*" Employe : est affecté à >
Atelier "1" -- "1" Adresse
Fournisseur "1" -- "1" Adresse

Client "1" -- "0..*" RendezVous
RendezVous "1" -- "1..*" Intervention
RendezVous "1" -- "1" Adresse : a lieu à >
Atelier "0..1" -- "0..*" RendezVous : concerne >
RendezVous "1" -- "0..1" Tournee
Tournee "1" o-- "1..*" Intervention
(Intervention, Technicien) .. AffectationTechnicien
Intervention "1" -- "1..*" AffectationTechnicien
Technicien "1" -- "0..*" AffectationTechnicien
Intervention "0..1" o-- "0..*" Intervention : est_reintervention_de >

Client "1" -- "0..*" EquipementReparable
Intervention "1" -- "1..*" EquipementReparable

Atelier "1" o-- "1" Stock : a un >
Vehicule "1" o-- "0..1" Stock : a un >
Technicien "1" -- "0..1" Vehicule : conduit >
(Piece, Stock) .. LigneStock
Intervention "1" -- "0..*" PieceUtilisee
Piece "1" -- "0..*" PieceUtilisee

Fournisseur "1" -- "0..*" Commande
Commande "1" -- "1..*" LigneCommande
Piece "1" -- "0..*" LigneCommande
Piece "1" -- "1..*" CatalogueFournisseur
Fournisseur "1" -- "0..*" CatalogueFournisseur

RendezVous "1" -- "0..*" Devis
Devis "1" -- "0..1" Intervention
Client "1" -- "0..*" Facture
Facture "1" o-- "1..*" Intervention
Facture "1" -- "0..*" Paiement

Client "1" -- "0..*" AvisClient
Intervention "1" -- "0..1" AvisClient
@enduml

## 5. Annexes

### 5.1. Glossaire

- **Atelier** : Lieu fixe où sont effectuées les réparations
- **Intervention** : Réparation effectuée sur un équipement
- **Rendez-vous** : Réservation d'un créneau pour une intervention
- **Tournée** : Série d'interventions à domicile planifiées
- **Stock** : Ensemble de pièces détachées disponibles (atelier ou véhicule)
- **Seuil critique** : Quantité minimale de stock déclenchant une alerte
- **ETA** : Temps d'arrivée estimé du technicien
- **Mode hors-ligne** : Fonctionnement de l'application sans connexion internet

---

### 5.2. Références aux Documents Sources

- `besoinsfonctionnels.md` : Liste détaillée des 25 besoins fonctionnels
- `besoinsnonfonctionnels.md` : Exigences de fiabilité, performance, sécurité, etc.
- `modeldedonnees.puml` : Diagramme UML complet du modèle de données
- `interviews.md` : Entretiens utilisateurs
- `report_interview.md` : Synthèse des entretiens

---

### 5.3. Matrice de Traçabilité

| Besoin Fonctionnel | Entités Principales | Exigences Non Fonctionnelles |
|:-------------------|:-------------------|:-----------------------------|
| FR1-FR5 | RendezVous, Notification, Client, Technicien | PERF-001, REL-001 |
| FR6 | Intervention, EquipementReparable | SEC-003 (RGPD) |
| FR7-FR14 | Stock, Piece, LigneStock, Commande, Fournisseur | PERF-002, REL-002 |
| FR15-FR17 | Tournee, Adresse | COMPAT-001 (API) |
| FR18-FR19 | Technicien, Log | ACCESS-001, SEC-001 |
| FR20-FR23 | Devis, Facture, Paiement | SEC-002 (PCI-DSS), LEGAL-002 |
| FR24 | Rapport | USAB-001 |
| FR25 | AvisClient, CampagneMarketing | SEC-003 (RGPD) |
| **FR26-FR28** | **Employe, Role, Atelier, Vehicule** | **SEC-004, MAINT-001** |

---

### 5.4. Plan de Tests (Synthèse)

Les tests devront couvrir :
- **Tests unitaires** : Chaque fonction métier
- **Tests d'intégration** : Interactions entre modules et avec API externes
- **Tests de performance** : Validation des exigences PERF-001, PERF-002, PERF-003
- **Tests de sécurité** : Pentest, audit conformité PCI-DSS et RGPD
- **Tests de charge** : 300 utilisateurs simultanés (SCAL-001)
- **Tests hors-ligne** : Validation ACCESS-001 (**60 min**)
- **Tests d'acceptation** : Validation par utilisateurs finaux de chaque FR

---

### 5.5. Dictionnaire de Données (Tabulaire)

| Entité | Attribut | Type de Données (SQL) | Contraintes | Règles de Validation |
|:---|:---|:---|:---|:---|
| **RendezVous** | `dateHeure` | DATETIME | NON NULL | Date et heure futures uniquement. |
| | `statut` | VARCHAR(50) | NON NULL, Valeurs Enum | Doit être dans la liste des statuts valides (ex: Pris, Annulé, Terminé, Reporté). |
| | `commentaire` | TEXT | NULLABLE | Taille maximale 500 caractères. |
| | `etaEstimee` | DATETIME | NULLABLE | Postérieure à `dateHeure` du RDV précédent dans la tournée. |
| **Intervention** | `dureeReelle` | FLOAT | NON NULL | Valeur $\ge 0$ (en heures ou minutes). |
| | `dateRealisation` | DATETIME | NON NULL | Date $\le$ date courante. |
| | `priorite` | INTEGER | NON NULL | Valeur entre 1 (Faible) et 5 (Urgence). |
| | `kilometrage` | INTEGER | NON NULL | Valeur $\ge 0$. |
| **Piece** | `reference` | VARCHAR(50) | UNIQUE, NON NULL | Format alphanumérique standardisé (ex: REF-XXX-YYYY). |
| | `seuilCritique` | INTEGER | NON NULL | Valeur $\ge 0$. |
| | `prixUnitaire` | FLOAT | NON NULL | Valeur $\gt 0$. |
| | `poidsPiece` | FLOAT | NULLABLE | Valeur $\ge 0$ (pour le calcul des frais de port). |
| **LigneStock** | `quantiteDisponible` | INTEGER | NON NULL | Valeur $\ge 0$. |
| | `quantiteReservee` | INTEGER | NON NULL | Valeur $\ge 0$. |
| | `emplacementPrecis` | VARCHAR(100) | NULLABLE | Format standardisé (ex: RANGÉE-ÉTAGÈRE-BOÎTE). |
| | `id_Piece` | INTEGER | FOREIGN KEY | Doit pointer vers une `Piece` existante. |
