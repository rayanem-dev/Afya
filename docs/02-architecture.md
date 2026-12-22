# 2. Architecture proposée

## Vue d'ensemble
```
Chez le client (fonctionne sans Internet)
  Postes (navigateur) ──┐
  Téléphones ───────────┼── HTTPS Wi-Fi ──> PC : serveur Afya (Node/TypeScript)
                        │                        ├── PostgreSQL (un schéma par module)
                        │                        └── fichiers joints
                        │                        │ connexion sortante seulement (1b)
En Algérie (1b)         │                        v
  Téléphone dehors ─────┴──> Serveur Afya : relais chiffré + dépôt des sauvegardes chiffrées
```

## Code
```
noyau/                    règles communes
modules/cabinet|pharmacie|labo|sejours/
app/serveur, app/web      assemblage selon la licence
app/mobile                application téléphone (1b, ou fin de 1a)
serveur-en-ligne/         relais et sauvegardes (1b)
```
TypeScript partout, React + Vite pour les écrans (comme Jana), migrations SQL lisibles par schéma.

## Indépendance des modules
- Un rôle PostgreSQL par module : il n'a aucun droit sur les schémas des autres modules.
- Un module référence le noyau (ex. `patient_id`), jamais un autre module.
- Un contrôle automatique refuse tout import de code entre modules.
- **Tous les schémas sont créés à l'installation**, même sans licence : activer un module ne demande aucune reprise de données.
- Tests : noyau + chaque module seul, puis tous ensemble.

## Événements
`noyau.evenement` (id, type, version, contenu, émis le) écrit dans **la même transaction** que l'action ; `noyau.evenement_livraison` (événement, destinataire, état, essais, erreur). Au redémarrage, les livraisons en attente sont reprises ; un traitement rejoué ne fait rien deux fois. Destinataire absent : l'événement est conservé, le document s'imprime. À l'activation ultérieure d'un module, l'historique n'est **pas** rejoué (à confirmer).

## Tables du noyau
Colonnes communes : `id` UUID, `site_id`, `cree_le`, `cree_par`.

| Domaine | Tables |
|---|---|
| Établissement | `etablissement`, `site`, `parametre`, `entete_document` |
| Accès | `utilisateur`, `role`, `permission`, `utilisateur_role`, `session`, `appareil` |
| Patients | `patient` (identité), `patient_alerte` (allergies et alertes) |
| Loi et contrôle | `consentement`, `traitement` (registre), `donnee_collectee` (liste et finalité), `demande_patient` (correction, blocage, suppression), `journal` |
| Caisse | `prestation`, `facture`, `facture_ligne`, `mouvement_caisse`, `echeance`, `compteur` |
| Documents | `document`, `modele_document`, `piece_jointe` |
| Technique | `evenement`, `evenement_livraison`, `licence`, `sauvegarde`, `import_lot` |

- `patient_alerte` est dans le noyau pour que Pharmacie et Séjours voient les allergies sans lire le Cabinet.
- `mouvement_caisse` et `journal` : ajout seulement (la base refuse `UPDATE` et `DELETE`). Une correction est une nouvelle ligne avec `corrige_id`, auteur et motif. Le journal est chaîné par empreintes pour rendre une altération visible.
- **Suppression à la demande du patient** : on efface ou anonymise l'identité et le dossier ; les lignes comptables restent sans nom. Ce qui doit être conservé, et combien de temps, est à fixer par le juriste.
- La caisse voit les montants. Un libellé peut révéler un acte médical : la facture pourra afficher un libellé neutre.

## Tables du Cabinet (schéma `cabinet`)
| Domaine | Tables |
|---|---|
| Agenda | `praticien`, `rdv`, `serie_rdv`, `liste_attente` |
| Soins | `consultation`, `plan_traitement`, `plan_etape`, `prescription_seances` |
| Ordonnances | `ordonnance`, `ordonnance_ligne`, `ordonnance_type`, `ordonnance_type_ligne`, `medicament_saisie` |

