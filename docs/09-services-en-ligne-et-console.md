# 9. Services en ligne et contrat avec la console

Étude, sans code. Réponses de la session JawlaDev du 24/12/2026, la pile et l'émission manuelle des licences ont été **validées par le propriétaire**.

## Position sur la pile
TypeScript + PostgreSQL chez le client (exception à la règle PHP / MySQL, qui vise les applications hébergées). Contraintes : installation en un clic, mises à jour et sauvegardes simples pour un non-technicien, tout documenté.

## `afya.jawladev.com` : aucune donnée de santé
| Service | Quand |
|---|---|
| Vitrine, démonstration à données fictives, essai | Avant la 1re vente |
| Registre et émission des licences | 1a |
| Mises à jour : `version.json`, `nouveautes.json`, paquets signés | 1a |
| Relais et sauvegardes chiffrés de bout en bout, illisibles par le serveur, en Algérie | 1b, après décision écrite du propriétaire |

## Contrat adapté de `docs/API-ADMIN-APPS.md`
Inchangé : adresse `/jawla-admin/v1/…`, signature HMAC, heure ±120 s, nonce à usage unique, `X-JD-Idem`, aucune suppression, double authentification et journal côté console.

Différence : l'application interrogée est le **registre des licences**, pas les installations.

`GET /jawla-admin/v1/clients` :

| Champ | Sens ici |
|---|---|
| `id`, `nom`, `contact_email`, `cree` | Fiche du registre |
| `licence.type`, `debut`, `fin` | Dernière licence émise |
| `licence.statut` | Statut **au registre**, pas forcément appliqué sur le PC |
| `modules` | Modules de la dernière licence |
| `utilisateurs`, `limite_utilisateurs` | Vides ou dernière valeur transmise ; limite de la licence |
| `version_vue`, `derniere_connexion` | Seulement si l'installation a contacté le serveur |
| `licence.serie`, `serie_vue` | Licence émise et licence réellement en place (ajout) |

Actions (`evaluation`, `licence` : prolonger, fin, suspendre, réactiver, convertir) : elles modifient le registre ; la nouvelle licence est signée à la main par le propriétaire.

## Ce que l'installation hors ligne change
- Une prolongation arrive par synchronisation **ou par import d'un fichier** (voir [7](07-licence.md)).
- Une suspension ne s'applique qu'à la prochaine synchronisation, et **jamais** si le PC ne se connecte pas. La console doit afficher « en attente » tant que `serie_vue` est en retard.
- `evaluation` : pas d'e-mail de mot de passe ; le service envoie le lien de l'installateur et la licence d'essai.
- La synchronisation est facultative et envoie : identifiant de licence, série, version, modules. Jamais de donnée patient.
- **Décidé :** émission manuelle, la clé de signature n'est pas sur le serveur. Une action de la console est donc une demande, « en attente » jusqu'à ce que le propriétaire émette et dépose la licence signée.

## Téléphones
Pas de TWA pour le logiciel local. En Wi-Fi : PWA ou application dédiée, après l'essai technique HTTPS.
