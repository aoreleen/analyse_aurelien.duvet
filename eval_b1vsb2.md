# Rapport d'évaluation : b1vsb2
# Généré le : 2025-10-11T10:02:56.164493
# Fichier cible : eval_besoins.md | eval_besoins-2.md
# Hash du fichier : 3a73f35835d7ef66+30ff0807bd503efe
# Modèle : gpt-5
# Provider : openai
# Dépôt : tptd/2526/MOCI1/tdmoci/analyseaurelien.duvet
# Branche : main
# Taille du fichier : 33713 octets
================================================================================

Introduction
Deux évaluations (A du 01/10 et B du 08/10) ont été produites avec le même prompt sur la même base de besoins et d’entretiens. Elles aboutissent globalement au même jugement (qualité globale 4/5, homogénéité 4/5), mais diffèrent sur la priorisation, la couverture/traçabilité et l’identification des manques. Ci-dessous, une comparaison structurée pour déterminer s’il y a une progression.

1) Synthèse individuelle
- Évaluation A – Points clés
  - Forces: structure claire, notation détaillée par critère, repérage précis de redondances (FR16/FR32, FR24/FR33) et d’un doublon (FR34), propositions de critères d’acceptation concrets et contextualisés, matrice de correspondance B↔A fournie, détection d’un “besoin en trop” (FR36 non tracé) et d’un ensemble de manques opérationnels (PO fournisseurs, disponibilités, pick list, transferts, suivi client, validation d’adresse, notifs ETA).
  - Limites: traçabilité partielle (97%, 35/36), priorisation incomplète mais présente (3/5), peu de NFR chiffrées globales (SLA, P95), quelques champs à normaliser (acteurs, terminologie).
- Évaluation B – Points clés
  - Forces: maintien de la structure, enrichissement des NFR (latences, P95, chiffrement, purge offline), exemples de critères d’acceptation chiffrés, extension de la table de correspondance et revendication d’une couverture 100%, recommandations sur MoSCoW et gouvernance (RASCI, versioning).
  - Limites: priorisation jugée absente (2/5), cohérence interne légèrement moindre (4/5 vs 5/5), angles morts ou requalifications discutables sur les manquants (oublis de PO fournisseurs, disponibilités, pick list, transferts; “annulations/no-show” et “analytics comportement client” considérés manquants alors qu’A les couvrait), moindre focalisation sur les doublons précédemment signalés.

2) Tableau comparatif

| Critère | Évaluation A | Évaluation B | Différence notable ? |
| Clarté | 4/5, quelques termes vagues et un doublon FR34 | 4/5, mêmes constats sur seuils vagues (“quasi temps réel”) | Non, niveau équivalent |
| Atomicité | 4/5, recouvrements FR16/FR32, FR24/FR33 | 4/5, recouvrement exports (FR24 vs rapports) | Oui, B ne reprend pas les doublons A (FR16/FR32, FR34) |
| Testabilité | 3/5, propose CA détaillés par FR critique | 3/5, propose CA chiffrés (P95, délais) | Oui, B renforce l’angle NFR/SLAs |
| Cohérence | 5/5, pas de contradictions | 4/5, légère tension (ex. CA/finance) | Oui, légère régression de cohérence |
| Non-redondance | 4/5, doublons identifiés précisément | 4/5, signale surtout exports | Oui, B passe sous silence des doublons notés par A |
| Traçabilité | 3/5, 97% FR justifiés, demande liens/citations par FR | 3/5, revendique 100% + tableau étendu, mais toujours sans liens par FR | Oui, progrès de couverture, pas de progrès de mécanisme (toujours 3/5) |
| Priorisation | 3/5, présente mais incomplète (FR35/36) | 2/5, jugée absente, recommande MoSCoW | Oui, diagnostic plus sévère et aggravation du score |
| Faisabilité/Contraintes | 4/5, offline, RGPD, paiements | 4/5, ajoute SLO/SLA, chiffrement, purge | Oui, B étend les NFR |
| Conformité/Terminologie | 4/5, normalisation à faire (“Technicien/Mécanicien”) | 4/5, même point, propose harmonisation | Non, équivalent |
| Couverture vs A | 97% (35/36), 1 “en trop” (FR36) | 100% (tous FR justifiés), 0 “en trop” | Oui, B revendique 100% et réinterprète FR “en trop” |
| Manquants | Liste riche: suivi, adresses, PO fournisseurs, dispos/horaires, pick list, transferts, ETA client | Liste différente: suivi, annulations/no-show, retards, adresses, analytics marketing | Oui, B oublie des manques opérationnels relevés par A |
| Recommandations | Très opérationnelles (gabarit, CA, consolidation FR, traçabilité testable) | Opérationnelles + gouvernance (MoSCoW, RASCI, versioning, SLAs) | Oui, B ajoute gouvernance/NFR, mais omet certaines consolidations |

3) Analyse de progression
- Améliorations concrètes
  - Précision des NFR: délais chiffrés, P95/P99, chiffrement, purge offline, disponibilité cible.
  - Couverture déclarée: passe de 97% à 100%, avec une table de correspondance élargie et justification de besoins précédemment jugés “en trop” (droits/roles, intégrations IT).
  - Gouvernance de spécification: recommandations RASCI, versioning, changelog, et MoSCoW avec liste Must.
