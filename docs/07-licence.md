# 7. Licence signée, vérifiée hors ligne

Étude, sans code. Part de `core/licence.js` de Jana (Ed25519).

## Contenu du fichier
`licence.afya` : charge JSON + signature Ed25519.

| Champ | Rôle |
|---|---|
| `format`, `id`, `serie` | version du format ; numéro croissant à chaque réémission |
| `cle_id` | quelle clé publique vérifie (permet d'en changer) |
| `client`, `installation_id` | à qui et pour quelle installation |
| `modules` | ex. `["cabinet","dentaire"]` |
| `sites`, `postes`, `appareils` | limites |
| `emise_le`, `expire_le` | `expire_le` vide = sans fin (licence unique) |
| `maj_jusqu_au` | droit aux mises à jour |

Le format couvre licence unique **et** abonnement : la décision commerciale peut attendre.

## Activation sans Internet
1. L'installation produit un code de demande (identifiant d'installation + empreinte du PC).
2. Vous le recevez (QR, message ou clé USB) et émettez le fichier.
3. Le client importe le fichier ; aucun accès réseau.

Changement de PC : nouveau fichier. La clé secrète reste hors de tout serveur public et de tout dépôt ; sa perte empêche d'émettre, son vol permet de fabriquer des licences.

## États
| État | Effet |
|---|---|
| Valide | Tout |
| Expire dans moins de 30 jours | Tout, avec rappel |
| Expirée | Consultation, impression, export, **sauvegarde et restauration** ; aucune nouvelle saisie (délai de grâce à décider) |
| Module retiré | Ses données restent consultables et exportables |
| Horloge reculée | Avertissement ; lecture seule si l'écart dépasse un seuil |
| Autre PC | Restauration permise, nouveau fichier demandé |
| Aucune licence | Démonstration avec données fictives seulement (à décider) |

## Limites à connaître
- Hors ligne, une licence **ne peut pas être révoquée**.
- Celui qui contrôle le PC peut modifier le programme : la licence décourage la copie, elle ne l'empêche pas.
- La limite de postes et de téléphones est comptée par le serveur local.

## Tests prévus
Signature altérée, clé inconnue, série plus ancienne, expiration le jour même, horloge reculée, module ajouté sans réinstallation, restauration sur un second PC.
