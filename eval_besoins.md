# Rapport d'évaluation : besoins
# Généré le : 2025-10-01T12:31:48.285826
# Fichier cible : interviews.md | besoinsfonctionnels.md
# Hash du fichier : 932c28f8fb27ab65+58c8c777270581d9
# Modèle : gpt-5
# Provider : openai
# Dépôt : tptd/2526/MOCI1/tdmoci/analyseaurelien.duvet
# Branche : main
# Taille du fichier : 79144 octets
================================================================================

Voici l’évaluation demandée, structurée et actionnable.

1) Qualité des besoins fonctionnels (B)

Notes par critère (1–5) avec justification et exemples

- Clarté et absence d’ambiguïté — 4/5
  - Points positifs: quasi toutes les exigences suivent la formulation “Le système doit permettre…”, avec acteurs, pré/postconditions, contraintes et cas alternatifs (ex. FR11 décrémentation offline, FR12 seuils et rappels, FR25 trafic en temps réel).
  - Ambiguïtés résiduelles: termes vagues (“liste de tâches exportable” FR6 sans préciser formats; “notification” FR5 sans SLA/délai), usage ponctuel de personas dans les acteurs (ex. “Lucie Roue” dans FR25) à normaliser, et une description dupliquée dans FR34.

- Atomicité et granularité homogène — 4/5
  - Homogénéité globalement bonne: exigences de taille comparable et au même niveau (ex. FR1–FR7 sur la planification/prep, FR10–FR15 sur stock).
  - Légère hétérogénéité: FR28 mêle édition de facture et encaissement (deux capacités testables distinctes), FR16 et FR32 recouvrent la même idée (tableau de bord global vs vision consolidée), FR34 contient une duplication de description.

- Testabilité / Vérifiabilité — 3/5
  - Points positifs: présence des pré/postconditions et cas alternatifs utiles aux tests (ex. FR27 conflits de synchro).
  - À compléter: pas de critères d’acceptation mesurables (SLA notifs FR5, taux d’exactitude ETA FR25, règles anti-doublons FR3). Voir propositions de critères ci-dessous.

- Cohérence interne et absence de contradictions — 5/5
  - Aucun conflit détecté. Notamment FR13 (suggestions, pas de commandes auto) cohérent avec l’attente de Pierre; FR11 et FR27 alignés pour le mode offline; FR16/FR32 redondants mais pas contradictoires.

- Non-redondance (doublons, chevauchements) — 4/5
  - Légers recouvrements: FR16 vs FR32 (tableau de bord global vs vision consolidée multi-ateliers), FR24 vs FR33 (exploitation des avis vs partage réseaux sociaux).
  - Un doublon éditorial dans FR34 (description répétée).

- Traçabilité (identifiants, lien aux sources) — 3/5
  - Points positifs: identifiants FR1..FR36; structure stable.
  - À ajouter: liens explicites vers extraits d’interviews A (citations/ID) et un “Rationale/Why” par FR.

- Priorisation et justification — 3/5
  - Points positifs: priorités renseignées pour la majorité des FR (souvent pertinentes: ex. stocks en critique/haute).
  - À corriger: FR35 et FR36 sans niveau de priorité; certaines priorités pourraient être revalidées (ex. FR20–FR22 en basse, cohérent; FR34 en moyenne, acceptable vu l’intérêt modéré).

- Faisabilité et contraintes (techniques/organisationnelles) — 4/5
  - Bon niveau de contraintes: offline (FR27), sécurité paiements (FR29), RGPD (FR36), seuils (FR12), audit (FR11).
  - À préciser: dépendances externes (API carto pour FR25/FR26), disponibilité réelle des données de trafic, intégrations TPE mobiles.

- Conformité au format et terminologie — 4/5
  - Format globalement conforme. À normaliser: retirer noms/personas des acteurs, corriger FR34 (duplicat), compléter champs manquants (priorité FR35/36), uniformiser “Technicien/Mécanicien”.

Note d’homogénéité globale — 4/5
- Style et structure réguliers, quelques exceptions (priorité manquante, duplicat de FR34, recouvrements FR16/FR32 et FR24/FR33).

Principaux points d’amélioration (priorisés)
1) Ajouter des critères d’acceptation mesurables sur les items critiques (planification, offline/synchro, GPS/ETA, stock, paiement).
2) Consolidation/clarification des redondances: fusionner FR16/FR32; préciser périmètre FR24 vs FR33.
3) Normaliser acteurs et champs: supprimer personas, compléter priorités (FR35/FR36), corriger la duplication FR34.
4) Renforcer traçabilité: rattacher chaque FR à 1–2 citations A (ID + courte citation).
5) Ajouter des contraintes de performance/SLA clés (notifications, calculs d’itinéraires, synchro offline).

