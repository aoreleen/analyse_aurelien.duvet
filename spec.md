# Document de Spécifications Fonctionnelles Détaillées (SRS)

## Système de Gestion d'Ateliers de Réparation de Vélos

**Version :** 1.0  
**Date :** 17 novembre 2025  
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
   - 3.2. [Exigences d'Interface Externe](#32-exigences-dinterface-externe)
   - 3.3. [Exigences Non Fonctionnelles](#33-exigences-non-fonctionnelles)
   - 3.4. [Exigences relatives à la Base de Données](#34-exigences-relatives-à-la-base-de-données)
   - 3.5. [Conformité Légale et Réglementaire](#35-conformité-légale-et-réglementaire)
4. [Modèle de Données](#4-modèle-de-données)
5. [Annexes](#5-annexes)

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

### 2.3. Caractéristiques des Utilisateurs

| Profil Utilisateur | Description | Compétences Techniques | Fonctions Principales |
|:-------------------|:------------|:----------------------|:---------------------|
| **Client** | Particulier souhaitant faire réparer son vélo | Utilisation web/mobile basique | Prise de RDV, suivi, paiement, avis |
| **Technicien/Mécanicien** | Professionnel effectuant les réparations | Utilisation d'applications mobiles | Interventions, consultation planning, historique |
| **Apprenti** | Technicien en formation | Utilisation d'applications mobiles | Interventions assistées, tâches quotidiennes |
| **Responsable des ateliers** | Gestionnaire du planning et des affectations | Utilisation d'outils de gestion | Planification, affectation, supervision |
| **Responsable des stocks** | Gestionnaire des pièces et fournisseurs | Utilisation d'outils de gestion | Stocks, commandes, rapports |
| **Directeur des ateliers** | Direction opérationnelle | Consultation de tableaux de bord | Vision globale, reporting, décisions |
| **Administrateur IT** | Responsable technique du système | Compétences techniques avancées | Configuration, intégrations, maintenance |

### 2.4. Contraintes Générales

- **CO-001** : Le système doit être déployable on-premise sur infrastructure Debian/open-source
- **CO-002** : Toutes les données sensibles doivent être chiffrées en transit (TLS) et au repos (AES)
- **CO-003** : Le système doit être conforme RGPD
- **CO-004** : Les intégrations de paiement doivent respecter les standards PCI-DSS
- **CO-005** : L'architecture doit supporter 200 ateliers et 300 utilisateurs simultanés
- **CO-006** : Le mode hors-ligne doit fonctionner au minimum 45-60 minutes

### 2.5. Hypothèses et Dépendances

- **HY-001** : Les ateliers disposent d'une connexion internet stable
- **HY-002** : Les techniciens mobiles disposent de smartphones ou tablettes
- **HY-003** : Les API de cartographie tierces (ex: OpenStreetMap, Google Maps) sont accessibles
- **HY-004** : Un prestataire de paiement en ligne compatible est disponible
- **HY-005** : Les TPE mobiles peuvent s'intégrer via API ou SDK standard

---

## 3. Exigences Spécifiques

### 3.1. Exigences Fonctionnelles


#### FR1 - Prendre un rendez-vous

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
- Si le client utilise un formulaire web sans choix de créneau, le système propose des créneaux disponibles et déclenche un appel ou un message de confirmation

**Critères d'acceptation** :
- Le client peut sélectionner un créneau disponible
- Une confirmation est envoyée en moins de 5 minutes
- Aucune double réservation n'est possible

---

#### FR2 - Gérer le planning des interventions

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
- Le système propose une affectation automatique basée sur compétences et disponibilité ; le responsable peut la valider ou la modifier

---

#### FR3 - Notifier un nouveau rendez-vous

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
- Si l'application n'est pas disponible, le système envoie une notification par email

---

#### FR4 - Proposer une liste de tâches quotidienne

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
- L'utilisateur peut filtrer la liste par urgence, type d'intervention ou atelier

---

#### FR5 - Envoyer confirmations et rappels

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
- Le système peut émettre un appel automatisé si configuré

---

#### FR6 - Consulter l'historique des réparations

**Description** : Le système doit permettre de consulter l'historique complet des interventions d'un vélo ou d'un client.

**Acteurs** : Mécanicien, Responsable des ateliers, Client (accès restreint)

**Prérequis** :
- Fiches d'intervention numérisées et associées au vélo/client

**Postconditions** :
- Historique affiché avec dates, pièces et opérations effectuées

**Contraintes** :
- Accès soumis aux droits et RGPD

**Cas alternatifs** :
- L'utilisateur peut exporter l'historique en PDF

---

#### FR7 - Décrementer automatiquement le stock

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
- Le responsable peut valider manuellement les sorties de stock

---

#### FR8 - Alerter en cas de seuil critique de stock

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
- Le système peut escalader vers un supérieur si l'alerte n'est pas traitée

---

#### FR9 - Proposer des suggestions de commande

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
- Le système peut être configuré pour des commandes automatiques avec SLA

---

#### FR10 - Valider une commande fournisseur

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
- Configuration possible de règles de pré-approbation pour références récurrentes

---

#### FR11 - Générer rapport de rotation des stocks

**Description** : Le système doit générer un rapport sur le taux de rotation des références.

**Acteurs** : Responsable des stocks

**Prérequis** :
- Historique des sorties et entrées disponible

**Postconditions** :
- Rapport exportable et affiché dans l'interface

**Contraintes** :
- Période de calcul configurable (mensuelle, trimestrielle)

**Cas alternatifs** :
- Le rapport peut être généré automatiquement et envoyé par email

---

#### FR12 - Générer rapport des articles les plus utilisés

**Description** : Le système doit lister les articles les plus utilisés pour prioriser les achats.

**Acteurs** : Responsable des stocks

**Prérequis** :
- Données d'utilisation des pièces sur la période sélectionnée

**Postconditions** :
- Classement affiché et exportable

**Contraintes** :
- Tri possible par atelier, par période ou global

**Cas alternatifs** :
- Présentation sous forme de graphique

---

#### FR13 - Générer rapport fournisseurs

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
- Rapport formaté pour négociations fournisseurs

---

#### FR14 - Générer rapport des coûts de stock

**Description** : Le système doit générer un rapport sur le coût moyen des pièces en stock.

**Acteurs** : Responsable des stocks, Direction financière

**Prérequis** :
- Coûts d'achat enregistrés
- Valeur des sorties et entrées

**Postconditions** :
- Rapport exportable montrant coût moyen et valeur totale du stock

**Contraintes** :
- Calcul basé sur méthode de valorisation configurable

**Cas alternatifs** :
- Rapport mensuel automatique envoyé à la direction

---

#### FR15 - Optimiser les tournées des techniciens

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
- L'utilisateur peut choisir d'optimiser pour distance ou durée

---

#### FR16 - Estimer le temps de trajet (ETA)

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
- ETA basé sur conditions historiques si données trafic indisponibles

---

#### FR17 - Informer le client de l'ETA du technicien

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
- Alerte si l'ETA change de plus de 10 minutes

---

#### FR18 - Accéder hors-ligne aux données essentielles

**Description** : Le système doit permettre l'accès hors-ligne au planning, coordonnées clients et historique.

**Acteurs** : Technicien, Administrateur IT

**Prérequis** :
- Cache local initialisé et synchronisé avant déconnection
- Autorisation et chiffrement local configurés

**Postconditions** :
- Données essentielles disponibles localement
- Actions saisies en local mises en queue de synchronisation

**Contraintes** :
- Durée opérationnelle hors-ligne : au moins 45-60 minutes
- Données locales chiffrées

**Cas alternatifs** :
- Mode lecture seule si espace local limité

---

#### FR19 - Synchroniser les données après offline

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
- Un administrateur peut forcer une synchronisation

---

#### FR20 - Générer un devis en ligne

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
- Le client peut accepter partiellement le devis

---

#### FR21 - Proposer paiement en ligne

**Description** : Le système doit permettre le paiement en ligne lors de la prise ou confirmation du rendez-vous.

**Acteurs** : Client, Administrateur IT

**Prérequis** :
- Intégration d'un prestataire de paiement sécurisé
- Page de paiement conforme aux standards

**Postconditions** :
- Paiement enregistré et facture générée
- Statut du rendez-vous mis à jour

**Contraintes** :
- Respect des standards bancaires et sécurité des flux

**Cas alternatifs** :
- Réservation sans paiement avec rappel/facturation ultérieure

---

#### FR22 - Encaisser via TPE mobile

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
- Paiement manuel temporaire si TPE indisponible

---

#### FR23 - Émettre une facture après intervention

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
- Facture proforma temporaire pour accord sur place

---

#### FR24 - Exporter des rapports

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
- Exports programmés périodiques par email

---

#### FR25 - Collecter avis et notes clients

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
- Relance si pas de réponse après X jours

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
- Intégration avec API de cartographie (OpenStreetMap, Google Maps, etc.)
- Support du calcul d'itinéraires optimisés
- Accès aux données de trafic en temps réel

**SI-002 : API de Paiement**
- Intégration avec prestataire de paiement en ligne (Stripe, PayPal, etc.)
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
- Disponibilité de 99,9% sur les services critiques (prise de RDV, planning, stocks)
- Vérification : Mesure d'uptime sur 30 jours ≥ 99,9%
- MTTR (temps moyen de rétablissement) < 1 heure

**REL-002 : Précision des stocks**
- Tolérance d'erreur des quantités de stock ≤ 1%
- Vérification : Audit mensuel comparant stock physique et applicatif
- Tests d'intégrité après opérations massives

#### 3.3.2. Performance

**PERF-001 : Notifications critiques**
- 95% des notifications délivrées en moins de 60 secondes
- Vérification : Tests de charge et mesure de latence

**PERF-002 : Synchronisation des stocks**
- Latence de synchronisation ≤ 1 heure pour mises à jour standard
- Latence ≤ 60 secondes pour alertes critiques
- Vérification : Mesure de latence sur échantillons d'opérations

**PERF-003 : Temps de réponse**
- Pages web : < 2 secondes (95e percentile)
- API : < 500ms (95e percentile)
- Recherche : < 1 seconde (95e percentile)

#### 3.3.3. Accessibilité

**ACCESS-001 : Mode hors-ligne**
- Fonctionnement hors connexion minimum 45-60 minutes
- Accès au planning, coordonnées clients, historique
- Saisie d'interventions en mode déconnecté
- Synchronisation automatique à la reconnexion
- Vérification : Tests fonctionnels hors ligne, taux de réussite ≥ 99%

#### 3.3.4. Scalabilité

**SCAL-001 : Montée en charge**
- Support de 200 ateliers simultanément
- Support de 300 utilisateurs simultanés en période de pointe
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
- Navigation intuitive maximum 3 clics pour actions courantes
- Aide contextuelle disponible
- Messages d'erreur clairs et exploitables

#### 3.3.8. Maintenabilité

**MAINT-001 : Traçabilité et auditabilité**
- Toutes les synchronisations journalisées
- Toutes les modifications de stock journalisées
- Toutes les transactions critiques journalisées
- Logs horodatés conservés minimum 1 an
- Vérification : Présence de journaux, processus d'export pour audit

**MAINT-002 : Code et documentation**
- Code source documenté
- Documentation technique à jour
- Tests unitaires et d'intégration
- Couverture de code > 80%

---

### 3.4. Exigences relatives à la Base de Données

**DB-001 : SGBDR**
- Utilisation d'un SGBDR relationnel open-source (PostgreSQL recommandé)
- Support des transactions ACID
- Sauvegardes automatiques quotidiennes
- Plan de reprise d'activité (PRA) documenté

**DB-002 : Modèle de données**
- Schéma normalisé (3NF minimum)
- Intégrité référentielle respectée
- Indexation appropriée pour performance
- Migration de schéma gérée par outils de versioning (ex: Liquibase, Flyway)

**DB-003 : Archivage**
- Archivage des données anciennes (> 2 ans)
- Conservation des données factures/paiements selon obligations légales (10 ans)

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
- Conservation 10 ans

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
```

Le modèle est organisé en plusieurs packages principaux :

### 4.1. Gestion des Utilisateurs et Rôles

**Entités principales :**
- `Utilisateur` (classe abstraite) : Entité de base pour tous les utilisateurs
  - `Client` : Clients ayant des vélos à réparer
  - `Employe` (classe abstraite) : Employés de l'entreprise
    - `Technicien` : Techniciens effectuant les réparations
      - `Mecanicien` : Mécaniciens qualifiés
      - `Apprenti` : Apprentis en formation
    - `ResponsableAtelier` : Responsables de la planification
    - `ResponsableStock` : Responsables de la gestion des stocks
    - `Directeur` : Direction des ateliers
    - `AdministrateurIT` : Administrateurs système

- `Role` : Rôles et permissions
- `UserRole` : Association utilisateur-rôle avec date d'attribution

### 4.2. Gestion des Rendez-vous et Interventions

**Entités principales :**
- `RendezVous` : Réservation d'un créneau pour une réparation
- `Intervention` : Réparation effectuée (liée à un rendez-vous)
- `AffectationTechnicien` : Affectation d'un technicien à une intervention
- `Tournee` : Organisation des interventions à domicile

### 4.3. Équipements et Référentiels Métier

**Entités principales :**
- `EquipementReparable` (classe abstraite)
  - `Velo` : Vélos des clients
- `TypeIntervention` : Types de réparations (révision, crevaison, etc.)
- `Competence` : Compétences techniques requises
- `TechnicienCompetence` : Compétences d'un technicien avec niveau
- `Adresse` : Adresses (clients, ateliers, fournisseurs)

### 4.4. Gestion Commerciale

**Entités principales :**
- `Devis` : Devis proposés aux clients
- `Facture` : Factures émises après intervention
- `Paiement` : Paiements effectués (en ligne, TPE, etc.)

### 4.5. Gestion des Stocks et Fournisseurs

**Entités principales :**
- `Atelier` : Ateliers de réparation
- `Vehicule` : Véhicules des techniciens mobiles
- `Stock` : Stocks de pièces (atelier ou véhicule)
- `Piece` : Pièces détachées
- `LigneStock` : Quantités disponibles par stock et pièce
- `PieceUtilisee` : Pièces utilisées lors d'une intervention
- `Commande` : Commandes fournisseurs
- `LigneCommande` : Lignes de commande
- `Fournisseur` : Fournisseurs de pièces
- `CatalogueFournisseur` : Catalogue de pièces par fournisseur

### 4.6. Marketing et Fidélisation

**Entités principales :**
- `AvisClient` : Avis et notes laissés par les clients
- `CampagneMarketing` : Campagnes marketing
- `ProgrammeFidelite` : Programme de fidélité

### 4.7. Système et Notifications

**Entités principales :**
- `Notification` : Notifications envoyées aux utilisateurs
- `Rapport` : Rapports générés
- `Log` : Journalisation des opérations

---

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

### 5.2. Références aux Documents Sources

- `besoinsfonctionnels.md` : Liste détaillée des 25 besoins fonctionnels
- `besoinsnonfonctionnels.md` : Exigences de fiabilité, performance, sécurité, etc.
- `modeldedonnees.puml` : Diagramme UML complet du modèle de données
- `interviews.md` : Entretiens utilisateurs
- `report_interview.md` : Synthèse des entretiens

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

### 5.4. Plan de Tests (Synthèse)

Les tests devront couvrir :
- **Tests unitaires** : Chaque fonction métier
- **Tests d'intégration** : Interactions entre modules et avec API externes
- **Tests de performance** : Validation des exigences PERF-001, PERF-002, PERF-003
- **Tests de sécurité** : Pentest, audit conformité PCI-DSS et RGPD
- **Tests de charge** : 300 utilisateurs simultanés (SCAL-001)
- **Tests hors-ligne** : Validation ACCESS-001 (45-60 min)
- **Tests d'acceptation** : Validation par utilisateurs finaux de chaque FR

---

**Fin du Document de Spécifications**
