# 8. Modules et échanges

Étude, sans code.

## Dépendances autorisées
```
noyau  <── cabinet  <── dentaire, orthophonie, psychologie, veterinaire
noyau  <── pharmacie, labo, sejours
veterinaire ── événements ──> pharmacie
```
- Un module utilise le noyau par son interface publique, et aucun autre module.
- Exception proposée : une extension métier utilise l'interface publique du Cabinet.
- Le vétérinaire sans licence Pharmacie n'a ni stock ni vente de produits.

## Ce qu'un module déclare
Identifiant, dépendances, permissions, écrans et menus, types de documents, onglets du dossier patient, événements émis et reçus, migrations, textes (FR / AR, puis EN). Le noyau assemble selon la licence, sans connaître les modules par leur nom.

## Schémas
| Schéma | Contenu principal |
|---|---|
| `noyau` | voir [6](06-modele-noyau.md) |
| `cabinet` | agenda, consultations, ordonnances, plans, prescriptions de séances |
| `dentaire` | `dent_etat`, `acte_dent`, `travail_prothese` |
| `orthophonie` | `bilan`, `objectif`, `releve`, `exercice` |
| `psychologie` | `note_privee` (chiffrée), `bilan` |
| `veterinaire` | `animal`, `espece`, `vaccination`, `pesee` |
| `pharmacie` | `produit`, `lot`, `mouvement_stock`, `vente`, `fournisseur`, `inventaire` |
| `labo` | `demande`, `prelevement`, `analyse`, `resultat`, `validation` |
| `sejours` | `admission`, `lit`, `soin`, `sortie` |

## Contrat des événements
Enveloppe : `id`, `type`, `version`, `emis_le`, `module`, `site_id`, contenu.

| Type | Contenu minimal | Sans destinataire |
|---|---|---|
| `ordonnance.emise.v1` | patient, prescripteur, date, lignes en clair | Ordonnance imprimée |
| `analyse.demandee.v1` | patient, demandeur, analyses en clair | Bon imprimé |
| `resultat.valide.v1` | demande, patient, référence du compte rendu | PDF |
| `prestation.a_facturer.v1` | patient, référence, libellé facturable, montant | Caisse toujours présente |

- Le contenu se suffit à lui-même : le destinataire ne va pas lire la base de l'émetteur.
- Une correction est un nouvel événement (`ordonnance.annulee.v1`), jamais une modification.
- Une version nouvelle d'un type n'enlève pas l'ancienne tant qu'un destinataire la lit.