Exemples de critères d’acceptation (propositions)
- FR1 Planifier un rendez-vous
  - Étant donné un technicien T et un créneau C déjà réservé pour T, quand un utilisateur tente de réserver C pour T, alors la réservation est refusée et des alternatives < 3 minutes autour sont proposées.
  - 100% des conflits de double réservation sont bloqués.
- FR3 Centraliser prises multi-canal
  - Détection de doublons si mêmes client, vélo et fenêtre temporelle ±1h; prompt de fusion manuel.
  - 95% des RDV web sont confirmés automatiquement sous 60 s.
- FR5 Notifications
  - 99% des notifications livrées en < 10 s quand l’appareil est en ligne; les notifications non livrées apparaissent à la reconnexion (< 5 s).
- FR11 Décrémentation stock
  - Chaque pièce utilisée crée un mouvement horodaté (utilisateur, intervention, atelier).
  - En cas de mode offline, la décrémentation intervient en < 10 s après reconnexion, avec journal de synchro.
- FR12 Seuil critique
  - Envoi d’alerte unique à franchissement de seuil, puis rappel toutes les 24 h jusqu’à action; seuils configurables par référence.
- FR25 Optimisation GPS/ETA
  - ETA moyen avec une erreur absolue médiane ≤ ±5 minutes sur un échantillon de 100 tournées.
  - Recalcul de tournée en < 10 s à l’ajout d’une urgence.
- FR27 Offline
  - Les données essentielles (tâches, RDV du jour, fiches vélo, pièces estimées) restent consultables offline; 100% des modifications locales sont journalisées et synchronisées avec stratégie de résolution de conflit définie (priorité atelier par défaut).
- FR28 Paiement sur place
  - Support au minimum: lien de paiement, terminal mobile, ou QR code; génération de facture PDF signée; statut facture: payé/non payé/partiel.

2) Traçabilité et couverture vis-à-vis des entretiens (A)

Table de correspondance (extrait représentatif)

- FR1 Planifier RDV → “gestion des rendez-vous… éviter les chevauchements” (Marc). Lien direct.
- FR2 RDV domicile → “interventions à domicile… organiser les tournées” (Marc). Lien direct.
- FR3 Centraliser multi-canal → “majorité par téléphone… formulaire web basique… manque de centralisation” (Emma). Justifie un planning unique.
- FR4 Choix créneau client → “Le choix du créneau, c’est fondamental !” (Emma). Lien direct.
- FR5 Notifications → “une notification directe et visible…” (Thomas). Lien direct.
- FR6 Liste de tâches → “une liste de tâches quotidienne… un gain de temps” (Thomas). Lien direct.
- FR7 Infos pour préparer → “type de vélo, problème signalé, pièces nécessaires” (Thomas). Lien direct.
- FR8 Historique vélo → “On s’appuie sur fiches papier… pas l’idéal” (Thomas); “historique… mine d’or” (Lucie). Lien direct.
- FR9 Devis sur place → “faire le devis sur place” (Lucie). Lien direct.
- FR10 Pièces utilisées → “lier le stock aux interventions (décrément auto)” (Pierre) et facturation (Lucie). Lien nécessaire à la traçabilité.
- FR11 Décrément stock → “si le stock pouvait se décrémenter automatiquement…” (Pierre). Lien direct.
- FR12 Alerte seuil → “une alerte automatique… sous seuil critique” (Pierre). Lien direct.
- FR13 Suggestions commande → “des suggestions de commandes automatiques… je valide” (Pierre). Lien direct.
- FR14 Catalogue étendu → “1500 à 2000 références” (Pierre). Lien direct.
- FR15 Rapports stock → “rotation, articles les plus utilisés, fournisseurs, coûts” (Pierre). Lien direct.
- FR16 Dashboard global/par atelier → “il faut absolument les deux” (Marc). Lien direct.
- FR17 Taux d’occupation/remplissage → “taux d’occupation… répartition de la charge” (Marc). Lien direct.
- FR18 Temps d’attente → “le temps d’attente moyen… super important” (Marc). Lien direct.
- FR19 Réinterventions + technicien → “suivre le nombre de retours… associé au technicien” (Marc). Lien direct.
- FR20 Enquête satisfaction auto → “envoyer une petite enquête… automatisée” (Marc). Lien direct.
- FR21 Avis et notes → “intégrer un système d’avis et de notation” (Sophie). Lien direct.
- FR22 Rapports comportement client → “services les plus demandés, fréquence des visites” (Sophie). Lien direct.
- FR23 Campagnes, promos, fidélité → “un très grand oui… campagnes emails… fidélité” (Sophie, Emma). Lien direct.
- FR24 Exploiter avis marketing → “intégration avec réseaux sociaux… vitrine digitale” (Sophie). Lien direct.
- FR25 GPS temps réel → “itinéraire le plus rapide en fonction du trafic… estimation du temps” (Lucie). Lien direct.
- FR26 Tournée optimisée → “organiser la tournée… enchaîner les rendez-vous” (Lucie). Lien direct.
- FR27 Accès offline → “absolument… zones blanches… synchronise” (Lucie). Lien direct.
- FR28 Facturation/encaissement sur place → “j’édite après la tournée… pas idéal”, “payer directement auprès du mécanicien mobile” (Lucie, Emma). Lien direct.
- FR29 Moyens de paiement → “idéalement… les trois !” (Emma). Lien direct.
- FR30 Transparence prix/devis → “forfaits… estimation détaillée avant de commencer” (Emma). Lien direct.
- FR31 Annulations/no-shows → “on n’a pas un chiffre exact… une app pour suivre ça” (Marc). Lien direct.
- FR32 Vision consolidée multi-ateliers → “Absolument !… vision consolidée… scalabilité” (Julie). Lien direct.
- FR33 Partage avis réseaux sociaux → “intégration avec les réseaux sociaux… must-have” (Sophie). Lien direct.
- FR34 API d’intégration → “si ces intégrations peuvent simplifier… pas le focus numéro un” (Julie). Lien indirect mais justifié.
- FR35 Inventaires hebdo facilités → “4 à 6 heures par semaine… besoin d’optimisation” (Pierre). Lien direct.
- FR36 Gérer comptes mécaniciens → pas mentionné explicitement dans A. Besoin plausible (gouvernance d’accès, congés), mais non tracé.

