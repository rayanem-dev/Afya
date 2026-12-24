# 5. Nouveaux métiers, idées et plan

Proposition à valider. Sources : votre cahier des charges et le catalogue public de nexovya.online, lu le 24/12/2026. Ce sont les annonces du vendeur, non essayées. Idées à concevoir à notre façon, sans reprendre ses écrans ni ses textes.

## Les quatre métiers
Des **extensions** du Cabinet : elles réutilisent agenda, dossier, documents et caisse, et ajoutent leurs propres tables. Elles passent par l'interface publique du Cabinet, jamais par ses tables. C'est un ajout à vos règles d'indépendance, à valider.

| Métier | En plus du Cabinet |
|---|---|
| Orthophoniste | Bilans, objectifs, suivi des séances, exercices à imprimer |
| Psychologue | Notes de séance privées (ni secrétaire ni responsable), chiffrées |
| Dentiste | Schéma dentaire, devis, actes par dent, paiement en plusieurs fois, suivi des prothèses, photos avant / après |
| Vétérinaire | Animal et propriétaire, espèce, poids, carnet de vaccination et rappels, vente de produits (demande le stock) |

Ces listes sont des hypothèses, à confirmer avec un professionnel de chaque métier.

## À prévoir dans le noyau dès la 1a
1. **Patient distinct du payeur / responsable** : enfant et parent, animal et propriétaire.
2. **Notes confidentielles** visibles du seul praticien. Leur sort en cas d'absence du praticien et lors d'un contrôle est à voir avec le juriste.
3. **Fiches configurables** par métier, sans modifier le noyau.
4. **Devis** dans la caisse.

## Idées à ajouter
Ce que votre cahier prévoit déjà (liste d'attente, récurrence, alerte de fin de prescription, allergies en rouge, inventaire aveugle, téléphone par code à 6 chiffres) n'est pas répété.

| Groupe | Idée | Quand |
|---|---|---|
| Accueil | Salle d'attente du jour, partagée secrétaire et praticien | 1a |
| Accueil | Liste des rendez-vous de demain à appeler | 1a |
| Agenda | Régénérer des séances sans toucher à celles déplacées à la main ; séances de groupe | 1a |
| Caisse | Devis, puis facture ; écran des restes à encaisser ; montant en lettres | 1a |
| Caisse | Paiement au mois, à la séance ou à la journée | Avec les spécialités |
| Documents | Compte rendu signé non modifiable (on en refait un) ; attestation de soins | 1a |
| Documents | QR code de vérification sur les attestations | Plus tard |
| Pilotage | Statistiques mensuelles simples | 1a |
| Orthophonie | Courbe de progrès, exercices à la maison | Phase 2 |
| Centre pour enfants | Salles et groupes, formules d'accueil, grille d'évaluation propre au centre, journal des incidents | Phase 2, si demandé |
| Vétérinaire | Temps d'attente lait / viande sur l'ordonnance, registre des délivrances, certificats, élevages, vente en gros à clients agréés | Phase 4, règles à vérifier avec un vétérinaire |
| Vente | Mode démonstration avec données fictives ; une page par métier avec réponses aux objections | Avant la 1re vente |

Pour mémoire : Nexovya vend des logiciels séparés par métier, sans internet ni abonnement, entre 9 000 et 46 000 DA (dentaire 25 000, orthophonie 24 000, vétérinaire 28 000, psycho 12 000). Son « NexoPsy » vise un centre pour enfants, pas un cabinet de psychologue. Différences possibles pour Afya : un seul socle avec modules, arabe et français, comptes et journal, accès à distance, sauvegarde chiffrée.

## Plan proposé
| Phase | Contenu |
|---|---|
| 0 | Visite du pilote, choix techniques, essai HTTPS et caméra |
| 1a | Noyau + Cabinet en local, avec les quatre points ci-dessus |
| 1b | Passerelle, accès mobile, sauvegarde en ligne |
| 2 | Orthophonie, psychologie, dentaire |
| 3 | Pharmacie et Labo |
| 4 | Vétérinaire (s'appuie sur le stock) |
| 5 | Séjours |
| 6 | Options et autres métiers |

Changement par rapport à votre cahier : les métiers de cabinet passent **avant** Pharmacie et Labo, car ils réutilisent presque tout. Si le pilote est un dentiste, le dentaire rejoint la 1a ; s'il est pharmacien, la Pharmacie remplace le Cabinet.
