
## Besoins fonctionnels

### FR1 Prendre un rendez-vous
Le système doit permettre à Client de réserver un créneau pour une réparation pour obtenir un rendez-vous sans appel téléphonique et avec une confirmation explicite.

- Acteurs: Client, Responsable des ateliers, Technicien
- Prérequis: Client authentifié ou renseignement des coordonnées; Disponibilité d'au moins un créneau libre dans le planning
- Postconditions: Rendez-vous créé et affiché dans le planning concerné; Notification de confirmation envoyée au client et au technicien
- Contraintes: Empêcher les doubles réservations sur le même créneau et ressource
- Cas alternatifs:
  - Demande via formulaire web sans créneau: Si le client utilise un formulaire web sans choix de créneau, le système propose des créneaux disponibles et déclenche un appel ou un message de confirmation.

### FR2 Gérer le planning des interventions
Le système doit permettre au Responsable des ateliers de planifier et d'affecter des interventions à des techniciens pour éviter les chevauchements et optimiser la charge de travail.

- Acteurs: Responsable des ateliers, Technicien, Directeur des ateliers
- Prérequis: Liste des techniciens et leurs disponibilités; Vue des créneaux déjà réservés
- Postconditions: Planning mis à jour en temps réel; Techniciens notifiés des modifications
- Contraintes: Respecter les compétences/contraintes horaires des techniciens; Gérer ateliers et interventions à domicile séparément
- Cas alternatifs:
  - Affectation automatique: Le système propose une affectation automatique basée sur compétences et disponibilité ; le responsable peut la valider ou la modifier.

### FR3 Notifier un nouveau rendez-vous
Le système doit permettre au Technicien de recevoir une notification pour chaque nouveau rendez-vous pour être informé immédiatement et s'organiser.

- Acteurs: Technicien, Responsable des ateliers
- Prérequis: Technicien inscrit et configuré pour notifications; Canal de notification disponible (application ou email)
- Postconditions: Notification délivrée et affichée sur le dispositif du technicien
- Contraintes: Notifications critiques livrées en temps quasi réel
- Cas alternatifs:
  - Notification par email: Si l'application n'est pas disponible, le système envoie une notification par email au technicien.

### FR4 Proposer une liste de tâches quotidienne
Le système doit permettre au Mécanicien de consulter une liste de tâches proposée pour la journée pour prioriser son travail et organiser ses interventions.

- Acteurs: Mécanicien, Apprenti
- Prérequis: Planning du jour publié; Statut des interventions et priorités renseignés
- Postconditions: Liste de tâches affichée et actualisable; Possibilité de marquer les tâches comme réalisées
- Contraintes: Liste doit tenir compte des urgences et des indisponibilités
- Cas alternatifs:
  - Vue filtrée par priorité: L'utilisateur peut filtrer la liste proposée par urgence, type d'intervention ou atelier.

### FR5 Envoyer confirmations et rappels
Le système doit permettre au Client de recevoir une confirmation et des rappels de son rendez-vous pour être informé et réduire les rendez-vous non honorés.

- Acteurs: Client, Technicien
- Prérequis: Coordonnées client enregistrées; Canal de notification choisi (email, SMS, app)
- Postconditions: Confirmation envoyée peu après la réservation; Rappels programmés (ex. la veille, quelques heures avant)
- Contraintes: Confirmation initiale livrée en quelques minutes; Rappels adaptables par canal
- Cas alternatifs:
  - Rappel par appel automatisé: Si configuré, le système peut émettre un appel automatisé en plus des notifications numériques.

### FR6 Consulter l'historique des réparations
Le système doit permettre au Mécanicien de consulter l'historique des interventions d'un vélo ou d'un client pour faciliter le diagnostic et éviter les erreurs répétées.

- Acteurs: Mécanicien, Responsable des ateliers, Client (accès restreint)
- Prérequis: Fiches d'intervention numérisées et associées au vélo/client
- Postconditions: Historique affiché avec dates, pièces et opérations effectuées
- Contraintes: Accès soumis aux droits et RGPD
- Cas alternatifs:
  - Export de l'historique pour consultation: L'utilisateur peut exporter l'historique en PDF pour l'imprimer ou le partager.

### FR7 Décrémenter automatiquement le stock
Le système doit permettre au Mécanicien de déclencher la décrémentation automatique des quantités de pièces lors d'une intervention pour maintenir une vision fiable des niveaux de stock.

