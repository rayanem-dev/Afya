# Projet Afiya : suite de logiciels médicaux

## 1. Comment travailler avec moi
- Réponds en français.
- Ne code rien avant que j'aie validé ton plan.
- Commence par étudier l'existant : ma suite JawlaDev, en particulier Jana (architecture, passerelle, détection en ligne, accès mobile, sauvegarde, licences), et mon dépôt `lib` (modules `lib-xxx`). Demande-moi l'accès aux dépôts qui te manquent.
- Réutilise ce qui existe. Si Jana fait autrement que les choix ci-dessous, compare les deux, donne ton avis et demande-moi avant de trancher.
- Ne modifie pas mes autres projets (dont `sijil`). Afiya a son propre dépôt privé. Ne publie et ne déploie rien sans mon accord.
- N'utilise que des données fictives.
- Signale ce que tu ne sais pas. N'invente aucune règle légale ou médicale.

## 2. Produit et offres
Un seul code, un seul installateur. La licence active les modules. Ajouter un module ne demande ni réinstallation ni reprise des données.

| Offre | Modules (noyau toujours inclus) |
| --- | --- |
| Cabinet seul | Cabinet |
| Pharmacie seule | Pharmacie |
| Labo seul | Labo |
| Pharmacie et son labo | Pharmacie, Labo |
| Mini-clinique | Cabinet, Labo, Pharmacie, Séjours |

## 3. Noyau et modules
- **Noyau :** établissement et sites multiples, utilisateurs et rôles, patients, caisse et factures, documents et impression, journal des accès, sauvegarde et restauration, licences, import des anciennes données (Excel ou autre logiciel), français et arabe (droite à gauche), extensions externes (automates, SMS, assurances).
- **Cabinet :** rendez-vous, consultations, ordonnances, dossier patient.
- **Pharmacie :** médicaments, lots, péremptions, stock, ventes, fournisseurs.
- **Labo :** demandes d'analyses, prélèvements, résultats, validation, comptes rendus.
- **Séjours :** admissions, lits, soins, sorties.

## 4. Règles d'indépendance
1. Un module ne lit et n'écrit jamais dans les tables d'un autre module.
2. Les modules communiquent par des événements enregistrés en base, traités même après une panne.
3. Si le destinataire est absent : PDF ou papier, et saisie manuelle possible.
4. Identifiants universels (UUID), pour fusionner deux installations plus tard.
5. Droits par rôle : la caisse voit les montants, pas les résultats.
6. Chaque module est testé seul, puis avec les autres.

| Événement | De | Vers | Sans le destinataire |
| --- | --- | --- | --- |
| Ordonnance émise | Cabinet | Pharmacie | Ordonnance imprimée |
| Analyse demandée | Cabinet | Labo | Bon d'analyse imprimé |
| Résultat validé | Labo | Cabinet | Compte rendu PDF |
| Prestation à facturer | Tout module | Caisse | Caisse toujours présente |

## 5. Architecture
- Le logiciel et la base sont sur le PC (ou petit serveur) du client. Tout fonctionne sans Internet.
- Les autres postes et les téléphones y accèdent par le Wi-Fi local.
- Proposition à confronter à Jana : application web en TypeScript, PostgreSQL avec un schéma par module, Docker, un dépôt organisé en `noyau/`, `modules/{cabinet,pharmacie,labo,sejours}/`, `app/`.

### Passerelle en ligne
- Chaque installation se signale au serveur, qui sait si elle est en ligne.
- Le téléphone, hors de l'établissement, accède aux données du PC à travers la passerelle.
- Le PC initie la connexion sortante : aucun port à ouvrir chez le client.
- La passerelle relaie sans stocker ni pouvoir lire : chiffrement de bout en bout entre le téléphone et le PC.
- Accès distant désactivé par défaut, activé par le client. Appareils appairés et révocables, authentification forte, accès journalisés.
- Si le PC est éteint, le téléphone l'indique clairement.

### Sauvegarde sur le serveur
- Le serveur gère les sauvegardes des clients, comme dans la suite JawlaDev.
- Sauvegarde automatique, chiffrée sur le PC **avant** l'envoi. La clé reste chez le client ; le serveur et moi ne pouvons pas lire.
- Clé de secours à imprimer par le client. Sans elle ni la clé principale, la sauvegarde est irrécupérable : le dire clairement à l'installation.
- Copie locale en plus, sur un second support.
- Plusieurs versions conservées, restauration testée, alerte si une sauvegarde échoue.
- Serveur (passerelle et sauvegardes) hébergé en Algérie.

### Licences
Fichier signé listant les modules, vérifiable hors ligne. Après expiration, les données restent consultables et exportables.

## 6. Documents et impression
- Saisie sur PC : ordonnance, certificat médical, arrêt de travail, lettre d'orientation, bon d'analyse, compte rendu, facture, reçu.
- En-tête par médecin ou clinique : nom, spécialité, adresse, téléphone, numéro d'ordre, logo.
- A4 ou A5, papier vierge ou pré-imprimé (seul le texte est placé).
- Recherche automatique des médicaments, ordonnances types, reprise de la dernière ordonnance, historique et réimpression.
- Fenêtre d'impression du navigateur par défaut ; impression directe par réglage du poste ou service local.

