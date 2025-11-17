# Rapport d'évaluation : besoins-2
# Généré le : 2025-10-08T11:44:17.076125
# Fichier cible : interviews.md | besoinsfonctionnels.md
# Hash du fichier : e0fdb70bfddf6dca+e9fd3da959dd960b
# Modèle : gpt-5
# Provider : openai
# Dépôt : tptd/2526/MOCI1/tdmoci/analyseaurelien.duvet
# Branche : main
# Taille du fichier : 120558 octets
================================================================================

Voici l’évaluation demandée, structurée en 5 sections.

1) Qualité des besoins fonctionnels (B)

Notes sur 1–5, avec justification et exemples de B

- Clarté et absence d’ambiguïté: 4/5
  - Points forts: Formulations “Le système doit…”, acteurs, prérequis, postconditions, contraintes et cas alternatifs présents et clairs (ex. FR1, FR7, FR18).
  - Limites: Quelques termes non bornés temporellement ou seuils vagues (“quasi temps réel” FR3, FR8; “prendre en compte données trafic si disponible” FR15/16 sans fallback explicite, bien que FR36 le mentionne).
- Atomicité et granularité homogène: 4/5
  - Points forts: Niveaux comparables (une capacité par FR), regroupements cohérents (stocks FR7–FR14; mobilité FR15–FR19; KPI FR29–FR34).
  - Limites: Léger recouvrement export “global” (FR24) vs exports spécifiques intégrés à chaque rapport (FR11–FR14).
- Testabilité / Vérifiabilité: 3/5
  - Points forts: Pré/Postconditions facilitent la vérification (FR1, FR7, FR18).
  - Limites: Critères d’acceptation mesurables souvent absents (ex. délais exacts de notif “quasi réel”, SLA offline maximal, résolution de conflits de synchro).
  - Suggestions de critères candidats (extraits):
    - FR1 Prendre rendez-vous:
      - CA1: Une confirmation est envoyée au client ≤ 2 minutes après réservation.
      - CA2: Aucune double réservation d’une ressource (atelier/technicien/véhicule) ne survient dans 100% des tests de collision.
    - FR3 Notifications nouveau RDV:
      - CA1: Délai de livraison notif critique ≤ 60 secondes pour 95e percentile.
      - CA2: Fallback email si push échoue > 2 minutes.
    - FR7 Décrément stock:
      - CA1: Décrément effectué ≤ 5 secondes après validation d’utilisation de pièce.
      - CA2: Écriture d’un journal horodaté (pièce, quantité, intervention, user).
    - FR15 Optimisation tournées:
      - CA1: L’itinéraire proposé respecte 100% des créneaux horaires durs.
      - CA2: L’utilisateur peut basculer entre “distance minimale” et “durée minimale”.
    - FR18 Offline:
      - CA1: Données chiffrées localement (AES-256) avec purge auto ≤ 24h.
      - CA2: Fonctionnement offline garanti 60 min avec accès planning + coordonnées + historique pertinent.
    - FR35 Droits/roles:
      - CA1: Un junior ne peut pas clôturer une réparation “complexe” sans validation senior.
      - CA2: Journalisation des élévations de privilège.
- Cohérence interne et absence de contradictions: 4/5
  - Cohérence entre contraintes IT (on-prem, audit, chiffrement) et fonctionnalités (FR18/19/36/37/39).
  - Légère tension entre “CA pas prioritaire” (Marc) et FR29 incluant CA; couverte par Julie qui souhaite suivre le CA réseau.
- Non-redondance: 4/5
  - Faibles recouvrements: export (FR24) vs exports propres aux rapports; notifs client (FR5) vs ETA (FR17) qui ont des objectifs distincts.
- Traçabilité (identifiants, références, lien vers sources): 3/5
  - Points forts: Numérotation FR1–FR39 homogène.
  - Limites: Pas de lien explicite vers des verbatims A, ni statut de couverture par source.
- Priorisation: 2/5
  - Non présente. Les interviews donnent pourtant une priorisation claire (Marc: RDV/planning, suivi réparations, stock).
- Faisabilité et contraintes: 4/5
  - Bon cadrage des contraintes clés (offline chiffré, intégrations paiement/cartographie, auditabilité).
  - À préciser: SLO/SLA explicites (latences, disponibilité), bornes de durée offline, capacité volume (utilisateurs concurrents).