- Acteurs: Mécanicien, Responsable des stocks
- Prérequis: Pièces utilisées correctement sélectionnées dans la fiche d'intervention; Accès au module stock
- Postconditions: Quantités en stock mises à jour immédiatement; Journal d'opération enregistré
- Contraintes: Mécanicien doit confirmer l'utilisation des pièces; Opération horodatée et traçable
- Cas alternatifs:
  - Décrémentation manuelle après vérification: Si requis, le responsable peut valider manuellement les sorties de stock proposées par le mécanicien.

### FR8 Alerter en cas de seuil critique de stock
Le système doit permettre au Responsable des stocks de recevoir une alerte lorsqu'une référence atteint un seuil critique pour anticiper les commandes et éviter les ruptures.

- Acteurs: Responsable des stocks, Responsable des ateliers
- Prérequis: Seuils de stock configurés pour chaque référence; Mécanisme de notification actif
- Postconditions: Alerte envoyée au responsable et affichée dans le tableau de bord; Action recommandée (commande, transfert) proposée
- Contraintes: Alertes critiques livrées en temps quasi réel
- Cas alternatifs:
  - Escalade automatique: Si l'alerte critique n'est pas traitée, le système peut escalader vers un supérieur prédéfini.

### FR9 Proposer des suggestions de commande
Le système doit permettre au Responsable des stocks de recevoir des suggestions de commande pour les références sous seuil pour faciliter l'anticipation des approvisionnements.

- Acteurs: Responsable des stocks, Approvisionnement
- Prérequis: Algorithme de suggestion basé sur seuils et rotation activé; Données historiques de consommation disponibles
- Postconditions: Liste de suggestions affichée avec quantités recommandées; Possibilité de modifier ou d'approuver chaque suggestion
- Contraintes: Le responsable conserve la validation finale des commandes
- Cas alternatifs:
  - Commande automatique: Optionnellement, le système peut être configuré pour lancer des commandes automatiques après validation d'un SLA spécifique.

### FR10 Valider une commande fournisseur
Le système doit permettre au Responsable des stocks de valider manuellement une commande proposée pour garantir le contrôle des achats.

- Acteurs: Responsable des stocks, Fournisseur
- Prérequis: Suggestion de commande générée; Fournisseurs configurés
- Postconditions: Commande envoyée au fournisseur ou mise en file d'attente; Statut de la commande journalisé
- Contraintes: Validation requise pour déclencher l'envoi effectif de la commande
- Cas alternatifs:
  - Pré-approbation pour commandes récurrentes: Le responsable peut configurer des règles de pré-approbation pour certaines références à faible coût ou récurrentes.

### FR11 Générer rapport de rotation des stocks
Le système doit permettre au Responsable des stocks de générer un rapport sur le taux de rotation des références pour optimiser les réassorts.

- Acteurs: Responsable des stocks
- Prérequis: Historique des sorties et entrées disponible
- Postconditions: Rapport exportable et affiché dans l'interface
- Contraintes: Période de calcul configurable (ex. mensuelle, trimestrielle)
- Cas alternatifs:
  - Rapport automatique périodique: Le rapport peut être configuré pour être généré automatiquement et envoyé par email.

### FR12 Générer rapport des articles les plus utilisés
Le système doit permettre au Responsable des stocks de lister les articles les plus utilisés pour prioriser les achats.

- Acteurs: Responsable des stocks
- Prérequis: Données d'utilisation des pièces sur la période sélectionnée
- Postconditions: Classement affiché et exportable
- Contraintes: Tri possible par atelier, par période ou global
- Cas alternatifs:
  - Visualisation graphique: Le rapport peut être présenté sous forme de graphique pour faciliter la lecture.

### FR13 Générer rapport fournisseurs
Le système doit permettre au Responsable des stocks de produire un rapport sur les fournisseurs (délais, qualité, prix) pour piloter les relations fournisseurs.

- Acteurs: Responsable des stocks, Achats
- Prérequis: Historique des commandes et réceptions; Évaluations qualité saisies
- Postconditions: Rapport montrant délais moyens, taux de respect et évolution des prix
- Contraintes: Données de fournisseur consolidées par référence et période
- Cas alternatifs:
  - Export pour négociation: Rapport formaté pour être utilisé lors des négociations fournisseurs.