## 7. Usage sur téléphone
- **Pharmacie :** inventaire par scan, réception des livraisons, péremptions, recherche produit et prix.
- **Cabinet :** agenda, dossier patient, photo de documents joints.
- **Labo :** scan des tubes, suivi du prélèvement, alerte de résultat à valider.
- **Mini-clinique :** soins au lit, scan du bracelet.
- **Responsable :** recettes du jour, ruptures, péremptions.
- Inventaire aveugle : scan et quantité, sans voir le stock attendu ; l'écart n'est montré qu'au pharmacien ; plusieurs téléphones en même temps ; aucune correction sans sa validation.
- Appairage du téléphone par QR code et code à 6 chiffres, révocable.
- La caméra dans le navigateur exige HTTPS, y compris en local. Une coupure ne doit pas perdre les lignes scannées.
- À vérifier : les codes des boîtes vendues en Algérie contiennent-ils lot et péremption ? Sinon, saisie à la réception.

## 8. Sécurité, loi et contrôle
Cadre : loi 18-07 modifiée par la loi 25-11 ; les données de santé sont sensibles ; autorité : ANPDP. Les obligations exactes seront validées par un juriste.

L'application doit fournir facilement :
- un compte et un mot de passe par utilisateur, des rôles, une base chiffrée ;
- le journal des accès et des opérations, et le registre des traitements ;
- la preuve des consentements des patients ;
- la correction, le blocage et la suppression d'une donnée ;
- la liste des données collectées et leur but ;
- l'export pour un contrôle (l'ANPDP peut examiner les locaux, bases, logiciels et serveurs, et le secret professionnel ne lui est pas opposable) ;
- une procédure en cas de fuite de données.

Mon accès aux données d'un client n'est possible que s'il l'autorise, et chaque accès est tracé.

Documents à préparer (brouillons à faire relire par un juriste, à partir des modèles de l'ANPDP quand ils existent) :
- contrat de sous-traitance entre moi et le client, avec clause de responsabilité ;
- notice d'information et consentement entre le client et son patient ;
- aide-mémoire pour la déclaration ou l'autorisation du client auprès de l'ANPDP ;
- consentement du client pour l'accès distant et la sauvegarde en ligne.

## 9. Carte Chifa et tiers payant
À prévoir dans la conception. Ne rien supposer : je vérifierai auprès d'un pharmacien et de la CNAS ce qu'un nouveau logiciel a le droit de faire.

## 10. Fonctionnalités à intégrer
Idées tirées de logiciels vendus en Algérie. Conçois-les à notre façon, sans copier leurs écrans ni leurs textes.

**Noyau**
- Aucun mouvement (caisse, stock) n'est effacé : on corrige par une nouvelle ligne, avec auteur et motif. Cela ne remplace pas le droit du patient à la correction ou à la suppression de ses données (section 8). (phase 1a)
- Échéances de paiement et reste à payer par patient. (phase 1a)
- Demande d'assistance numérotée, avec capture d'écran choisie par le client, sans donnée patient. (phase 1b)

**Cabinet (phase 1a)**
- Rendez-vous récurrents : saisis une fois, les séances se créent seules.
- Alerte avant la fin d'une prescription de séances.
- Liste d'attente : un créneau libéré est proposé au suivant.
- Allergies et alertes affichées en rouge avant le soin.
- Plan de traitement.

**Pharmacie (phase 2)**
- Le lot qui périme le premier sort le premier ; un lot périmé ne se vend pas.
- Inventaire : double comptage, recomptage obligatoire en cas d'écart, procès-verbal ; un inventaire clos ne se modifie plus.

**Rappels de rendez-vous (phase 4)**
- Le logiciel prépare le message et le cabinet l'envoie d'un clic. Pas d'envoi automatique par un numéro WhatsApp relié hors des outils officiels (risque de blocage).
- Accord du patient enregistré, désinscription possible, aucune information médicale dans le message.

## 11. Extensions prévues (à ne pas coder maintenant)
- **Métiers :** dentaire, radiologie et imagerie, spécialités (gynécologie, ophtalmologie, kinésithérapie), parapharmacie et matériel médical, grossiste ou dépôt, ambulances et soins à domicile.
- **Options :** rappels SMS, portail ou appli patient, écran de file d'attente, codes-barres et étiquettes, automates d'analyses, statistiques, RH et gardes, comptabilité.

## 12. Ordre de construction
1. **Avant de coder :** visite chez mon professionnel pilote.
2. **Phase 1a :** noyau et Cabinet en local, avec sauvegarde locale et impression.
3. **Phase 1b :** passerelle, accès mobile à distance, sauvegarde en ligne.
4. **Phase 2 :** Labo et Pharmacie, codes-barres, échanges entre modules.
5. **Phase 3 :** Séjours (mini-clinique).
6. **Phase 4 :** options.
7. **Phase 5 :** autres métiers.

La sécurité de la section 8 s'applique dès la phase 1a. Si mon pilote est un pharmacien, la Pharmacie remplace le Cabinet en phase 1.

## 13. Client pilote
J'ai un professionnel prêt à essayer. Sa spécialité reste à préciser : demande-la-moi.

Visite : observer avant de montrer. Questions : la plus grosse perte de temps ; le parcours complet d'un patient ; le logiciel actuel et ses défauts ; ce qui s'écrit à la main ; volume et nombre de postes ; coupures de courant ou d'Internet ; le problème à régler en premier ; le prix et le mode de paiement (licence unique ou abonnement). Rapporter des documents vierges, aucune donnée de patient.

## 14. Questions encore ouvertes
- Métier du pilote ?
- Une pharmacie et un labo de propriétaires différents échangent-ils entre eux ?
- Licence unique ou abonnement ?

## 15. Ta première tâche
1. Étudie Jana et `lib`, puis dis-moi ce qui est réutilisable.
2. Propose l'architecture détaillée (schéma, tables du noyau et du Cabinet, passerelle, sauvegarde).
3. Liste les risques et tes questions.
4. Propose le découpage de la phase 1a en petites étapes testables.
5. Attends ma validation.