- Conformité format et terminologie: 4/5
  - Bonne homogénéité “Le système doit…”, champs structurés. Terminologie parfois alternante “Technicien/Mécanicien” à harmoniser.

Note d’homogénéité globale: 4/5
- Style, structure, granularité: bons et réguliers. Quelques champs méritent des seuils chiffrés.

Principaux points d’amélioration (priorisés)
1) Ajouter critères d’acceptation mesurables (latences, SLA offline/sync, ETA marge d’erreur déjà renseignée à 10 min FR17).
2) Introduire une priorisation MoSCoW (Must: RDV/planning, notifs, offline, stock, paiement; Should: KPI, campagnes; Could: partage réseaux sociaux auto).
3) Renforcer la traçabilité vers A (tag par interlocuteur + citation clé).
4) Compléter les besoins manquants orientés client (suivi d’avancement, gestion annulations/no-show, notifs retard).
5) Harmoniser terminologie acteurs (Technicien vs Mécanicien) et préciser constantes temporelles (“quasi temps réel”).

Exemples de reformulations concises
- FR3: “Les notifications critiques (nouveau RDV, modification/annulation, seuil stock critique) sont livrées ≤ 60 secondes (P95); fallback email ≤ 2 minutes si push échoue.”
- FR18: “Offline garanti 60 minutes; forcer resynchro au-delà de 4h; données locales chiffrées et purgées ≤ 24h.”

2) Traçabilité et couverture vis-à-vis des entretiens

Table de correspondance (extrait)

| Besoin (B) | Preuves (A) – extraits | Justification du lien |
|---|---|---|
| FR1 Prendre un RDV | “gestion des rendez-vous… éviter les chevauchements” (Marc) ; “choix du créneau” (Emma) | Réservation en ligne + confirmation pour fluidifier. |
| FR2 Gérer planning | “vision claire… qui fait quoi, où, et quand” (Marc) ; “tableau mural/Excel” (Thomas) | Planification centralisée atelier/domicile. |
| FR3 Notifier nouveau RDV | “notification directe et visible” (Thomas) | Alerte immédiate au technicien. |
| FR4 Liste de tâches | “liste de tâches quotidienne… gain de temps” (Thomas) | Priorisation opérationnelle. |
| FR5 Confirmations/rappels | “confirmation quasi instantanée” (Emma) ; “réduire no-show” (Marc) | Confirmer et rappeler pour limiter les manqués. |
| FR6 Historique réparations | “fiches papier… pas idéal” (Thomas) ; “historique du vélo… mine d’or” (Lucie) | Historique consultable pour diagnostic. |
| FR7 Décrément stock auto | “se décrémenter automatiquement” (Pierre) | Synchroniser terrain/stock en temps réel. |
| FR8 Alerte seuil stock | “alerte automatique… sous seuil minimum” (Pierre) | Anticiper ruptures critiques. |
| FR9 Suggestions commande | “suggestions de commandes… je garde la main” (Pierre) | Proposer, laisser la validation finale. |
| FR11–14 Rapports stock | “rotation… articles les plus utilisés… fournisseurs… coûts” (Pierre) | Suite de rapports demandés. |
| FR15 Optimiser tournées | “optimiser les tournées… trafic en temps réel” (Lucie) | Itinéraires optimisés. |
| FR16 ETA | “estimation du temps de trajet… la plus juste” (Lucie) | ETA fiable pour planning. |
| FR17 ETA client | “marge d’erreur… 10 minutes max” (Emma) | Communiquer ETA avec précision. |
| FR18 Offline essentiel | “accès hors ligne… 45 à 60 minutes” (Lucie) | Cache local chiffré et opérationnel. |
| FR19 Sync après offline | “synchro contrôlable… audit” (Anne) | Contrôle et traçabilité IT. |
| FR20 Devis en ligne | “devis clairs et rapides” (Sophie) ; “transparence prix” (Emma) | Estimation/acceptation avant réparation. |
| FR21 Paiement en ligne | “payer en ligne… modernité” (Emma) | Sécuriser transaction. |
| FR22 TPE mobile | “payer directement auprès du mécanicien mobile” (Emma) | Encaissement sur site. |
| FR23 Facture | “facturation… je dois attendre de revenir” (Lucie) | Émettre facture sur place/après. |
| FR24 Exports | “PDF… CSV/Excel” (Lucie, Sophie) | Formats d’export demandés. |
| FR25–26 Avis + social | “enquête de satisfaction” (Marc) ; “intégrer un système d’avis/notation” + “réseaux sociaux must-have” (Sophie) | Collecter et valoriser avis. |
| FR27 Campagnes marketing | “campagnes emails, promotions, fidélité” (Sophie) | Activation marketing. |
| FR28 Fidélité | “programme de fidélité… points/réductions” (Emma/Sophie) | Rétention client. |
| FR29 Vue consolidée | “vision consolidée… indispensable” (Julie) | Pilotage réseau. |
| FR30 Dashboard atelier | “capacité de zoomer sur chacun” (Marc) | Vision locale détaillée. |
| FR31 Occupation | “taux d’occupation… répartir la charge” (Marc) | KPI d’utilisation. |
| FR32 Délai moyen RDV | “délai moyen… important pour clients” (Marc) | KPI réactivité. |
| FR33 Réinterventions | “retours suite à réparation” (Marc) | KPI qualité. |
| FR34 Satisfaction | “indice de satisfaction client” (Marc, Sophie) | KPI satisfaction. |
| FR35 Droits/roles | “distinguer droits senior/junior” (Thomas) | Sécurité/qualité. |
| FR36 Carto/Trafic API | “API cartographie… contrôle, open source” (Anne) | Intégration auditable. |
| FR37 Paiements/TPE | “paiements sécurisés… intégration on-prem” (Anne) | Conformité et audit. |
| FR38 Dispo pièces locales | “savoir ce que j’ai dans ma camionnette… ateliers proches” (Lucie) | Réduire allers-retours. |
| FR39 Journalisation | “outils open source… audits… logs” (Anne) | Traçabilité.

