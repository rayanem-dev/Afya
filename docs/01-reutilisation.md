# 1. Ce qui est réutilisable

Lu : documentation de Jana (v0.9.10) et ses fichiers licence, chiffrement, sauvegarde, réseau, audit ; `lib` (CLAUDE.md, `sauvegardes`, `multisite`, `comptespreme`) ; contrats de la console JawlaDev. Tout le code n'a pas été relu et les tests de ces dépôts n'ont pas été lancés.

## Ce que Jana n'a pas
| Attendu par le cahier des charges | Constat |
|---|---|
| Passerelle / accès distant | **N'existe pas.** `jana.jawladev.com` gère licences, mises à jour et sauvegardes. |
| Détection « installation en ligne » | Seulement une vérification de licence quotidienne (date de dernière vue). La « détection » de `lib/multisite` concerne le code entreprise. |
| Accès mobile à distance | Version mobile reportée. Sur le réseau local : postes en navigateur, page de prix, comptage d'inventaire depuis un téléphone (non vérifié ici). |

La passerelle est donc à construire entièrement. Si elle existe dans un autre dépôt, merci de l'indiquer.

## Réutilisable
| Élément (Jana) | Usage dans Afya | Effort |
|---|---|---|
| `core/licence.js` : jeton Ed25519, horloge reculée | Base de la licence ; ajouter la liste des modules | Faible |
| `server/certificat.js`, `epingle.js` : certificat local et empreinte épinglée | HTTPS local, application téléphone | Faible |
| `server/decouverte.js` : découverte du PC sur le réseau | Postes secondaires | Faible |
| `server/serveur.js` : sessions, limite d'essais, postes connectés | Principes (à réécrire en TypeScript) | Moyen |
| `core/audit.js` : journal des actes sensibles | Principe ; ajouter les **lectures** et l'interdiction d'effacer au niveau de la base | Moyen |
| `core/profils.js` : profils et droits vérifiés dans le noyau | Principe | Moyen |
| `core/import.js`, `csv.js` : import CSV / Excel avec simulation | Import des patients | Moyen |
| `src/i18n.ts` : FR / AR, droite à gauche | Même méthode, plus l'anglais | Faible |
| Signature des mises à jour | Mises à jour d'Afya | Faible |
| Envoi de fichiers en multipart, en-tête `Authorization` (`docs/SERVICE.md`) | Pièges déjà connus de l'hébergement | — |

| Élément (`lib`) | Usage | Remarque |
|---|---|---|
| `sauvegardes` | Règles : manifeste, empreintes, rotation 7 jours + 12 mois, sauvegarde avant restauration, confirmation en retapant le nom | Code PHP avec clé **côté serveur** : ne convient pas tel quel |
| `comptespreme` | Idées pour la console éditeur (clients, licences, essais) | Plus tard |
| `basdepage` | Pied de page, langue, thème | À brancher tel quel ; sa comparaison de version suppose Internet |
| `boutoninstaller` | « Installer l'application » | Utile seulement si le téléphone passe par une PWA |
| `kitentreprise`, règle « kitcom » | Kit commercial | Après la phase 1 |

## Écarts à trancher

### Base de données
| | SQLite (Jana) | PostgreSQL (proposé) |
|---|---|---|
| Installation | Un fichier, rien à administrer | Un service de plus |
| Schéma par module, droits par rôle | Non (préfixes de tables, contrôle par le code) | Oui, imposés par la base |
| Plusieurs postes et téléphones qui écrivent | Un seul écrivain à la fois | Confortable |
| Chiffrement de la base | SQLCipher (module natif) | Pas de chiffrement intégré : disque chiffré |

**Avis : PostgreSQL.** Il fait respecter la règle « un module ne touche pas aux tables d'un autre ».

### Installation chez le client
| | Docker | Installateur Windows (comme Jana) |
|---|---|---|
| Sur un PC de cabinet | WSL2 et virtualisation requis, plus lourd ; licence Docker Desktop à vérifier | Un `.exe`, services Windows |
| Sur un mini-serveur Linux | Très bon | Sans objet |

**Avis : un installateur Windows** qui embarque Node et PostgreSQL ; Docker pour le développement, les tests et un éventuel serveur Linux. C'est un écart avec votre proposition.

### Licence
Jana exige une vérification en ligne quotidienne (lecture seule après 7 jours). Votre cahier demande une licence vérifiable hors ligne. **Avis : hors ligne, sans vérification obligatoire** ; contrepartie : une révocation ne s'applique qu'à la connexion suivante, ou jamais si le PC reste hors ligne.

### Sauvegarde Internet
Jana : la clé est fournie par le service, l'administration peut la relire, et une seule copie est gardée. Cela **contredit** vos exigences (le serveur ne peut pas lire, plusieurs versions). **Avis : ne pas reprendre ce mécanisme.** À vérifier aussi pour vos clients Jana : leurs notices ne doivent pas laisser croire que vous ne pouvez pas lire ces copies.