Indicateurs
- % des besoins B disposant d’au moins une preuve A: 35/36 ≈ 97%.
- Thèmes A majeurs couverts par B
  - Planification multi-canal, anti-chevauchement, choix créneau.
  - Interventions à domicile: tournées optimisées, GPS trafic, ETA.
  - Préparation réparation: type vélo, problème, pièces estimées, historique.
  - Liste de tâches, notifications.
  - Stocks: décrément auto, seuils, suggestions, catalogue, rapports, inventaires.
  - Satisfaction/qualité: enquêtes, avis, réinterventions, KPI d’occupation et attente.
  - Facturation et paiements (incl. sur place), transparence prix/devis.
  - Vision globale/par atelier, consolidation/scalabilité.
  - Marketing: campagnes/promo/fidélité; rapports comportement; social.
  - Offline.
- Thèmes A majeurs non couverts (voir section 3): suivi client de l’avancement réparation; validation/qualité d’adresse et consignes d’accès; gestion des commandes fournisseurs (PO) et réceptions; gestion des disponibilités/horaires techniciens; préparation “pick list” pour tournées; transferts de stock inter-ateliers; ETA/notifs client.

3) Anomalies de couverture

Besoins “en trop” (non justifiés par A)
- FR36 Gérer mécaniciens de l’application
  - Justification faible: non explicitement demandé en interview. Fonction standard nécessaire, mais à documenter avec un rationale (sécurité, continuité d’activité, replanification en cas d’absence).

Besoins manquants (thèmes A non couverts par B)
- Suivi client de l’avancement d’une réparation (image de marque, transparence)
  - Proposition FRx1: “Le système doit permettre au client de consulter le statut de sa réparation (réception, en diagnostic, en attente pièce, en cours, prête) et recevoir des notifications clés.”
  - Critères d’acceptation: mise à jour de statut horodatée; notification au changement; visibilité via portail/lien; temps de mise à jour < 60 s.
- Qualité/validation d’adresse et consignes d’accès pour domicile
  - Proposition FRx2: “Le système doit valider et géocoder l’adresse, et permettre d’ajouter des consignes d’accès (digicode, photos, étage), exploitables par la navigation.”
  - Critères: taux de géocodage ≥ 98%; champs dédiés; affichage carte; lien vers app GPS.
