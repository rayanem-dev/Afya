# 6. Modèle de données du noyau

Étude, sans code. Suppose PostgreSQL (non encore validé) ; le modèle reste valable sur une autre base, sauf les droits par schéma.

## Conventions
- `id` : UUID v7 (triable par date), créé par le serveur, ou par le téléphone pour une saisie hors coupure.
- Sur chaque table : `cree_le` (UTC), `cree_par`, `modifie_le`, `modifie_par`, `version` (refuse d'écraser la saisie d'un autre poste).
- `site_id` sur tout ce qui se passe dans un lieu. Le patient appartient à l'établissement, pas au site.
- Montants : entiers en centimes. Dates sans heure : type date (affichage à l'heure d'Alger).
- Pas de suppression physique, sauf demande de patient traitée.

## Personnes et patients
| Table | Champs principaux | Notes |
|---|---|---|
| `personne` | nom et prénom (latin), nom et prénom (arabe), date de naissance, sexe, téléphone, adresse | Toute personne physique : patient, parent, propriétaire |
| `patient` | `personne_id` (vide pour un animal), type (humain, animal), nom d'usage, numéro de dossier | L'identité d'un animal vit dans `patient` et le module vétérinaire |
| `responsable` | `patient_id`, `personne_id`, lien (parent, tuteur, propriétaire), payeur oui / non | Patient distinct du payeur |
| `patient_alerte` | type, libellé, gravité, active | Saisie par un soignant, jamais effacée : désactivée |
| `fusion_patient` | ancien, nouveau, auteur, motif | Doublons ; réversible |

Recherche : un champ normalisé (sans accents, variantes arabes unifiées) et le téléphone.

## Accès
| Table | Contenu |
|---|---|
| `utilisateur` | identifiant, mot de passe haché, `personne_id`, actif, langue |
| `role`, `role_permission`, `utilisateur_role` | rôles par site |
| `appareil` | clé publique, nom, utilisateur, appairé le, révoqué le |
| `session` | utilisateur, appareil, début, fin |

Permissions nommées `module.objet.action` (ex. `caisse.facture.corriger`), vérifiées côté serveur.

| Rôle de départ | Identité | Dossier médical | Notes privées | Caisse | Réglages |
|---|---|---|---|---|---|
| Praticien | oui | oui | les siennes | selon réglage | non |
| Secrétaire | oui | non | non | oui | non |
| Caissier | nom et dossier | non | non | oui | non |
| Administrateur | oui | non par défaut | non | oui | oui |

Cette matrice est une proposition à valider par le pilote et le juriste. L'administrateur technique d'un PC peut toujours atteindre la base : seules les notes chiffrées lui résistent.

## Caisse
| Table | Contenu |
|---|---|
| `prestation` | patient, module d'origine, référence d'origine, libellé interne, libellé facturable, montant, état |
| `devis`, `devis_ligne` | proposé, accepté, refusé |
| `facture`, `facture_ligne` | numéro continu par site et année, payeur, état ; figée après émission |
| `avoir` | annule ou corrige une facture émise |
| `mouvement_caisse` | encaissement ou remboursement, mode, facture, `corrige_id`, motif ; ajout seulement |
| `echeance` | facture, date, montant |
| `session_caisse` | ouverture, clôture, attendu, compté, écart |
| `repartition` | ligne de facture, payeur (patient ou organisme), montant : réservé au tiers payant |

Le reste à payer est **calculé**, jamais saisi. Les mentions, la TVA et le timbre applicables aux actes sont à confirmer avec un comptable.

## Documents
`modele_document` (type, langue, format A4 / A5, vierge ou pré-imprimé, positions), `entete_document` (par praticien), `document` (type, patient, auteur, contenu figé, rendu, signé le, remplace). Un document signé ne se modifie pas : on en crée un qui le remplace.

## Contrôle
`journal` (qui, quand, appareil, action, objet, patient, résultat, empreinte précédente), `consentement` (personne, finalité, texte et version, donné ou retiré le, preuve), `demande_patient`, `traitement`, `donnee_collectee`.

Le journal note les consultations de dossier. Il ne contient aucun contenu médical.
