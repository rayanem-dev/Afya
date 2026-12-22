# 3. Risques et questions

## Risques
| Risque | Conséquence | Parade |
|---|---|---|
| HTTPS local mal résolu | Caméra inutilisable | Essai technique tôt |
| PC du client faible, ancien, sans onduleur | Lenteur, base abîmée | Configuration minimale, onduleur conseillé, sauvegardes |
| Client qui perd ses deux clés | Sauvegarde irrécupérable | Impression obligatoire, rappel |
| PC volé ou infecté | Données de santé exposées | Disque chiffré, comptes, sauvegarde hors du PC |
| Vous publiez les mises à jour | En théorie, un logiciel modifié pourrait lire les données : le chiffrement ne protège pas contre l'éditeur ou le vol de sa clé de signature | Clé de signature hors ligne, mise à jour acceptée par le client, clause au contrat |
| Obligations légales non validées | Vente non conforme (autorisation ANPDP ?) | Juriste avant la première donnée réelle, pilote compris |
| Application rejetée ou lente au quotidien | Abandon par le pilote | Visite d'observation avant le code |
| Périmètre large pour une seule personne | Retards | Petites étapes, Cabinet seul d'abord |
| Arabe mal rendu à l'impression | Documents inutilisables | Tests d'impression FR/AR dès les documents |
| Papier pré-imprimé | Décalages selon l'imprimante | Réglage des marges par poste, essai sur place |

## Questions qui bloquent le départ
1. **Quel est le métier du pilote ?** (cabinet, pharmacie, labo ; spécialité)
2. **PostgreSQL** plutôt que le SQLite de Jana : d'accord ?
3. **Installateur Windows** plutôt que Docker chez le client : d'accord ?
4. **Téléphones** du pilote : Android, iPhone ? Une application Android est-elle acceptable ?
5. **Licence** sans vérification en ligne obligatoire : d'accord ?

## Questions à régler ensuite
6. L'appairage et l'accès mobile local sont-ils en 1a (votre PDF) ou tout le mobile en 1b (votre texte, ordre de construction) ?
7. L'import Excel est-il nécessaire dès la 1a pour le pilote ?
8. Quelle source pour la liste des médicaments, et avez-vous le droit de l'utiliser ?
9. Avez-vous un serveur en Algérie ? Où est hébergé jawladev.com (je ne le sais pas) ?
10. À l'activation d'un nouveau module, faut-il reprendre l'historique (ex. anciennes ordonnances vers la Pharmacie) ?
11. Nom : « Afiya » dans vos documents, « Afya » pour le dépôt. Lequel à l'écran ?
12. Licence unique ou abonnement ?
13. Une pharmacie et un labo de propriétaires différents échangent-ils ?
14. Avez-vous un juriste ?

## Ce que je ne sais pas
- Les obligations exactes des lois 18-07 et 25-11 ; je n'ai pas consulté les modèles de l'ANPDP.
- Les durées de conservation des dossiers et des factures.
- Les mentions obligatoires sur ordonnance, certificat, arrêt de travail et facture.
- Ce qu'un logiciel a le droit de faire avec la carte Chifa.
- Si les codes des boîtes vendues en Algérie contiennent lot et péremption.