### FR14 Générer rapport des coûts de stock
Le système doit permettre au Responsable des stocks de générer un rapport sur le coût moyen des pièces en stock pour maîtriser l'impact financier.

- Acteurs: Responsable des stocks, Direction financière
- Prérequis: Coûts d'achat enregistrés; Valeur des sorties et entrées
- Postconditions: Rapport exportable montrant coût moyen et valeur totale du stock
- Contraintes: Calcul basé sur méthode de valorisation choisie (à configurer)
- Cas alternatifs:
  - Rapport périodique automatisé: Rapport mensuel automatique envoyé à la direction financière.

### FR15 Optimiser les tournées des techniciens
Le système doit permettre au Technicien de recevoir un itinéraire optimisé pour enchaîner ses rendez-vous pour réduire les temps de trajet et les kilomètres parcourus.

- Acteurs: Technicien, Responsable des ateliers, Administrateur IT
- Prérequis: API de cartographie configurée; Liste des rendez-vous du jour et contraintes horaires
- Postconditions: Itinéraire optimisé communiqué au technicien; Temps estimés et ordre de tournée affichés
- Contraintes: Prendre en compte données trafic si disponible
- Cas alternatifs:
  - Option itinéraire le plus court vs le plus rapide: L'utilisateur peut choisir d'optimiser pour distance (court) ou durée (rapide selon trafic).

### FR16 Estimer le temps de trajet (ETA)
Le système doit permettre au Technicien de consulter une estimation du temps de trajet entre rendez-vous pour planifier sa journée avec précision.

- Acteurs: Technicien, Client
- Prérequis: API de routage et données trafic accessibles; Position de départ connue
- Postconditions: ETA affiché par segment et pour l'arrivée prévue chez le client
- Contraintes: Estimation doit prendre en compte le trafic en temps réel si disponible
- Cas alternatifs:
  - ETA approximatif en absence de trafic: Si les données trafic ne sont pas disponibles, le système fournit une ETA basée sur conditions historiques.

### FR17 Informer le client de l'ETA du technicien
Le système doit permettre au Client de recevoir l'estimation d'arrivée du technicien pour s'organiser et limiter l'attente.

- Acteurs: Client, Technicien
- Prérequis: Technicien a partagé sa position ou le planning; Canal de notification configuré
- Postconditions: Client reçoit ETA actualisé; Marge d'erreur communiquée
- Contraintes: Marge d'erreur acceptable: +/- 10 minutes (préférence exprimée)
- Cas alternatifs:
  - Notification d'avance ou retard: Le système envoie une alerte si l'ETA change significativement (ex. > 10 min).

### FR18 Accéder hors-ligne aux données essentielles
Le système doit permettre au Technicien d'accéder hors-ligne au planning du jour, aux coordonnées clients et à l'historique pertinent pour poursuivre les interventions sans connexion.

- Acteurs: Technicien, Administrateur IT
- Prérequis: Cache local initialisé et synchronisé avant la déconnection; Autorisation et chiffrement local configurés
- Postconditions: Données essentielles disponibles localement; Actions saisies en local mises en queue de synchronisation
- Contraintes: Durée opérationnelle hors-ligne attendue: au moins 45 à 60 minutes; Données locales chiffrées sur l'appareil
- Cas alternatifs:
  - Mode lecture seule hors-ligne: Si l'espace local est limité, le mode hors-ligne peut être restreint à consultation seule et synchronisation différée des saisies.

### FR19 Synchroniser les données après offline
Le système doit permettre au Technicien de synchroniser ses données locales avec le serveur dès que la connexion est rétablie pour garantir la cohérence des informations.

- Acteurs: Technicien, Administrateur IT
- Prérequis: Connexion réseau disponible; Mécanisme de résolution de conflits défini
- Postconditions: Données locales envoyées et intégrées au système central; Conflits détectés et présentés pour résolution si nécessaire
- Contraintes: Synchronisation contrôlable par l'utilisateur avec option d'auto-sync; Processus journalisé pour audit
- Cas alternatifs:
  - Synchronisation forcée par l'atelier: Un administrateur peut forcer une synchronisation pour récupérer données critiques depuis les terminaux.

