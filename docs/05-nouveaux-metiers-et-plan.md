# 5. Nouveaux métiers, idées et plan

Proposition à valider. **nexovya.online n'a pas encore été lu** (accès réseau bloqué) : aucune idée ci-dessous n'en vient, hormis le parcours « Essayer gratuitement » noté dans la vitrine JawlaDev.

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

## Idées à ajouter (absentes de votre cahier)
| Groupe | Idée | Quand |
|---|---|---|
| Accueil | Salle d'attente en direct entre secrétaire et praticien | 1a |
| Caisse | Devis accepté puis facturé | 1a |
| Saisie | Modèles de comptes rendus par métier | 1a, puis par métier |
| Vente | Mode démonstration avec données fictives ; un seul bouton « Essayer gratuitement » | Avant la 1re vente |
| Patient | Prise de rendez-vous en ligne | Option : un serveur garderait des données, à étudier |
| Saisie | Dictée vocale | Option : seulement si le traitement reste sur le PC |
| Imagerie | Visionneuse DICOM | Avec la radiologie |

Vues dans des résumés de recherche sur d'autres éditeurs (non vérifié) : salle d'attente, rendez-vous en ligne, dictée vocale, DICOM.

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