Indicateurs de couverture
- % des besoins B avec au moins une preuve A: 100% (tous les FR trouvent un appui explicite dans A).
- Thèmes A majeurs couverts:
  - RDV/planning/notifications, offline/sync, optimisation tournées/ETA, stocks (décrément, seuils, suggestions, rapports), paiements/facturation, historique réparations, KPI (occupation, délai, réintervention, satisfaction), vues consolidée et par atelier, droits/roles, marketing (avis, social, campagnes, fidélité), intégrations carto/paiement, journalisation/audit.
- Thèmes A majeurs non couverts (ou partiellement):
  - Suivi d’avancement côté client (statut en temps réel de la réparation).
  - Gestion des annulations/no-show + liste d’attente et replanification rapide.
  - Notifs proactives de retard/incident de stock vers le client (au-delà des rappels RDV).
  - Validation d’adresse et consignes d’accès (qualité d’adresse, géocodage).
  - Analytique comportement client (services les plus demandés, fréquence de visites) — mentionné par Sophie, pas formalisé en besoin dédié.

3) Anomalies de couverture

Besoins “en trop” (non justifiés par A)
- Aucun identifié. Même les points marketing (FR26–FR28) et CA dans FR29 sont étayés par Sophie/Julie.

Besoins manquants (propositions)
- NM1 Suivi d’avancement client
  - Formulation: “Le système doit permettre au Client de consulter en temps réel le statut de sa réparation (diagnostic, en attente pièce, en cours, prêt).”
  - Critères candidats: statut mis à jour ≤ 5 min après changement; notif automatique sur passage “prêt”.
  - Justification A: “suivre l’avancement de sa réparation” (Sophie); “je veux être prévenue dans l’heure” (Emma).
- NM2 Gestion annulation/no-show + liste d’attente
  - Formulation: “Le système doit gérer annulations et no-show, proposer replanification automatique et activer une liste d’attente priorisée.”
  - Critères: marquage no-show; taux suivi; suggestion comblement créneau; notif technicien ≤ 1 min.
  - Justification A: “taux de rendez-vous annulés… on n’a pas de statistique fiable” (Marc).
- NM3 Notifs proactives de retard
  - Formulation: “Le système doit notifier le client en cas de retard prévu > 10 min (ETA) ou délai causé par rupture de pièce.”
  - Critères: déclenchement auto si ETA dérive > 10 min ou FR8 déclenche impact intervention.
  - Justification A: “transparence… si retard, le savoir vite” (Emma).