### FR20 Générer un devis en ligne
Le système doit permettre au Client de recevoir et d'accepter un devis en ligne pour connaître le coût estimé avant intervention et valider la réparation.

- Acteurs: Client, Technicien, Responsable des ateliers
- Prérequis: Catalogue pièces et tarifs actualisés; Modèle de devis configuré
- Postconditions: Devis envoyé au client et possibilité d'acceptation en ligne; Acceptation journalisée
- Contraintes: Devis lié à la fiche d'intervention; Modification du devis déclenche une notification au client
- Cas alternatifs:
  - Acception partielle: Le client peut accepter certaines lignes du devis et demander modification pour d'autres.

### FR21 Proposer paiement en ligne
Le système doit permettre au Client de payer en ligne lors de la prise ou de la confirmation du rendez-vous pour sécuriser la transaction et réduire les impayés.

- Acteurs: Client, Administrateur IT
- Prérequis: Intégration d'un prestataire de paiement sécurisé; Page de paiement conforme aux standards
- Postconditions: Paiement enregistré et facture générée; Statut du rendez-vous mis à jour si nécessaire
- Contraintes: Respect des standards bancaires et sécurité des flux
- Cas alternatifs:
  - Réservation sans paiement: Permettre la réservation sans paiement mais avec rappel/facturation ultérieure si configuré.

### FR22 Encaisser via TPE mobile
Le système doit permettre au Technicien d'encaisser le paiement sur place via un TPE mobile pour finaliser la transaction lors d'une intervention à domicile.

- Acteurs: Technicien, Administrateur IT
- Prérequis: TPE mobile intégré et configuré; Connexion sécurisée entre TPE et système
- Postconditions: Paiement confirmé et enregistré dans la fiche intervention; Reçu/facture remis au client
- Contraintes: Conformité aux protocoles et standards bancaires; Journalisation des transactions
- Cas alternatifs:
  - Encaissement manuel temporaire: Si le TPE est indisponible, le technicien peut enregistrer un paiement manuel à valider ultérieurement.

### FR23 Émettre une facture après intervention
Le système doit permettre au Technicien d'émettre une facture après chaque intervention pour formaliser la prestation et faciliter le paiement/réconciliation.

- Acteurs: Technicien, Responsable des ateliers, Client
- Prérequis: Détails de l'intervention et des pièces utilisés enregistrés; Tarifs et TVA configurés
- Postconditions: Facture générée en PDF et envoyée au client; Enregistrement comptable possible
- Contraintes: Format PDF standard pour la facture; Conservation conforme RGPD et archives internes
- Cas alternatifs:
  - Facture proforma sur place: Possibilité de générer un récapitulatif temporaire pour signature ou accord sur place avant facture définitive.

### FR24 Exporter des rapports
Le système doit permettre au Utilisateur de télécharger des rapports en CSV, XLSX et PDF pour exploitation et archivage par les équipes.

- Acteurs: Responsable marketing, Responsable des stocks, Technicien
- Prérequis: Données filtrées ou période sélectionnée; Format d'export choisi
- Postconditions: Fichier exporté téléchargeable; Métadonnées d'export conservées
- Contraintes: Exports conformes aux formats standards (CSV, XLSX, PDF)
- Cas alternatifs:
  - Export programmé: Possibilité de programmer des exports périodiques envoyés par email.

### FR25 Collecter avis et notes clients
Le système doit permettre au Client de laisser une note et un commentaire après intervention pour mesurer la satisfaction et identifier les axes d'amélioration.

- Acteurs: Client, Responsable marketing, Directeur des ateliers
- Prérequis: Envoi automatique d'enquête après clôture de l'intervention; Canal de retour configuré
- Postconditions: Avis stocké et associé à la fiche intervention/technicien; Indicateurs de satisfaction mis à jour
- Contraintes: Conservation et anonymisation conforme RGPD si demandé
- Cas alternatifs:
  - Invitation par SMS vs email: Enquête envoyée via SMS ou email selon préférence client.

### FR26 Partager un avis sur les réseaux sociaux
Le système doit permettre au Responsable marketing de partager des avis clients publics sur les réseaux sociaux pour valoriser la satisfaction client.

