# Besoins non fonctionnels

## Fiabilité

**Disponibilité du système**

* Le système doit garantir une disponibilité de 99,9 % sur les services critiques (prise de rendez-vous, gestion de planning, mise à jour des stocks).
* **Vérification :** Mesure de disponibilité via monitoring (uptime) sur 30 jours ≥ 99,9 % ; rapports d’incidents et temps moyen de rétablissement (MTTR).

**Précision des stocks**

* La tolérance d’erreur des quantités de stock doit être ≤ 1 % pour maintenir une gestion opérationnelle fiable.
* **Vérification :** Audit mensuel comparant stock physique et stock applicatif ≤ 1 % d’écart ; tests d’intégrité après opérations massives (ex. décrémentations multiples).

## Performance

**Notifications critiques**

* Les notifications critiques (modifications de planning, alertes de rupture) doivent être délivrées quasi-instantanément et visibles par les utilisateurs concernés.
* **Vérification :** 95 % des notifications délivrées en moins de 60 s ; tests de charge simulant des modifications de planning et mesure de latence.

**Synchronisation des stocks et événements**

* La latence de synchronisation des stocks et événements doit être ≤ 1 h pour les mises à jour standard, et ≤ 60 s pour les alertes critiques.
* **Vérification :** Mesure de latence sur échantillons d’opérations ; tests d’alerte et vérification des délais de réception.

## Accessibilité

**Mode hors-ligne**

* L’application doit rester opérationnelle au minimum 45 à 60 minutes hors connexion (consultation du planning, coordonnées client, historique, saisie d’intervention) et se resynchroniser automatiquement à la reconnexion.
* **Vérification :** Tests fonctionnels hors ligne pour 60 min ; validation des scénarios de synchronisation et taux de réussite ≥ 99 %.

## Scalabilité

**Montée en charge**

* L’architecture doit supporter 200 ateliers et 300 utilisateurs simultanés en période de pointe.
* **Vérification :** Tests de charge avec 300 connexions simultanées ; mesure des temps de réponse et SLA de non-régression.

## Sécurité

**Environnement d’hébergement**

* Compatibilité avec un déploiement on-premise Debian / open-source, chiffrement des données en transit et au repos, et journalisation horodatée.
* **Vérification :** Audit de sécurité (pentest), revue des configurations serveurs, chiffrement TLS + disque (AES ou équivalent), vérification des logs.

**Paiement sécurisé**

* Les intégrations de paiement doivent respecter les standards bancaires (PCI-DSS ou équivalent).
* **Vérification :** Certification ou attestation du prestataire, tests de transactions, vérification des journaux de paiement, audits réguliers.

**Conformité RGPD**

* Le système doit restreindre l’accès aux données, journaliser les accès, permettre l’extraction/effacement sur demande et conserver les traces d’audit.
* **Vérification :** Revue de conformité RGPD, tests de suppression/portabilité, logs d’accès et rapports d’audit disponibles.

## Compatibilité

**Intégrations API**

* Le système doit exposer et consommer des API standard (cartographie, trafic, paiement, TPE, CRM/ERP).
* **Vérification :** Tests d’intégration avec au moins une API de cartographie et un prestataire de paiement ; documentation et tests d’interopérabilité.

## Ergonomie

**Exports et documents clients**

* Les exports doivent être disponibles aux formats standards (PDF, CSV, XLSX) et lisibles par les services internes.
* **Vérification :** Validation de l’ouverture des fichiers générés ; tests utilisateurs sur les parcours d’export et de téléchargement.

## Maintenabilité

**Traçabilité et auditabilité**

* Toutes les synchronisations, modifications de stock et transactions critiques doivent être journalisées.
* **Vérification :** Présence de journaux horodatés, processus d’export pour audit, revues périodiques des logs.
