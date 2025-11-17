# Rapport d'évaluation : besoinsnonfonctionnels
# Généré le : 2025-10-05T22:27:29.971147
# Fichier cible : interviews.md | besoinsnonfonctionnels.md
# Hash du fichier : e0fdb70bfddf6dca+643b6aa91e619213
# Modèle : gpt-5
# Provider : openai
# Dépôt : tptd/2526/MOCI1/tdmoci/analyseaurelien.duvet
# Branche : main
# Taille du fichier : 98467 octets
================================================================================

## Note globale
3.8 / 5

## Synthèse
Le référentiel NFR couvre bien les attentes majeures exprimées en interviews: disponibilité élevée, sécurité on-premise, précision des stocks, offline, intégrations et montée en charge. Les NFR sont globalement mesurables et testables, avec une bonne attention portée à la vérification (monitoring, audits, tests de charge). Cependant, certains besoins exprimés restent non couverts ou trop génériques: contrôle d’accès par rôles (senior/junior), fraîcheur des tableaux de bord multi-ateliers/marketing, précision des ETA et optimisation de tournées, objectifs de temps de réponse des écrans, et politique de cycle de vie des données offline. La traçabilité aux sources n’est pas explicite dans le document évalué et gagnerait à être ajoutée.

## Évaluation détaillée par critère

1) Couverture & alignement sur les interviews
- Note : 4/5
- Commentaires : Couvre les piliers (99,9% dispo, offline 45–60 min, précision stock ≤1%, sécurité on-prem Debian, paiement sécurisé, intégrations, scalabilité 200 ateliers). Manquent ou sont sous-spécifiés: RBAC et cloisonnement multi-ateliers, fraîcheur des KPI réseaux et marketing, précision ETA/itinéraires, temps de réponse UX clés, politique de purge/forçage de resynchro offline.
- Éléments probants :
  - Dispo 99,9%: Anne “je vise 99.9%”; Julie “très haute disponibilité”.
  - Offline 45–60 min: Lucie “45 min à 1 h”; Thomas “au-delà d’1–2 h ça se complique”.
  - Précision stock ≤1%: Pierre “erreur ne devrait pas excéder 1%”.
  - Scalabilité: Julie “non négociable pour l’expansion”; Anne “plusieurs centaines d’utilisateurs simultanés… 200 ateliers”.
  - Sécurité on-prem Debian: Anne “serveurs sous Debian… contrôle total”.

2) Traçabilité & justification
- Note : 3/5
- Commentaires : Le contenu est aligné, mais le document NFR n’explicite pas ses justifications ni des références aux interviews. Plusieurs NFR peuvent être reliés aux verbatims, mais la traçabilité n’est pas formalisée (pas de liens/citations, pas de contexte d’acteur).
- Éléments probants :
  - Notifications <60s: Marc “quasiment instantané, pas plus d’une minute”.
  - Latence stock: Pierre “quasi-temps réel… 1h serait un compromis”.
  - Exports PDF/CSV/XLSX: Emma, Lucie, Sophie (tous confirment ces formats).

3) Qualité rédactionnelle des NFR
- Note : 4/5
- Commentaires : Les NFR sont pour la plupart clairs, catégorisés et testables (KPIs, méthodes d’audit, tests de charge). Quelques formulations restent perfectibles: “quasi-instantané” est heureusement précisé par “<60s”; “latence standard ≤1h” pour stocks est minimaliste au regard des attentes “quasi-temps réel”; manquent des SLO de temps de réponse applicatif et des critères d’ETA/itinéraires.
- Éléments probants :
  - Vérifications explicites: uptime 30 jours, 95% notifications <60s, audits RGPD/paiements, tests d’intégration API.

4) Cohérence et faisabilité
- Note : 4/5
- Commentaires : Ensemble cohérent et faisable on-prem (Debian), avec monitoring/audit. Risque: latence standard ≤1h pour les stocks peut ne pas suffire aux besoins opérationnels (attente quasi temps réel). L’offline 45–60 min est au bas de la fourchette exprimée (jusqu’à 1–2 h). Pas de contradiction majeure détectée.
- Éléments probants :
  - Pierre exige précision élevée et synchro rapide.
  - Thomas/Lucie tolèrent 1–2 h offline max dans le pire des cas.