- Acteurs: Responsable marketing, Directeur du réseau
- Prérequis: Consentement explicite du client pour publication; Compte réseaux sociaux lié
- Postconditions: Avis publié avec métadonnées (atelier, note); Traçabilité de la publication
- Contraintes: Respect du consentement et de la RGPD
- Cas alternatifs:
  - Partage automatique des avis très positifs: Paramétrage pour partager automatiquement les avis au-dessus d'un seuil donné après vérification.

### FR27 Gérer des campagnes marketing
Le système doit permettre au Responsable marketing de créer et d'envoyer des campagnes email, promotions et notifications pour fidéliser la clientèle.

- Acteurs: Responsable marketing
- Prérequis: Base clients segmentée; Templates de campagne disponibles
- Postconditions: Campagnes envoyées et statistiques (taux d'ouverture, conversion) collectées
- Contraintes: Respect des opt-ins et RGPD pour mailings
- Cas alternatifs:
  - Promotion ciblée automatique: Système propose des promotions ciblées basées sur comportement et historique.

### FR28 Proposer un programme de fidélité
Le système doit permettre au Client de cumuler des points ou recevoir des réductions pour encourager la fidélité et les visites récurrentes.

- Acteurs: Client, Responsable marketing
- Prérequis: Règles de fidélité configurées; Compte client actif
- Postconditions: Points crédités et utilisables selon règles; Historique de fidélité accessible
- Contraintes: Règles transparentes et communiquées au client
- Cas alternatifs:
  - Récompense ponctuelle: Offrir une réduction ponctuelle plutôt que des points selon campagne.

### FR29 Afficher une vue consolidée multi-ateliers
Le système doit permettre à la Direction du réseau de consulter une vue consolidée de la performance de l'ensemble des ateliers pour piloter la stratégie et l'expansion.

- Acteurs: Directeur du réseau, Directeur des ateliers
- Prérequis: Collecte des KPI par atelier activée; Permissions d'accès à la vue consolidée
- Postconditions: Indicateurs consolidés affichés (CA, volume, satisfaction, délai moyen)
- Contraintes: Données paginées et filtrables par période et par site
- Cas alternatifs:
  - Comparaison inter-ateliers: La vue consolidée propose des comparaisons et classements entre ateliers.

### FR30 Afficher un tableau de bord par atelier
Le système doit permettre au Responsable d'atelier de consulter un tableau de bord spécifique à son site pour piloter l'activité locale.

- Acteurs: Responsable d'atelier, Mécanicien
- Prérequis: Collecte des KPI pour l'atelier; Permissions d'accès définies
- Postconditions: Affichage des indicateurs locaux (taux d'occupation, temps moyen, réinterventions)
- Contraintes: Possibilité de zoomer sur les dossiers clients et interventions
- Cas alternatifs:
  - Vue détaillée d'une plage temporelle: Le tableau de bord peut être filtré par jour, semaine, mois.

### FR31 Suivre le taux d'occupation des ateliers
Le système doit permettre au Directeur des ateliers de consulter le taux d'occupation des ateliers et des techniciens pour répartir la charge et optimiser l'utilisation.

- Acteurs: Directeur des ateliers, Responsable d'atelier
- Prérequis: Plannings et réservations à jour; Horaires d'ouverture configurés
- Postconditions: Taux d'occupation calculé et affiché par période
- Contraintes: Données disponibles au niveau global et par atelier
- Cas alternatifs:
  - Alerte sous-utilisation: Le système peut alerter quand un atelier est significativement sous-utilisé pour proposer actions.

### FR32 Suivre le délai moyen d'attente pour un rendez-vous
Le système doit permettre au Directeur des ateliers de mesurer le délai moyen avant un rendez-vous pour piloter la réactivité du service.

- Acteurs: Directeur des ateliers, Responsable d'atelier
- Prérequis: Historique des prises de rendez-vous complet; Période d'analyse sélectionnée
- Postconditions: Délai moyen calculé et affiché; Possibilité d'export pour analyse
- Contraintes: Données ventilables par atelier et par type d'intervention
- Cas alternatifs:
  - Distribution des délais: Affichage de la répartition des délais (médiane, percentiles) en complément du moyen.

### FR33 Suivre le taux de réintervention
Le système doit permettre au Directeur des ateliers de suivre le nombre de retours après réparation pour évaluer la qualité des interventions.

- Acteurs: Directeur des ateliers, Responsable qualité
- Prérequis: Saisie des motifs et dates de réintervention associée au dossier initial
- Postconditions: Taux de réintervention calculé et historisé
- Contraintes: Période de suivi configurable (ex. 30 jours après réparation)
- Cas alternatifs:
  - Analyse par technicien: Permettre d'agréger le taux de réintervention par technicien pour ciblage formation.

### FR34 Suivre la satisfaction client
Le système doit permettre au Responsable marketing de suivre un indice de satisfaction client pour piloter les actions d'amélioration.

- Acteurs: Responsable marketing, Direction
- Prérequis: Collecte d'avis et notes après intervention; Mécanisme de calcul de l'indice configuré
- Postconditions: Indice affiché et historique disponible; Segmentation possible par atelier et technicien
- Contraintes: Mesure consolidée et datée pour comparaisons
- Cas alternatifs:
  - Indice pondéré: Permettre un calcul pondéré (ex. donner plus de poids aux avis récents).

### FR35 Gérer les droits et les rôles
Le système doit permettre à l'Administrateur de définir des droits différenciés (senior, junior, admin) pour sécuriser les opérations et clarifier les responsabilités.

- Acteurs: Administrateur IT, Responsable d'atelier, Mécanicien senior, Mécanicien junior
- Prérequis: Catalogue de rôles et permissions configuré
- Postconditions: Accès aux fonctionnalités restreint selon rôle; Journalisation des actions sensibles
- Contraintes: Possibilité de déléguer ou restreindre validations (ex. devis, clôture)
- Cas alternatifs:
  - Rôles personnalisés: Création de rôles personnalisés pour cas spécifiques (ex. formateur, approvisionnement).

### FR36 Intégrer une API de cartographie et trafic
Le système doit permettre à l'Administrateur IT d'intégrer une API de cartographie et, si disponible, des données trafic pour alimenter l'optimisation des tournées.

- Acteurs: Administrateur IT, Technicien
- Prérequis: Clés API et contrats fournisseurs disponibles; Compatibilité avec l'architecture on-premise
- Postconditions: Routes et ETA calculés via API intégrée; Logs d'appels API conservés
- Contraintes: Préférence pour solutions auditables et compatibles open-source
- Cas alternatifs:
  - Fallback sans trafic: Si les données trafic sont indisponibles, utiliser données historiques pour estimer les durées.

### FR37 Intégrer les moyens de paiement et TPE
Le système doit permettre à l'Administrateur IT d'intégrer des prestataires de paiement et des TPE mobiles pour supporter les paiements en ligne et sur place.

- Acteurs: Administrateur IT, Technicien, Responsable financier
- Prérequis: Contrats et interfaces des prestataires disponibles; Configuration sécurisée côté serveur
- Postconditions: Transactions enregistrées et réconciliées; Journal sécurisé des paiements
- Contraintes: Respect des standards bancaires et exigences d'audit
- Cas alternatifs:
  - Paiement externe redirigé: Option de redirection vers une page hébergée par le prestataire de paiement si intégration directe non souhaitée.

### FR38 Afficher disponibilité des pièces locales et ateliers proches
Le système doit permettre au Technicien de consulter les pièces disponibles dans sa camionnette et dans les ateliers proches pour éviter les allers-retours inutiles.

- Acteurs: Technicien, Responsable des stocks
- Prérequis: Inventaire du véhicule tenu à jour; Inventaires ateliers synchronisés
- Postconditions: Disponibilités affichées par proximité; Suggestion de transfert si nécessaire
- Contraintes: Données de disponibilité à jour ou marquées comme potentiellement décalées en cas d'offline
- Cas alternatifs:
  - Demande de transfert: Le technicien peut déclencher une demande de transfert de pièce depuis un autre atelier.

### FR39 Journaliser opérations et synchronisations
Le système doit permettre à l'Administrateur IT de journaliser toutes les opérations critiques (synchronisations, modifications de stock, paiements) pour auditabilité et traçabilité.

- Acteurs: Administrateur IT, Responsable des stocks
- Prérequis: Mécanisme de logging centralisé; Politique de conservation des logs
- Postconditions: Logs horodatés et consultables; Accès aux logs restreint selon rôle
- Contraintes: Conserver les logs conformément aux politiques RGPD et internes
- Cas alternatifs:
  - Export des logs pour audit: Possibilité d'exporter les journaux pour audit externe ou archivage.