Certificat, arrêt de travail, lettre d'orientation et bon d'analyse sont des `noyau.document` produits par le Cabinet. `medicament_saisie` alimente la recherche automatique ; **la source de la liste des médicaments reste à trouver**.

Réservé pour plus tard (Chifa, tiers payant) : une ligne de facture pourra être répartie entre patient et organisme. Aucune règle n'est supposée.

## HTTPS local et téléphone
La caméra et le mode hors coupure demandent un contexte sûr.

| Option | Avantage | Limite |
|---|---|---|
| A. Navigateur + certificat local | Rien à publier | Avertissements, installation manuelle du certificat sur chaque téléphone ; fastidieux sur iPhone |
| B. Un sous-domaine et un certificat public par client | Navigateur sans avertissement | Renouvellement et résolution du nom demandent Internet : mal adapté au « tout hors ligne » |
| C. **Application Android** qui épingle le certificat du PC (reçu par QR) | Marche hors ligne et par le relais, même code | Une application à distribuer ; iPhone demande un compte développeur Apple |

**Avis : navigateur pour les postes, option C pour les téléphones.** À confirmer selon les téléphones du pilote. Un essai technique est prévu avant de s'engager.

## Appairage
Le PC affiche un QR (adresse, empreinte du certificat, jeton à usage unique, expiration courte) et un code à 6 chiffres. Le téléphone crée sa clé ; le PC enregistre l'appareil, révocable à tout moment. L'utilisateur s'identifie ensuite avec son compte.

## Passerelle (1b)
- Désactivée par défaut ; activée par le client ; désactivable à tout moment.
- Le PC ouvre une connexion sortante permanente. Le serveur sait ainsi s'il est joignable ; sinon le téléphone affiche « PC éteint ou sans Internet » (le serveur ne peut pas distinguer les deux).
- Le relais transporte le TLS **du PC** sans le terminer : il voit qui se connecte, quand et combien, pas le contenu.
- Seuls les appareils appairés sont acceptés ; authentification forte (clé de l'appareil + mot de passe, second facteur à décider) ; accès journalisés sur le PC.
- Le téléphone n'exécute pas de code envoyé par le relais, sinon le chiffrement de bout en bout ne serait pas garanti.
- Coupure : les lignes scannées restent sur le téléphone, chacune avec son UUID, puis sont envoyées une seule fois.
- Il faut un serveur permanent (VPS) en Algérie : l'hébergement PHP mutualisé ne convient pas à un relais.
- Votre accès de support : autorisation du client, limitée dans le temps, journalisée.

## Sauvegarde
1. Copie cohérente de la base et des fichiers joints, avec manifeste et empreintes.
2. Contrôle : la copie est restaurée dans une base temporaire **avant** chiffrement.
3. Chiffrement sur le PC pour **deux clés publiques** (principale et secours), format `age`. Le PC sauvegarde sans détenir les clés secrètes.
4. Copie locale sur un second support, puis envoi au serveur (1b).
5. Rotation proposée : 7 quotidiennes + 12 mensuelles. Alerte en cas d'échec ou d'absence depuis 26 h.
6. Rappel périodique d'un essai réel de restauration (il demande la clé du client).

À l'installation, l'écran le dit clairement : **sans la clé principale ni la clé de secours, la sauvegarde est perdue** ; impression de la clé de secours et confirmation obligatoires.

## Base chiffrée et sécurité
- Disque chiffré (BitLocker ou LUKS) exigé à l'installation : protège contre le vol du PC éteint, pas contre un accès au PC allumé. Selon l'édition de Windows, à vérifier chez le pilote.
- Mots de passe hachés, un compte par personne, verrouillage après inactivité.
- Journal des **consultations** de dossiers et des opérations.
- Export pour contrôle : registre, liste des données, journal, consentements.
- Procédure de fuite de données : document à rédiger avec le juriste.

## Licence
Fichier signé Ed25519 : client, modules, sites, postes, dates, identifiant du PC. Vérifié hors ligne. Expirée : consultation, export, impression et **sauvegarde** restent possibles. Détection d'une horloge reculée.