5) Maturité globale du référentiel NFR
- Note : 3.5/5
- Commentaires : Base solide pour lancer la conception, mais des NFR critiques manquent pour l’opérationnel à l’échelle réseau et la mobilité: RBAC, fraîcheur des dashboards, ETA/itinéraires, SLO de réponse UI, cycle de vie offline, observabilité SLO/SLA. Priorisation implicite, lisible, mais à compléter.
- Éléments probants :
  - Julie/Sophie demandent pilotage réseau/marketing “quasi temps réel”.
  - Thomas demande séparation claire des droits.

## Cartographie et traçabilité

Correspondances NFR ↔ interviews
- [Fiabilité] Dispo 99,9%: Anne “je vise 99.9%… services critiques”; Julie “disponibilité très haute non négociable”.
- [Performance] Notifications <60s: Marc “quasiment instantané… pas plus d’une minute”; Lucie “dans les 15 minutes… idéalement instantané”; Emma “confirmation en quelques minutes”.
- [Accessibilité] Offline 45–60 min: Lucie “45 min à 1 h sinon problème”; Thomas “>1–2 h compromet le travail”.
- [Fiabilité] Précision stocks ≤1%: Pierre “erreur ne devrait pas excéder 1%”.
- [Scalabilité | Performance] 200 ateliers, ≥300 utilisateurs simultanés: Julie “scalabilité non négociable”; Anne “plusieurs centaines simultanés… 200 ateliers”.
- [Sécurité] On-prem Debian, chiffrement, audit: Anne “serveurs Debian… contrôle total… audits”.
- [Sécurité] Paiements conformes et auditables: Anne “transactions sécurisées, audit des flux”.
- [Compatibilité] Intégrations API (cartographie, trafic, paiement, TPE, CRM/ERP): Anne “API cartographie, TPE, paiement”; Julie “intégrations si elles ne complexifient pas”.
- [Perf | Fiabilité] Mise à jour stocks ≤1h, alertes <60s: Pierre “quasi-temps réel… 1h compromis”; Marc “alertes critiques quasi instant”.
- [Ergonomie] Exports PDF/CSV/XLSX: Emma “PDF devis/factures”; Lucie “PDF + CSV/Excel”; Sophie “CSV, XLSX, PDF”.
- [Sécurité | Conformité] RGPD: Anne “process stricts… contrôle des accès”.
- [Maintenabilité] Traçabilité/audit: Anne “surveillance/audits… logs”.

NFR non justifiés (faiblement étayés)
- “Compatibilité” incluant CRM/ERP: faible priorité côté Julie; pas de demande explicite d’Anne pour CRM/ERP. Recommandation: marquer comme “optionnel/phase 2” et documenter les cas d’usage.
- “Latence standard ≤1h pour stocks”: acceptable comme plancher, mais en-deçà de l’attente “quasi-temps réel”. Recommandation: scinder en deux NFR (temps réel interne p95 ≤5 min, agrégation batch ≤1h).

Exigences issues des interviews non couvertes
- RBAC et séparation des droits (senior/junior), responsabilité d’actions sensibles.
- Cloisonnement multi-ateliers avec vision consolidée (data scoping).
- Fraîcheur des tableaux de bord réseau/marketing (quasi temps réel à ≤15 min).
- Précision des ETA et qualité de l’optimisation d’itinéraires (p80/p95 d’erreur).
- SLO de temps de réponse des opérations clés (prise de RDV, consultation planning/stock).
- Politique offline avancée: durée maximale offline, forçage de resynchro, purge locale chiffrée.
- Observabilité SLO/SLA: exposition de métriques pour vérif. par l’IT.
- Continuité d’activité (RPO/RTO) pour on-prem (non évoqué explicitement mais implicite au niveau d’exigence).