- Régressions ou points moins bien traités
  - Priorisation: baisse du score (3 → 2) et absence de preuve que la priorisation a été effectivement ajoutée dans les FR.
  - Manques opérationnels: B n’intègre pas plusieurs manquants critiques identifiés par A (PO fournisseurs, disponibilités/horaires, pick list, transferts de stock), et marque à tort comme “manquants” des items couverts dans A (annulations/no-show, analytics comportement).
  - Cohérence interne et doublons: baisse de 5 → 4; non-traitement explicite des doublons FR16/FR32 et du doublon éditorial FR34 relevés par A.
- Cohérence globale des deux analyses
  - Structure, vocabulaire et critères d’évaluation restent alignés. B introduit un cadre NFR/GRC plus poussé, mais présente des divergences d’interprétation sur la couverture et les manquants.

3bis) Prise en compte des commentaires de l’évaluation A
- Ajouter des critères d’acceptation mesurables et des SLA: repris et approfondis par B (OK).
- Consolider FR16/FR32, clarifier FR24/FR33, corriger FR34: partiellement repris (exports), mais pas d’adresse explicite aux doublons FR16/FR32 ni au doublon FR34 (À renforcer).
- Normaliser acteurs et compléter priorités: terminologie actée en recommandation, mais priorisation toujours absente (À faire).
- Renforcer la traçabilité par citations/ID par FR: B ajoute une table et des tags d’interlocuteurs en exemple, mais pas de liens au niveau de chaque FR (Partiel).
- Couvrir les manquants à forte valeur (suivi client, adresses, PO, disponibilités): B reprend suivi et adresses, mais ignore PO, disponibilités, pick list, transferts; ajoute à la place annulations/no-show et retards (déjà en partie couverts selon A) (Partiel/à corriger).
- Recommandations oubliées à réintégrer (formulations suggérées)
  - Gestion des commandes fournisseurs (PO) et réceptions: “Créer/valider des bons de commande, suivre réception partielle, incrémenter stock à la réception; statut PO (brouillon, émis, partiellement reçu, clôturé).”
  - Gestion des disponibilités/horaires techniciens et capacités atelier: “Horaires, absences, règles de capacité bloquant la prise de RDV hors dispo.”
  - Pick list pour tournées/atelier: “Génération de listes de prélèvement consolidées par tournée avec validation.”
  - Transferts inter-ateliers: “Demande, expédition, réception avec traçabilité et mise à jour stock.”

4) Focus sur la couverture des besoins
- Besoins “en trop”
  - A en identifie 1 (gestion comptes mécaniciens) non tracé; B contre-argumente en le justifiant via “droits/roles” et des verbatims supplémentaires. Amélioration plausible, mais la preuve reste dans l’évaluation, pas dans les FR.
- Besoins manquants
  - A: panorama large incluant des besoins opérationnels supply/planification (PO, disponibilités, pick list, transferts) + expérience client (suivi, adresses, ETA notifs).
  - B: recentre sur expérience client (suivi, retards, no-show, adresses) et marketing analytics, mais omet plusieurs manques opérationnels clés remontés par A.
- Justifications supplémentaires
  - B apporte des chiffres cibles (p. ex. P95 ≤ 60s) et rattache des thèmes IT (journalisation, intégrations) à des verbatims (Anne), ce qui renforce la plausibilité de certains besoins.

5) Évaluation de la maturité
- Note de progression: 3/5 (statu quo global)
- Justification
  - + Amélioration nette des NFR/SLAs et de la gouvernance (RASCI, versioning), meilleure justification des besoins auparavant “en trop”, couverture revendiquée 100%.
  - − Non-prise en compte de manques opérationnels majeurs déjà signalés, ré-étiquetage discutable de certains items comme “manquants”, priorisation non résolue, baisse de cohérence et oubli des doublons relevés.

6) Recommandations pour poursuivre la progression
- Fermer les écarts déjà identifiés par A
  - Ajouter les FR manquants côté opérations: PO fournisseurs/réceptions, disponibilités/horaires/ capacité, pick list, transferts inter-ateliers.
  - Revalider “annulations/no-show” et “analytics comportement client” pour éviter les contradictions entre évaluations.
- Priorisation et traçabilité
  - Déployer une priorisation MoSCoW formalisée et signée (par acteur/interview), avec rationales et impacts.
  - Intégrer dans chaque FR un champ “Sources” (interview, citation, horodatage) et maintenir une matrice A↔B↔Tests.
- Qualité interne des FR
  - Éliminer les doublons (fusion FR16/FR32, clarifier FR24 vs FR33, corriger FR34).
  - Harmoniser terminologie des rôles et compléter systématiquement les critères d’acceptation chiffrés (latences, précision ETA, bornes offline, taux de blocage collisions).
- NFR et performance
  - Caler des SLO/SLA globaux (ex. disponibilité, P95 notifs, précision ETA) et les décliner par FR critique.
- Gouvernance et évolution
  - Tenir un changelog des FR et une table de correspondance d’IDs entre versions pour éviter les divergences d’interprétation (comme les écarts FR21–FR39 observés).
- Points à surveiller à la prochaine évaluation
  - Existence effective de la priorisation dans le document de besoins.
  - Présence de citations/IDs source dans chaque FR.
  - Couverture des manques opérationnels supply/planification précédemment omis.
  - Résolution des doublons/redondances et correction des incohérences relevées.

Verdict final
Y a-t-il progression ? ⚠️ Statu quo
- B progresse sur les NFR/SLAs, la justification de certains besoins et la gouvernance de la spécification. Toutefois, il n’intègre pas plusieurs manques opérationnels clés signalés par A, dégrade la priorisation, et ne traite pas certains doublons. Au global, les avancées sont réelles mais compensées par de nouveaux angles morts, d’où un statu quo avec progrès limités.