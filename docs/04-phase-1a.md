# 4. Phase 1a : noyau et Cabinet en local

Préalable : visite du pilote et réponses aux questions 1 à 5. Si le pilote est pharmacien, les étapes 8 à 10 sont remplacées par la Pharmacie.

| # | Étape | Terminé quand |
|---|---|---|
| 0 | Essai technique : HTTPS local, caméra d'un téléphone, PostgreSQL embarqué sous Windows | Résultats écrits, choix confirmés |
| 1 | Squelette : dépôt, schémas, rôles de base, tests automatiques | Un accès d'un module à un autre fait échouer les tests |
| 2 | Comptes, rôles, sessions, journal ; FR / EN / AR dès ce premier écran | Droits testés par rôle ; journal impossible à modifier |
| 3 | Licence et activation des modules | Signature, expiration, horloge reculée testées hors ligne |
| 4 | Établissement, sites, patients, alertes, consentements | Recherche FR / EN / AR ; alerte en rouge ; consentement daté |
| 5 | Événements | Panne simulée : rien de perdu ni traité deux fois |
| 6 | Caisse : factures, encaissements, échéances, reste à payer | Correction par nouvelle ligne avec motif ; caisse sans accès médical |
| 7 | Documents et impression : en-têtes, A4 / A5, pré-imprimé, PDF | Essai papier FR, EN et AR |
| 8 | Agenda : rendez-vous, récurrence, liste d'attente | Séances créées seules ; créneau libéré proposé |
| 9 | Dossier, consultations, plan de traitement, prescriptions de séances | Alerte avant la dernière séance |
| 10 | Ordonnances et autres documents, types, reprise, historique | Parcours complet d'un patient fictif |
| 11 | Droits du patient et contrôle : correction, blocage, suppression, registre, export | Suppression testée sans casser la caisse |
| 12 | Sauvegarde locale chiffrée et restauration | Restauration réussie sur un second PC vierge |
| 13 | Appairage et accès mobile local (si confirmé en 1a) | Appareil révoqué = accès refusé |
| 14 | Import Excel des patients (si confirmé en 1a) | Simulation puis import, erreurs listées |
| 15 | Installateur Windows et essai chez le pilote | Installation sur PC vierge, sans Internet |

En parallèle, avant toute donnée réelle : brouillons des documents juridiques (sous-traitance, notice et consentement, aide-mémoire ANPDP) puis relecture par un juriste. Le consentement pour l'accès distant et la sauvegarde en ligne vient avec la 1b.