- NM4 Validation adresse et consignes d’accès
  - Formulation: “Le système doit valider les adresses (géocodage) et permettre la saisie de consignes d’accès.”
  - Critères: taux d’adresses géocodées ≥ 99%; champ consignes obligatoire pour domicile.
  - Justification A: “adresse exacte… accès compliqué” (Lucie).
- NM5 Behaviour analytics marketing
  - Formulation: “Le système doit fournir des rapports services les plus demandés, fréquence de visites clients, conversion prises de RDV en ligne.”
  - Critères: filtres par atelier/période; export CSV/XLSX; refresh quotidien.
  - Justification A: “données sur le comportement des clients (services les plus demandés, fréquence des visites)” (Sophie).

Doublons/incohérences entre B (proposition de consolidation)
- Exports: FR24 couvre les formats d’export. Dans FR11–FR14, remplacer “exportable” par “voir FR24 pour formats/export planifié”.
- Terminologie: Harmoniser “Technicien/Mécanicien” (ex. choisir “Technicien” partout) et “Responsable des ateliers / Directeur des ateliers” (clarifier rôles).

4) Recommandations

Nettoyage et normalisation
- Nomenclature: unifier acteurs (Technicien, Responsable d’atelier, Directeur des ateliers, Responsable stocks, Responsable marketing, Admin IT).
- Gabarit: conserver Acteurs/Pré/Post/Contraintes/Cas alternatifs + ajouter “Critères d’acceptation” standardisés (latences, SLA, seuils).
- Référencement: Ajouter “Sources” avec tag interlocuteur et citation brève A (ex. [Marc] “gestion des rendez-vous…”) par FR.

Améliorer la traçabilité
- Introduire un champ “Origine” dans chaque FR (Marc/Thomas/Lucie/Pierre/Julie/Sophie/Anne) + lien vers paragraphe d’entretien.
- Maintenir une matrice RASCI des acteurs clés par FR.
- Versionner les FR (v1.0, date, auteur) avec changelog.

Priorités d’action (top 5)
1) Ajouter critères d’acceptation quantifiés aux FR critiques temps réel (FR1, FR3, FR5, FR7, FR15–FR19, FR37, FR39).
2) Créer les FR manquants NM1–NM5 (suivi client, annulations/no-show, retards, adresses, analytics marketing).
3) Définir une priorisation MoSCoW alignée interviews (Must: FR1–FR2–FR3–FR6–FR7–FR8–FR15–FR18–FR19–FR21–FR22–FR23–FR35–FR36–FR37).
4) Harmoniser terminologie des rôles et l’export (référencer FR24).
5) Ajouter exigences non-fonctionnelles clés (SLA 99,9% dispo, P95 latences notifs ≤ 60s, sécurité RGPD/chiffrement at-rest et in-transit, capacité volume utilisateurs).

5) Synthèse

- Score qualité global des besoins B: 4/5
  - Raisons: très bonne couverture, structure claire, contraintes IT bien intégrées; manque de critères chiffrés et de quelques fonctions client.
- Score d’homogénéité: 4/5
  - Raisons: structure stable, quelques divergences terminologiques et de précision métrique.
- Taux de couverture (B couverts par A): 100%
  - Tous les FR trouvent un appui explicite dans les verbatims.
- Top 3 risques si non corrigé
  1) Ambiguïtés opérationnelles (latences/SLAs non bornés) pouvant dégrader l’adoption (notifs, offline/sync, ETA).
  2) Expérience client incomplète (pas de suivi d’avancement, absence de gestion proactive des retards/annulations) impactant satisfaction/fidélité.
  3) Dette de traçabilité/priorisation (sans MoSCoW et liens aux sources) augmentant le risque de dérive fonctionnelle et de rework.

Citations brèves (A) utilisées dans cette analyse
- “gestion des rendez-vous… éviter les chevauchements” (Marc)
- “alerte automatique… sous seuil minimum” (Pierre)
- “optimiser les tournées… trafic en temps réel” (Lucie)
- “marge d’erreur… 10 minutes max” (Emma)
- “intégrer un système d’avis/notation… réseaux sociaux must-have” (Sophie)
- “API cartographie… paiement… contrôle on-prem” (Anne)

En résumé, l’ensemble B est solide, bien aligné sur A et très complet. Les gains prioritaires sont la mise sous contrôle des métriques (acceptation), l’expérience client (suivi/retards/annulations) et la traçabilité/priorisation.