## Qualité des NFR

Points forts
- Mesurables avec méthodes de vérification explicites (uptime, tests de charge, audits).
- Alignement fort sur sécurité on-prem et conformité (RGPD, paiements).
- Couverture claire des besoins opérationnels clés (dispo, offline minimal, précision des stocks, scalabilité).
- Prise en compte des intégrations externes et des exports.

NFR à améliorer
- Notifications: préciser taux de réussite global et fallback (ex. email/SMS) pour critiques.
- Stocks: relever l’objectif de latence standard vers quasi-temps réel pour décrémentations; distinguer flux critiques vs batch.
- Offline: définir durée max offline (ex. ≤4 h), purge auto (ex. ≤24 h), périmètre de données, forçage de resynchro.
- Performance UX: ajouter SLO de temps de réponse p95 pour écrans critiques (planning, RDV, stock).
- Pilotage réseau/marketing: ajouter SLA de fraîcheur des dashboards (≤15 min) et disponibilité des exports programmés.
- Accès/Permissions: ajouter un NFR RBAC formel avec SoD (senior/junior), et cloisonnement multi-ateliers.
- Itinéraires/ETA: ajouter NFR d’exactitude (p80/p95).

## Recommandations prioritaires

1. Contrôle d’accès et cloisonnement multi-ateliers
   - Problème: Absence de RBAC et d’isolation des données par atelier.
   - Action: Introduire un NFR “RBAC + scoping multi-sites” (rôles, permissions, traçabilité des actions sensibles).
   - Impact: Sécurité, qualité, responsabilité claire, conformité RGPD, réduction des erreurs.

2. Fraîcheur des données opérationnelles et dashboards
   - Problème: Latence stocks trop permissive (≤1h) et absence de SLA pour KPI réseau/marketing.
   - Action: Distinguer “événements critiques ≤60s” et “mises à jour opérationnelles p95 ≤5 min”; SLA dashboards réseau/marketing p95 ≤15 min.
   - Impact: Décision plus rapide, moins d’attente client, meilleurs arbitrages d’approvisionnement.

3. Performance et précision des tournées/ETA
   - Problème: Aucun objectif sur la qualité de l’optimisation et la précision ETA.
   - Action: NFR “ETA p80 ≤10 min, p95 ≤15 min” et suivi continu de l’erreur; tests sur données trafic réelles.
   - Impact: Ponctualité, satisfaction client, productivité des interventions.

4. Politique offline complète
   - Problème: Durée offline minimale définie mais pas de limite max, ni purge et règles de synchro sécurisée.
   - Action: NFR “offline ≤4 h avant resynchro forcée; cache limité au planning du jour; chiffrement fort; purge ≤24 h”.
   - Impact: Cohérence des données, sécurité, conformité aux attentes IT.

5. SLO de réactivité applicative et observabilité
   - Problème: Pas d’objectifs de temps de réponse, observabilité peu spécifiée.
   - Action: NFR “p95 <500 ms lecture, <2 s création RDV; expo métriques (Prometheus), traces et alertes SLO”.
   - Impact: Expérience fluide, pilotage SLA 99,9% vérifiable, MTTR réduit.

## NFR manquants à formuler

1) Sécurité | Contrôle d’accès (RBAC) et scoping multi-ateliers
- Énoncé: Le système doit implémenter un RBAC avec séparation des devoirs: un mécanicien junior ne peut pas valider une réparation complexe ni modifier les stocks; l’accès aux données est restreint à l’atelier de rattachement, avec vision consolidée pour les rôles “direction réseau”. 100% des actions sensibles doivent être journalisées.
- Méthode de vérification: Matrice des rôles/permissions; tests d’acceptation par rôle; audit des logs d’actions sensibles; tests d’accès inter-ateliers.
- Citations: Thomas “distinguer clairement droits/fonctions junior vs senior”; Julie/Marc “vision consolidée + vue par atelier”.

