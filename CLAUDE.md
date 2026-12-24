# Afya : consignes pour Claude

Répondre et écrire les commits en français. Lire `README.md` et `docs/`.

- Ne rien coder avant la validation du plan par le propriétaire.
- Réutiliser Jana et `lib` ; en cas d'écart avec le cahier des charges : comparer, donner un avis, demander.
- Ne pas modifier les autres projets (dont Sijil). Ne rien publier ni déployer sans accord.
- Données fictives uniquement. N'inventer aucune règle légale ou médicale ; signaler ce qu'on ne sait pas.

## Règles JawlaDev (décision du propriétaire, 24/12/2026 : suivre JawlaDev)
Source : `rayanem-dev/JawlaDev`, `docs/NOUVELLE-APPLICATION.md` (à relire avant chaque livraison).
- Commits en français. Interface : français (source), anglais, arabe (droite à gauche), aucune traduction manquante.
- Dépôt privé ; aucune adresse `github.io` ni `raw.githubusercontent.com` ; aucun secret dans un dépôt ou une conversation.
- Briques de `rayanem-dev/lib` copiées telles quelles (`basdepage`, `boutoninstaller`, `naim`, `themedynamique`, `sauvegardes`).
- Boutons flottants : jamais de superposition (ordinateur et 390 px, trois langues, clair et sombre).
- Version `AAAA.MM.JJ.n` avec `version.json`, `nouveautes.json`, `naim-kb.json`.
- Prix et offres saisis par le propriétaire ; aucune donnée réelle dans les démos, captures et kit.
- Aucune donnée de santé hors du serveur du client, ni hébergement de données patients sans décision écrite du propriétaire ; sauvegardes chiffrées ; journal des accès.
- Logiciel local hors ligne : TypeScript + PostgreSQL (validé par le propriétaire) ; pas de TWA ; services en ligne et console : `docs/09-services-en-ligne-et-console.md`.

## Décisions du propriétaire
Voir `docs/10-recommandations.md` : pilote = le premier prêt à essayer (à égalité, orthophoniste) ; installateur `.exe` sans Docker ; téléphones après la visite et l'essai HTTPS ; licence vérifiée hors ligne ; émission manuelle, clé de signature hors du serveur.