- Gestion des commandes fournisseurs (PO) et réceptions
  - Proposition FRx3: “Le système doit permettre de créer des bons de commande fournisseurs à partir des suggestions (FR13), les valider, suivre la livraison/réception, et incrémenter le stock à la réception.”
  - Critères: statut PO (brouillon, émis, partiellement reçu, clôturé); réception partielle; ajustement de coûts moyens pondérés.
- Gestion des disponibilités/horaires techniciens et capacités atelier
  - Proposition FRx4: “Le système doit gérer horaires, absences et capacités par technicien/atelier pour fiabiliser le taux d’occupation (FR17) et éviter les surcharges.”
  - Critères: plages horaires, congés, règles de capacité; blocage de prise de RDV hors dispo.
- Préparation “pick list” pièces avant tournée/atelier
  - Proposition FRx5: “Le système doit générer une liste de prélèvement (pick list) à partir des pièces estimées (FR7/FR9) par tournée ou par jour.”
  - Critères: consolidation par RDV; validation de prélèvement; alerte rupture; substitution proposée.
- Transferts de stock inter-ateliers
  - Proposition FRx6: “Le système doit permettre les transferts de stock entre ateliers avec traçabilité.”
  - Critères: demande de transfert, validation, expédition/réception; mise à jour de stock.
- ETA et notifications client avant arrivée technicien
  - Proposition FRx7: “Le système doit envoyer une fenêtre d’arrivée estimée (ETA) au client le jour J et notifier en cas de retard.”
  - Critères: ETA J-1 et H-1; recalcul en cas d’urgence; satisfaction mesurable (opt-in).

Doublons/incohérences entre besoins B
- FR16 vs FR32
  - Proposer de fusionner: “Tableaux de bord multisite” avec vues globales + site; inclure explicitement “scalabilité”.
- FR24 vs FR33
  - Clarifier: FR24 = exploitation interne marketing (sélection, approbation, préparation contenu), FR33 = publication/interop réseaux (connecteurs, conformité CGU).
- FR34 (description dupliquée)
  - Supprimer doublon de texte. Clarifier périmètre (lecture seule vs bidirectionnel).

4) Recommandations

Nettoyage et normalisation
- Nomenclature: garder uniquement rôles (Client, Technicien mobile, Responsable des stocks…), retirer les noms/personas dans “Acteurs”.
- Gabarit recommandé par FR:
  - ID, Titre
  - En tant que [Rôle], je veux [Capacité], afin de [Bénéfice].
  - Portée / Hors portée
  - Règles métier
  - Préconditions / Postconditions
  - Critères d’acceptation (Given/When/Then ou check-list mesurable)
  - Données et événements (horodatages, audit)
  - Priorité (MoSCoW) + Rationale (citation A)
  - Traçabilité: Référence(s) A (interview, citation courte)
  - Contraintes/NFR (SLA, sécurité, offline, intégrations)

Améliorer la traçabilité
- Ajouter pour chaque FR 1–2 citations A avec identifiant d’interview et horodatage si disponible (ex. A-Marc-Planif-01: “éviter les chevauchements”).
- Maintenir une matrice de traçabilité A↔B↔Tests (CSV ou outil ALM).

Priorités d’action (top 5)
1) Ajouter critères d’acceptation et contraintes de performance pour FR critiques (FR1, FR3, FR5, FR11–12, FR25–27, FR28–30).
2) Couvrir les besoins manquants à forte valeur: FRx1 (suivi client), FRx2 (adresses), FRx3 (PO fournisseurs), FRx4 (disponibilités).
3) Consolider FR16/FR32 et clarifier FR24/FR33; corriger FR34.
4) Normaliser acteurs, compléter les priorités (FR35/FR36), uniformiser terminologie (Technicien vs Mécanicien).
5) Mettre en place la matrice de traçabilité A↔B et lier chaque FR à au moins une preuve A.

5) Synthèse

- Score qualité global des besoins B: 4/5
- Score d’homogénéité: 4/5
- Taux de couverture (B couverts par A): 97% (35/36 FR ont au moins une preuve)
- Top 3 risques si non corrigé
  1) Insuffisance de testabilité: sans critères mesurables, risque de dérives, rework et non-conformités (notifications, ETA, synchro offline).
  2) Lacunes fonctionnelles côté client et opérations: absence de suivi d’avancement, validation d’adresse et PO fournisseurs nuira à la satisfaction et à l’efficacité promise.
  3) Données et KPI biaisés: sans gestion robuste des disponibilités/absences et des statuts RDV, les indicateurs (taux d’occupation, temps d’attente, annulations) seront peu fiables.

Cette évaluation tient compte de la concision attendue à ce stade et propose des compléments concrets sans pénaliser le format actuel.