2) Performance | Fraîcheur des données opérationnelles et KPI
- Énoncé: Les mises à jour opérationnelles (statuts réparations, stocks non critiques) doivent se propager p95 ≤5 minutes; les tableaux de bord réseau/marketing doivent afficher des données p95 ≤15 minutes.
- Méthode de vérification: Mesures de latence bout-en-bout; tests de pipeline ETL/streaming; rapports hebdomadaires de fraîcheur.
- Citations: Sophie “accès quasi temps réel aux données marketing”; Julie “pilotage consolidé du réseau”.

3) Performance | Précision ETA et optimisation d’itinéraires
- Énoncé: L’ETA communiquée aux clients/techniciens aura une erreur p80 ≤10 minutes et p95 ≤15 minutes; l’algorithme d’optimisation doit minimiser le temps total de trajet (réduction ≥15% vs baseline non optimisée en test).
- Méthode de vérification: Comparaison ETA vs réel sur échantillons; A/B tests de tournées; journal d’écart.
- Citations: Lucie “estimations temps de trajet fiables”; Emma “marge d’erreur max 10 min”.

4) Sécurité | Offline: durée maximale, chiffrement et purge
- Énoncé: En mode offline, l’application fonctionne jusqu’à 4 heures avant resynchronisation forcée. Les données locales sont limitées au planning/jour et chiffrées (AES-256). Purge automatique ≤24 h après synchronisation.
- Méthode de vérification: Tests offline prolongés; vérification du chiffrement au repos; tests de purge; scénarios de conflits.
- Citations: Anne “durée offline quelques heures, contrôle de la synchro, chiffrement et purge”; Lucie “besoin offline 45–60 min”.

5) Performance | Réactivité applicative
- Énoncé: Temps de réponse p95 <500 ms pour consultation planning/stock; p95 <2 s pour création/modification de RDV; p95 <1 s pour affichage mobile (4G).
- Méthode de vérification: Tests de charge et de performance par parcours; monitoring APM; rapports p95/p99.
- Citations: Marc “réduire délai de confirmation RDV”; Thomas “planning en temps réel”.

6) Maintenabilité | Observabilité SLO/SLA
- Énoncé: Exposer métriques techniques et métiers (Prometheus/OpenTelemetry), tableaux de bord et alertes couvrant SLA 99,9%, latence notifications, fraîcheur des données, taux de synchro offline, et erreurs d’intégration.
- Méthode de vérification: Revue des dashboards/alertes; tests d’incident simulé; rapport mensuel SLO.
- Citations: Anne “je veux toutes les métriques pour vérifier le SLA”.

(Optionnel mais recommandé)
7) Fiabilité | Continuité d’activité (on-prem)
- Énoncé: Sauvegardes horaires incrémentales et quotidiennes complètes; RPO ≤15 min; RTO ≤60 min; tests de restauration trimestriels.
- Méthode de vérification: Procès-verbaux de tests de restauration; rapports de backup.
- Citations: Implicite via exigences de haute dispo et contrôle IT d’Anne.

## Conclusion
- Niveau de maturité des NFR : Intermédiaire
- Prêt pour implémentation : Partiellement
- Justification : Le socle couvre disponibilité, sécurité on-prem, offline minimal, précision stock, intégrations et scalabilité avec des métriques testables. Il manque toutefois des NFR clés pour l’exploitation réseau/marketing, la mobilité (ETA), le contrôle d’accès, la réactivité applicative et la politique offline complète.
- Prochaines étapes recommandées :
  - Atelier de cadrage NFR complémentaires (RBAC/scoping, ETA, fraîcheur KPI, SLO UI, offline lifecycle).
  - Mise à jour du référentiel avec citations/interviews et priorisation (Must/Should/Could).
  - Prototypage et tests de charge/perf sur parcours critiques (prise de RDV, synchro stock, notifications).
  - Conception observabilité (dashboards SLO/SLA, alerting) et plan de test DR (si retenu).
  - Revue sécurité/rgpd conjointe avec l’IT (chiffrement local offline, journaux d’accès, purge).
