# Hockey Dynasty — stratégie de données gratuites uniquement

**Vérification documentaire initiale : 16 novembre 2026 — dernière revue : 23 novembre 2026**  
**Branche de travail visée :** `ratings/gm-connected-methodology-v1`  
**Politique :** aucun abonnement, achat de données, essai payant, devis payant ni frais de licence. Ne pas contacter les fournisseurs pour solliciter une offre payante. Une source gratuite n'est retenue pour une sortie commerciale que si les droits publiés couvrent explicitement cet usage ou si la donnée est sous une licence libre compatible.

## Décision de projet

Hockey Dynasty utilisera en priorité :
1. des jeux de données sous licence libre/public domain compatibles avec un produit commercial;
2. les données et analyses originales dont le fournisseur autorise explicitement l'adaptation et l'usage commercial gratuit;
3. des outils open source pour traiter les données, sans confondre la licence du logiciel avec celle des données récupérées;
4. des calculs et modèles propriétaires Hockey Dynasty, entraînés uniquement sur des entrées dont les droits ont été vérifiés.

Aucun service payant ne doit être ajouté au budget ou devenir une dépendance technique.

## Matrice des sources vérifiées

| Source | Accès / export gratuit | Données avancées | Usage commercial gratuit | Décision |
|---|---|---|---|---|
| PlayerWON — données et analyses originales contrôlées par PlayerWON | CSV téléchargeables depuis NHL Data Hub | xG, xGA, xGD, tirs, positions, distance/angle, shifts, play-by-play, statistiques joueurs/gardiens | Oui, pour le matériel contrôlé par PlayerWON, selon sa politique du 13-11-2026; attribution pour les résultats publics | **Priorité 1**, champ par champ et en vérifiant la provenance |
| fastRhockey / SportsDataverse | Code source public; fonctions d'accès aux API publiques | NHL EDGE, tirs, vitesse, distance, temps de zone; NHL/PWHL/AHL/CHL/NCAA/Europe selon endpoints | Licence MIT pour le code seulement; droits des API et données tierces distincts | **Outil technique prioritaire**, pas une licence de données |
| opensport/hockey.db | Fichiers texte publics | Données NHL historiques très limitées (répertoire saison 2015-16) | Schéma/données/scripts déclarés domaine public | **Utiliser comme test/complément historique**, pas comme base actuelle |
| ehlersio/nhl-contracts | Dépôt public | Contrats et cap hit NHL, sources référencées | CC0-1.0 selon dépôt; vérifier chaque ligne et ses sources | **Priorité pour contrats**, conserver les références |
| MoneyPuck | CSV/ZIP téléchargeables gratuitement | xG, tirs, contexte de tir, données gardiens | Non : page officielle limitée au non-commercial et journalisme ponctuel; autres usages à demander | **Exclu du produit commercial**, aucun scraping |
| Evolving Hockey | Certaines tables CSV via abonnement; pages publiques | RAPM, GAR, xGAR | Non établi gratuitement; conditions d'usage personnel et redistribution limitée | **Exclu**; ne pas souscrire |
| NHL / NHL EDGE / API NHL | Pages et endpoints accessibles publiquement | Statistiques, play-by-play et certaines mesures EDGE | Les conditions NHL consultées limitent l'usage des services/contenus à un usage personnel non commercial; droits commerciaux non accordés par l'accès public | **Recherche et validation seulement**; ne pas intégrer au produit commercial sans droit gratuit explicite |
| EliteProspects, Sportradar, Stats Perform, HockeyTech API commerciale | Certaines pages ou documentations publiques | Couverture multi-ligues et données avancées variables | Aucun droit commercial gratuit et complet confirmé | **Exclus de la stratégie zéro dollar**; aucune souscription ni demande de devis |

## Sources officielles et preuves

### 1. PlayerWON — source gratuite à exploiter en premier

- Règles d'utilisation et citation : https://www.playerwon.ca/data-use/
- Transparence / provenance : https://www.playerwon.ca/transparency/
- NHL Data Hub : https://www.playerwon.ca/data/nhl/
- Joueurs : https://www.playerwon.ca/data/nhl/players/
- Gardiens : https://www.playerwon.ca/data/nhl/goalies/
- Équipes : https://www.playerwon.ca/data/nhl/teams/
- Matchs : https://www.playerwon.ca/data/nhl/games/
- Play-by-play : https://www.playerwon.ca/data/nhl/play-by-play/
- Tirs : https://www.playerwon.ca/data/nhl/shots/
- Shifts : https://www.playerwon.ca/data/nhl/shifts/
- Analyses avancées : https://www.playerwon.ca/data/nhl/advanced/

La politique publiée et mise à jour le 13 novembre 2026 autorise gratuitement le téléchargement, l'analyse, l'adaptation et le partage des jeux de données créés par PlayerWON et de ses analyses originales, y compris pour l'analyse commerciale, sans demande préalable. Les publications qui utilisent ces contenus doivent créditer PlayerWON avec le nom du jeu de données, le lien, la date d'accès et les saisons/filtres pertinents.

**Limite juridique essentielle :** PlayerWON indique que sa permission ne couvre que les droits qu'il contrôle. Elle ne confère pas les droits sur les données NHL tierces, les photos, logos ou marques et ne neutralise pas les conditions des fournisseurs d'origine. Sa page de transparence explique qu'il combine des données NHL publiquement disponibles et des données de cotes sous licence; ses CSV peuvent donc mélanger des contenus d'origines différentes.

**Règle d'intégration :** avant chaque import, documenter la page exacte, le dataset, les champs, la provenance déclarée, la date et les conditions. N'utiliser que les analyses originales PlayerWON dont la politique permet la réutilisation et les champs dont les droits sous-jacents sont suffisamment établis. Ne pas supposer que tous les CSV du Data Hub sont automatiquement réutilisables commercialement parce que la politique PlayerWON existe.

Les pages consultées montrent notamment :
- exports CSV des tables équipes, joueurs, gardiens et matchs;
- play-by-play et shifts téléchargeables;
- tirs avec coordonnées, distance, angle et xG versionné lorsque disponible;
- tableaux xG/xGA/xGD et mesures avancées.
Les chiffres de couverture et la fraîcheur varient par page/saison; enregistrer le statut de couverture fourni au moment du téléchargement.

### 2. fastRhockey — outil gratuit, pas une autorisation de données

- Documentation : https://fastrhockey.sportsdataverse.org/
- Dépôt et licence : https://github.com/sportsdataverse/fastRhockey

Le projet est sous licence MIT. La documentation répertorie des wrappers pour les API publiques NHL, les endpoints NHL EDGE (vitesse de patinage, distance, vitesse de tir, temps de zone et comparaisons), ainsi que des données PWHL, AHL, OHL, WHL, QMJHL, NCAA et plusieurs ligues européennes.

La licence MIT permet d'utiliser/modifier le code selon ses conditions. Elle ne donne aucun droit sur les données NHL, ESPN, HockeyTech ou les autres fournisseurs appelés par le code. Avant toute collecte persistante ou diffusion commerciale, vérifier les conditions du service source et les restrictions techniques publiées. Ne pas contourner authentification, limitation de débit, protections ou restrictions. Ne pas aspirer les pages Web si une API/export autorisé n'est pas disponible.

**Utilisation proposée :** étudier les schémas, faire des tests locaux sur des endpoints dont les conditions permettent l'usage visé, puis conserver uniquement les champs autorisés. Le fait qu'un endpoint réponde sans clé n'est pas une licence.

### 3. Hockey.db — domaine public, mais ancien et incomplet

- Dépôt : https://github.com/opensport/hockey.db

Le dépôt déclare son schéma, ses données et ses scripts dans le domaine public, sans restriction. Il contient toutefois un jeu de fixtures très ancien, notamment un répertoire 2015-16. Il peut servir à tester l'import, les identifiants d'équipe ou des outils, mais ne peut pas fournir les effectifs 2026-27.

### 4. Contrats — dépôt CC0

- Dépôt : https://github.com/ehlersio/nhl-contracts

Le README Hockey Dynasty identifie déjà ce dépôt comme CC0-1.0. Garder l'URL source, la date de vérification et les preuves par contrat. La licence CC0 du dépôt ne rend pas automatiquement libres les articles ou pages sources liés; conserver uniquement les données et éléments effectivement couverts par la déclaration de licence et vérifier les cas particuliers.

### 5. MoneyPuck — gratuit mais non commercial : exclu

- Données : https://moneypuck.com/data.htm
- Modèle : https://www.moneypuck.com/about.htm

La page officielle dit que les données sont gratuites pour les usages non commerciaux et les journalistes pour des utilisations ponctuelles. Les autres usages doivent faire l'objet d'une demande. Les téléchargements comprennent des données de tirs historiques, xG et contexte. Cela ne répond pas à la politique zéro dollar pour un jeu potentiellement commercial. Ne pas intégrer les fichiers, calculs ou exports MoneyPuck dans une version commerciale sans autorisation gratuite explicite déjà publiée. Ne pas contacter MoneyPuck pour demander une offre payante et ne pas scraper.

### 6. Evolving Hockey — exclu

- Conditions : https://evolving-hockey.com/terms-of-use/
- Abonnements : https://evolving-hockey.com/subscribe/

Les métriques RAPM, GAR et xGAR sont méthodologiquement intéressantes, mais les exports sont liés à des abonnements et les conditions ne constituent pas une autorisation générale de réutilisation commerciale. Aucun paiement ni essai payant. Reproduire des concepts statistiques généraux par un modèle Hockey Dynasty indépendant est possible; ne pas copier leurs tables, valeurs, modèles propriétaires ou contenus.

### 7. NHL / NHL EDGE — public ne veut pas dire libre commercialement

- Conditions : https://www.nhl.com/info/terms-of-service
- NHL EDGE : https://www.nhl.com/edge
- NHL API : https://api.nhle.com/

Les conditions consultées réservent l'accès et l'affichage du contenu des services à un usage personnel non commercial, sauf autorisation écrite. Elles limitent notamment la copie, la constitution de bases de données, la création de dérivés et l'exploitation commerciale. Les marques/logos sont des droits distincts.

Les statistiques publiques NHL et EDGE restent utiles pour comprendre les concepts et vérifier la plausibilité du moteur pendant le développement privé. Elles ne sont pas autorisées par défaut dans une version commerciale. N'enregistrer ni répliquer des datasets en masse et ne pas contourner les restrictions.

## Modèle avancé sans fournisseur payant

Construire les métriques Hockey Dynasty à partir d'entrées dont la réutilisation commerciale est autorisée :

### Patineurs
- Production par 60 minutes : buts, passes, points, tirs.
- Tentatives de tirs, tirs cadrés, différentiel de tirs et parts de possession lorsque les données autorisées existent.
- Production et différentiel par force égale / avantage numérique / désavantage numérique.
- Temps de glace, mises au jeu et rôle.
- Indicateurs de constance, échantillon et force de compétition.

### xG propriétaire
Créer un modèle Hockey Dynasty à partir d'observations de tirs dont les droits d'utilisation et de conservation sont confirmés :
- distance et angle;
- type de tir et situation;
- force égale / avantage numérique;
- rebond et séquence précédente si les champs sont autorisés;
- validation temporelle hors échantillon et calibration par saison.

Ne pas copier le modèle, les coefficients ou les scores de MoneyPuck, Evolving Hockey ou NHL. Un modèle original nécessite des données d'entraînement licites.

### Gardiens
- SV%, buts contre, tirs affrontés, charge de travail.
- Résultats par situation et par zone si la source autorise ces champs.
- Un GSAx Hockey Dynasty peut être calculé seulement à partir d'un xG propriétaire valide et de tirs/arrêts autorisés. Ne pas appeler cette métrique MoneyPuck GSAx ou Evolving Hockey GSAx.

### Impact type RAPM/GAR
Développer une régression régularisée Hockey Dynasty indépendante seulement si les événements, shifts, identifiants et temps de glace sont légalement réutilisables. Nommer les résultats HD-RAPM / HD-GAR et publier la méthodologie; ne pas réutiliser les données ou coefficients d'Evolving Hockey.

## Registre juridique obligatoire par champ

Chaque champ importé doit porter :
- `provider`, `dataset`, `sourceUrl`, `sourceCheckedAt`;
- `sourceLicense`, `commercialUseAllowed`, `redistributionAllowed`;
- `thirdPartyOrigin`, `attributionRequired`;
- `retentionRule`, `automatedAccessAllowed`;
- `derivedUseAllowed`, `displayApproved`;
- `confidence`, `season`, `lastUpdated`.

Valeurs de statut :
- `commercial_free_confirmed`
- `public_reference_only`
- `third_party_rights_unclear`
- `noncommercial_only`
- `not_authorized`
- `derived_internal`

Une source n'est pas intégrable au produit simplement parce qu'elle est gratuite, téléchargeable ou accessible via une API. Si la portée commerciale, la conservation ou la dérivation reste incertaine, classer le champ `third_party_rights_unclear` et le garder hors de la version distribuée.

## Plan de travail sans dépenses

1. Inventorier les datasets PlayerWON et leurs champs; relever la provenance et les mentions de droits propres à chaque dataset.
2. Comparer les champs PlayerWON aux 16 attributs Hockey Dynasty et au modèle CA/PA existant.
3. Auditer les endpoints fastRhockey un par un : endpoint, fournisseur d'origine, documentation de conditions, limites et droit de stockage.
4. Utiliser le code MIT comme outil seulement; ne pas intégrer les données sources dont les droits ne sont pas établis.
5. Garder Hockey.db comme fixture de test et le dépôt CC0 pour les contrats, sous réserve de provenance.
6. Construire xG et métriques d'impact propriétaires à partir de données dont les droits sont validés.
7. Exclure les sources non commerciales ou payantes du pipeline de production.
8. Ajouter une validation automatique qui bloque l'export de toute donnée dont `commercialUseAllowed` n'est pas explicitement vrai.

## Statut au 16 novembre 2026

- Aucune source payante n'a été achetée.
- Aucun abonnement ou essai payant n'a été souscrit.
- Aucun fournisseur n'a été contacté.
- Aucun courriel ou formulaire n'a été envoyé.
- Aucun contrat ou droit commercial n'a été accordé par une source tierce.
- Aucune donnée n'est déclarée intégrée par ce document.
- Ce document est une stratégie de recherche et de contrôle des droits, pas un avis juridique.

## Vérification hebdomadaire — filtre obligatoire

À chaque vérification, chercher uniquement :
- nouvelles sources gratuites et licences open source/public domain;
- changements dans les conditions commerciales gratuites de PlayerWON et autres sources ouvertes;
- nouveaux exports CSV/API explicitement autorisés;
- changements de provenance, d'attribution, de conservation, d'automatisation ou de redistribution;
- nouvelles bibliothèques libres pour calculer xG, RAPM/GAR-like et métriques de gardiens.

Ne pas proposer de devis, abonnements, essais payants ou licences payantes. Si aucune source gratuite avec droits commerciaux suffisants n'est trouvée, le dire explicitement plutôt que de la remplacer par une source payante.


## Contrôle technique ajouté le 16 novembre 2026

Le dépôt contient maintenant :
- `data/data-source-rights-registry.json` : registre initial des droits et des réserves par source;
- `scripts/lib/data-rights-gate.mjs` : fonction de contrôle bloquant les exports commerciaux si l'usage commercial, les dérivés et l'affichage ne sont pas explicitement autorisés, si la source est payante ou si les droits de tiers ne sont pas vérifiés;
- `tests/data-rights-gate.test.mjs` : tests couvrant les refus et l'autorisation explicite.

Le garde-fou est désormais branché à `scripts/import-advanced-evidence.mjs`. L'importateur refuse une source si l'usage commercial dans le jeu, les sorties dérivées, l'affichage, les droits de tiers ou l'absence de frais ne sont pas explicitement confirmés pour le dataset concerné. Il conserve ces décisions dans la provenance du fichier normalisé. Les autres pipelines d'import/export restent à raccorder au même contrôle. Le workflow GitHub Actions `.github/workflows/data-rights-gate.yml` exécute les tests du garde-fou et de l'importateur sur les changements ciblés.

Aucun fichier PlayerWON ou NHL EDGE n'a été téléchargé/importé à cette étape : les pages du Data Hub sont identifiées, mais les CSV doivent encore être audités dataset par dataset (provenance, champs, saison et conditions de tiers) avant de les charger dans la base du jeu.


## Audit PlayerWON par dataset — 2026-11-17

Le rapport `docs/playerwon-dataset-rights-audit-2026-11-17.md` détaille les colonnes, leur provenance connue et les raisons du blocage. Le registre `data/data-source-rights-registry.json` contient maintenant des décisions au niveau de chaque dataset PlayerWON NHL (joueurs, gardiens, équipes, matchs, tirs, play-by-play, shifts et disponibilité). Tous restent bloqués ou exclus tant que les droits commerciaux des sources tierces ne sont pas établis. L'importateur vérifie désormais l'identifiant exact du dataset dans ce registre central : un manifeste local qui prétend être approuvé ne peut pas contourner une décision centrale `blocked`.


## Vérification hebdomadaire — 23 novembre 2026

### Changements depuis la revue du 17 novembre

- La branche `ratings/gm-connected-methodology-v1` n'avait reçu aucun nouveau commit depuis le 17 novembre avant cette revue. Les anciens résultats de ratings et les contrats n'ont pas été modifiés par cet audit.
- Une source historique intéressante a été retrouvée : Hockey Databank v13.0, avec fichiers CSV publics et un avis qui autorise expressément un produit commercial à condition d'afficher une attribution complète et un avertissement d'exactitude. Le jeu est toutefois arrêté à la saison 2017-18; les droits de conservation à long terme et la provenance de certaines sources de compilation doivent être validés avant stockage de production.
- Wikidata confirme que toutes ses données structurées sont sous CC0. C'est une source commercialement réutilisable pour l'identité et les métadonnées biographiques, mais pas une source de statistiques de performance ni un registre complet des espoirs. L'API et les dumps sont gratuits; respecter le User-Agent, les requêtes sérielles, le cache et `maxlag`.
- Wikipedia confirme CC BY-SA 4.0 (et GFDL pour la plupart du texte). L'usage commercial est permis, mais les adaptations partagées doivent rester sous CC BY-SA 4.0 ou une licence compatible, avec attribution et indication des modifications. Cette contrainte peut toucher les tableaux dérivés et les ratings distribués; aucun import avant décision sur le share-alike.
- fastRhockey confirme MIT pour le code. Le dépôt `sportsdataverse-data` déclare CC BY 4.0 pour ses données, mais les releases NHL identifient `api-web.nhle.com` comme source amont. Le release `nhl_pbp_full` annonce 18 saisons (2010-2027), 58 assets et environ 8,8 Go; sa page indique que le dernier fichier de données a été écrit le 1er octobre 2026. Les sidecars de métadonnées ont été actualisés le 23 novembre à 08:03 UTC, ce qui ne prouve pas à lui seul que les données de jeu ont été rafraîchies. La licence CC BY 4.0 du dépôt ne neutralise pas les conditions NHL : le contenu NHL reste exclu de la version commerciale.
- La release `nhl_xg_models` contient trois modèles XGBoost par état de force et identifie `fastRhockey-nhl-data` comme producteur; elle indique un entraînement à partir du play-by-play NHL et un dernier asset écrit le 2 septembre 2026. La provenance technique est donc mieux décrite que le simple index des releases, mais les droits amont NHL ne sont pas commercialement autorisés. Ne pas copier ses poids, ses sorties ni ses coefficients.
- Big Data Cup 2026 fournit bien événements, shifts et tracking de joueurs issus de vidéo, mais le fichier juridique Stathletes limite les recherches issues du jeu de données à un usage non lucratif. Source exclue pour le jeu commercial, y compris pour entraîner xG/GSAx/RAPM.
- SCORE publie un CSV de 160 573 tirs NHL 2021-22 avec coordonnées, angle, distance et issue. La page ne publie pas de licence de réutilisation; les données proviennent de `hockeyR`/NHL. Source exclue.
- Ice Hockey API offre une clé gratuite à 50 appels/jour et 10/minute. Ses conditions permettent d'afficher les résultats de l'API dans ses propres applications, mais interdisent la redistribution en masse et la reconstruction d'une base concurrente. Les conditions ne confirment pas clairement l'usage commercial ni la conservation longue durée; la grille de plans exclut les lineups, statistiques joueurs/gardiens et play-by-play du plan gratuit. Source non approuvée pour les ratings.
- La politique PlayerWON demeure celle du 13 novembre 2026; aucun changement de droit publié n'a été trouvé. Les tableaux xG/xGA/xGD et exports CSV sont visibles, mais les événements/identifiants sous-jacents proviennent des flux NHL. L'autorisation PlayerWON ne couvre que les droits qu'il contrôle; la conservation de production et l'automatisation ne sont pas suffisamment explicites. Tous les datasets NHL restent bloqués.
- MoneyPuck reste non commercial/journalisme ponctuel seulement; sa page officielle indique une dernière mise à jour des données le 8 novembre 2026 à 06:37 ET et 23 578 tirs 2026-27 au 9 novembre. Evolving Hockey reste personnel seulement et interdit les bots/copies automatiques. EliteProspects affiche un plan commercial à 990 $ US/an; il est exclu. Les conditions NHL consultées restent limitées à l'usage privé non commercial et interdisent la création de dérivés. Aucun changement gratuit commercial complet confirmé pour Sportradar, Stats Perform ou HockeyTech.

### Matrice de décision mise à jour

| Source | Accès / export | Code / données | Commercial gratuit et droits nécessaires | Statut |
|---|---|---|---|---|
| Wikidata | API et dumps publics | Données structurées CC0 | Oui : commercial, dérivés, affichage et conservation; attribution non obligatoire | **GRATUIT COMMERCIAL CONFIRMÉ**, métadonnées seulement; couverture à auditer |
| Hockey Databank v13.0 | CSV publics via GitHub | Avis d'utilisation propre au projet | Produit commercial explicitement permis; attribution exacte obligatoire; conservation et provenance détaillée à confirmer; pas de redistribution brute | **INCERTAIN / candidat historique**, bloqué avant import |
| Wikipedia | MediaWiki API et dumps | CC BY-SA 4.0 / GFDL selon le contenu | Commercial permis; attribution, historique des modifications et share-alike requis pour les adaptations partagées | **INCERTAIN / conditionnel**, pas de ratings propriétaires avant décision |
| PlayerWON NHL | CSV publics | Analyses originales PlayerWON; champs bruts d'origine mixte | Permission commerciale pour les contenus contrôlés par PlayerWON; droits NHL, rétention de produit et automatisation non confirmés | **INCERTAIN**, tous les datasets NHL bloqués |
| fastRhockey (code) | Dépôt et package publics | MIT pour le code | Code réutilisable commercialement; aucune licence globale sur les données des API | **CONFIRMÉ POUR LE CODE SEULEMENT** |
| SportsDataverse NHL releases | Releases CSV/Parquet/RDS | CC BY 4.0 déclaré pour les données du dépôt; NHL API en amont | Les conditions NHL restent non commerciales; aucun droit commercial sur les données NHL | **NON COMMERCIAL / EXCLU** |
| Ice Hockey API (clé gratuite) | 50 appels/jour, 10/minute | Conditions propres au service | Affichage dans ses applications permis; commercial et rétention non explicites; redistribution en masse interdite | **INCERTAIN**, pas de données joueurs dans le plan gratuit |
| Big Data Cup 2026 / Stathletes | Releases GitHub | Accord Stathletes | Recherche publique autorisée seulement si non lucrative | **NON COMMERCIAL / EXCLU** |
| SCORE — tirs NHL 2021-22 | CSV public, 160 573 tirs | Licence de données absente; source hockeyR/NHL | Aucun droit commercial/stockage/dérivé confirmé | **EXCLU** |
| OpenSport hockey.db | Fichiers texte publics | Domaine public déclaré | Droits publics confirmés, mais le fichier examiné est un calendrier 2015-16 | **CONFIRMÉ POUR FIXTURE HISTORIQUE SEULEMENT** |
| ehlersio/nhl-contracts | Dépôt public | CC0 pour les données déclarées | Source déjà utilisée dans le pipeline des contrats | **DÉJÀ TRAITÉ**; ne pas rouvrir le chantier contrats |

### Faisabilité des métriques avancées

- **xG Hockey Dynasty :** aucun jeu de tirs avec coordonnées, contexte et issues n'est actuellement approuvé pour l'entraînement commercial. Hockey Databank fournit des totaux saisonniers, pas des événements de tirs. SCORE et Big Data Cup ont les champs utiles mais ne sont pas autorisés commercialement; PlayerWON et SportsDataverse restent liés aux flux NHL.
- **GSAx Hockey Dynasty :** nécessite un xG propriétaire entraîné sur des tirs autorisés, ainsi que les résultats de tirs/arrêts autorisés. Aucun couple de données autorisé n'est confirmé.
- **RAPM/GAR-like :** nécessite des événements par joueur, shifts, temps de glace et présences sur la glace. Les jeux les plus riches repérés (SportsDataverse NHL, PlayerWON, Big Data Cup) sont bloqués ou non commerciaux. Aucun calcul de production ne doit être lancé à partir de ces sources.
- Ne copier aucun coefficient, modèle, table ou score de MoneyPuck ou Evolving Hockey. Le code MIT de fastRhockey peut servir d'outil ou de référence, mais pas ses données NHL ni ses poids de modèles non attribués.

### Décision et prochaines étapes gratuites

1. Wikidata est le seul nouvel apport approuvé par licence pour l'identité et les métadonnées; auditer sa couverture avant d'écrire un importeur.
2. Garder Hockey Databank en attente jusqu'à clarification/documentation de la rétention et de la provenance, puis prévoir l'attribution complète dans l'interface si retenu.
3. Décider si une couche de données et des dérivés CC BY-SA sont acceptables avant toute utilisation de tables Wikipedia.
4. Garder PlayerWON, NHL/EDGE, SportsDataverse NHL, SCORE, Big Data Cup, MoneyPuck et Evolving Hockey hors du pipeline commercial tant que les droits publiés ne changent pas explicitement.
5. Continuer la recherche de données événementielles et de shifts réellement libres commercialement; aucun modèle xG/GSAx/RAPM ne peut être entraîné pour la production avec les sources actuellement approuvées.

Aucun CSV n'a été importé, aucune cote/OA n'a été modifiée, aucun droit nouveau n'a été accordé, aucun fournisseur n'a été contacté, aucune donnée n'a été scrapée et aucune dépense n'a été engagée. Les contrats et cap hits déjà terminés restent intacts.

### Renforcement du garde-fou des droits — 23 novembre 2026

Le garde-fou commercial vérifie maintenant aussi :
- le droit explicite de conserver/stocker les données;
- la présence et l'implémentation de l'attribution obligatoire;
- la conformité share-alike lorsqu'une licence l'exige.

Un dataset dont la conservation est inconnue, dont le crédit n'est pas encore affiché ou dont le share-alike n'est pas traité reste bloqué. Wikidata CC0 est approuvé pour un futur import de métadonnées; aucun import n'a été effectué pendant cette revue.


### Blocage du snapshot NHL Stats REST — 23 novembre 2026

Le fichier existant `data/ratings.json` porte explicitement la source « NHL Stats REST regular-season statistics » pour 2025-26. Les conditions NHL consultées ne permettent pas de traiter ces données comme une source commerciale. Le fichier n'a pas été supprimé ni recalculé; il reste un snapshot de développement non autorisé pour une sortie commerciale.

Pour éviter toute nouvelle ingestion non autorisée :
- le registre contient maintenant `nhl_stats_rest_2025_2026` avec le statut `prohibited`;
- `scripts/build-ratings.mjs` vérifie le registre avant tout appel réseau et bloque ce dataset;
- `.github/workflows/refresh-ratings.yml` est passé en déclenchement manuel seulement; la planification quotidienne et le déclenchement sur push sont suspendus tant qu'aucune source gratuite commerciale n'est approuvée;
- le dernier essai automatique avait échoué avant l'écriture des fichiers parce que l'API ne retournait que 100 patineurs et 98 gardiens; aucun rating n'a été remplacé.

Le snapshot existant peut rester utile au développement local, mais il ne doit pas être expédié dans une version commerciale. Le pipeline ne pourra reprendre qu'avec une source qui passe le garde-fou complet.


### Suspension préventive de la synchronisation multi-ligues — 23 novembre 2026

L'ancien workflow `.github/workflows/sync-nhl-data.yml` était déclenché sur push et chaque jour. Il téléchargeait des données NHL, AHL, ECHL, junior, NCAA et européennes, puis publiait sur `main`. Les scripts montrent notamment NHL Web API, HockeyTech/LeagueStat, College Hockey Inc, College Hockey News, SHL, Liiga, HockeyAllsvenskan, EliteProspects, Draft Prospects Hockey et RinkCentral. Les droits commerciaux gratuits ne sont pas confirmés pour ces flux.

Un run déjà commencé le 23 novembre a terminé les téléchargements dans son runner, mais le test global a échoué sur l'override de potentiel `nhl:8484799`. L'étape de publication a été ignorée; aucun fichier de données n'a été poussé sur `main`.

Mesures appliquées :
- le workflow multi-ligues est maintenant manuel seulement; son déclenchement quotidien et les déclenchements sur push sont retirés;
- une vérification centrale des droits précède tout téléchargement et bloque tant que chaque source de ligue n'a pas un statut commercial confirmé, avec droits de calcul, affichage, conservation, provenance, attribution et share-alike vérifiés;
- les étapes suivantes utilisent `if: success()`, donc aucune synchronisation ne démarre si le contrôle échoue;
- l'étape de synchronisation des contrats a été retirée de ce workflow : contrats, salaires et cap hits sont déjà terminés et ne sont pas à refaire;
- la synchronisation des choix de repêchage reste bloquée avec les autres sources NHL tant que ses droits ne sont pas confirmés.

Ce verrouillage ne supprime pas les fichiers déjà présents et ne modifie aucun rating; il empêche leur actualisation/publication par les sources non autorisées.

### Précision de provenance — SportsDataverse et The Ice Edge

La page de crédits de The Ice Edge décrit une chaîne historique utile : Hockey Databank pour 1917-18 à 2017-18, tables d'équipes et de carrières Wikipedia pour 2018-19 onward, et Wikidata CC0 pour les identifiants. Elle indique aussi que la saison en cours 2026-27 est alimentée par le flux public NHL, malgré une phrase générale sur l'absence de données NHL.com. Cette contradiction confirme que The Ice Edge doit rester une simple carte de provenance, pas une source à copier ni à scraper. Aucun export CSV/API public de cette compilation n'a été confirmé.

Précision de licence fastRhockey : le package déclare MIT pour le code; le fichier LICENSE du dépôt ne contient que l'identité du titulaire, tandis que la métadonnée du package déclare MIT + file LICENSE. Même si le code est réutilisable, cela ne concède aucun droit sur les données NHL ou les API tierces.

### Résultat des contrôles automatisés — 23 novembre 2026

La suite `Data rights gate tests` a réussi sur le commit `6a70c6e537e237d395d60949a930bade6bc14b58` (run GitHub Actions `45294478923`), y compris les tests de conservation, d'attribution, de share-alike, du blocage NHL Stats REST et du précontrôle multi-ligues. La tête de `main` est restée `f762b504004c6ffbd8b88c25075b9d88bf872157`; aucun commit de données n'a été publié sur `main`.


### Vérification des fournisseurs sous contrat — 23 novembre 2026

- **Sportradar NHL :** l'Official Media Data Addendum du 25 août 2025 limite les données officielles à l'éditorial et à l'usage non commercial. Il exclut explicitement les jeux vidéo/simulations électroniques, interdit les nouveaux points de données dérivés sans autorisation écrite et ne concède pas les marques des ligues/équipes/joueurs. Exclusion directe pour Hockey Dynasty.
- **Stats Perform :** le Master License Agreement de décembre 2025 fonctionne par Work Order avec frais; il interdit les dérivés et l'entraînement ML/IA sans autorisation expresse, ainsi que les téléchargements massifs/archives et la redistribution. Aucun droit commercial gratuit.
- **HockeyTech/LeagueStat :** les feeds AHL/ECHL/junior sont techniquement accessibles, mais aucun grant commercial gratuit complet (stockage, calcul dérivé, affichage et conservation) n'a été trouvé.

Ces trois fournisseurs restent hors du pipeline zéro dollar; aucune demande de prix, aucun contact et aucun essai n'ont été faits.

### Détail des sources de prospects — 23 novembre 2026

- **EliteProspects :** l'Explorer gratuit est destiné aux tests/prototypes; le plan personnel est non commercial; l'accès API commercial commence à 990 $ US/an (hors options). Exclu, aucun essai ou devis demandé.
- **Draft Prospects Hockey** et **RinkCentral :** pages publiques consultables, mais aucune licence gratuite publiée couvrant l'usage commercial, les ratings dérivés, l'affichage dans le jeu et la conservation. Statut review_required; aucune extraction automatisée.


## Revue hebdomadaire — 2026-11-30

Vérification des pages originales officielles et des dépôts; aucun fichier de données PlayerWON ou de tiers n'a été importé dans cette revue.

| Source | Statut zéro dollar commercial | Constats et limite actuelle |
|---|---|---|
| [PlayerWON — Data Use](https://www.playerwon.ca/data-use/) / [transparence](https://www.playerwon.ca/transparency/) | **Incertain pour l'intégration commerciale des données NHL sous-jacentes; permission commerciale gratuite confirmée seulement pour les droits contrôlés par PlayerWON** | La politique du 13-11-2026 autorise téléchargement, analyse, adaptation et partage de données créées par PlayerWON, y compris analyse commerciale, avec attribution publique. La page de transparence indique que les flux NHL et les cotes externes sont de provenance tierce. CSV gratuits, exports directs, pas de frais d'accès; conserver dataset, URL, date, saison/filtres et attribution. Le droit de stockage/rétention des données tierces, redistribution de données brutes, automatisation répétée et marques/logos n'est pas accordé globalement par cette politique. Utiliser uniquement les champs dont provenance et droits sous-jacents sont identifiables; ne pas intégrer les CSV NHL non clarifiés au produit commercial. |
| [fastRhockey](https://fastrhockey.sportsdataverse.org/) / [dépôt](https://github.com/sportsdataverse/fastRhockey) | **Code commercial gratuit confirmé (MIT); données/API incertaines** | Code accessible/téléchargeable; wrappers vers NHL, NHL EDGE, ESPN, HockeyTech et autres. La MIT ne couvre pas les contenus des API. Accès public sans clé ne vaut pas licence; les droits commerciaux, stockage, rétention, redistribution, automatisation et logos sont à vérifier par endpoint. Ne pas exploiter les données HockeyTech/ESPN ou NHL commerciales sans permission publiée. |
| [opensport/hockey.db](https://github.com/opensport/hockey.db) | **Commercial gratuit confirmé — domaine public déclaré** | README déclare schéma, données et scripts domaine public. Dépôt public avec fichiers texte; couverture très ancienne (2015-16), utile comme fixture/test seulement. Pas de garantie de fraîcheur ni de données 2026-27. |
| [ehlersio/nhl-contracts](https://github.com/ehlersio/nhl-contracts) | **CC0 commercial gratuit déclaré pour le dataset; code MIT** | Dépôt fournit exports CSV/JSON/Parquet et API miroir annoncée CC0. Provenance mixte : communiqués NHL, ESPN, publications Bluesky/Reddit et archives; conserver les sources et niveaux de confiance, ne pas traiter chaque élément de provenance secondaire comme officiel. La licence déclarée du dataset ne confère pas les droits sur les articles, logos ou marques liés. Gratuit public; droits de redistribution selon CC0 déclaré, attribution recommandée et traçabilité indispensable. |
| MoneyPuck, Evolving Hockey, NHL/NHL EDGE, EliteProspects, Sportradar, Stats Perform, HockeyTech commercial | **Exclus / non commercial seulement / droits commerciaux gratuits non confirmés** | Aucun changement de condition officielle vérifié cette semaine. Rester hors du pipeline commercial zéro dollar. |

### Métriques dérivées — règle de construction

- **xG Hockey Dynasty** : concevoir et entraîner un modèle indépendant avec des variables d'événement/coordonnées dont la réutilisation commerciale est explicitement autorisée. Ne pas réutiliser les coefficients, modèle ou valeurs xG propriétaires MoneyPuck, Evolving Hockey ou d'un fournisseur dont les droits ne sont pas clairs. Les xG PlayerWON peuvent être étudiés seulement comme analytics originales contrôlées par PlayerWON, avec attribution, mais leur provenance NHL tierce laisse une incertitude pour la distribution commerciale; ils ne sont pas une base garantie pour notre modèle.
- **GSAx Hockey Dynasty** : calcul propriétaire possible mathématiquement à partir de tirs cadrés et de probabilités xG autorisées; droits commerciaux de l'entrée xG et du feed de tirs doivent être confirmés avant intégration ou publication.
- **RAPM/GAR/impact** : calcul propriétaire possible à partir d'événements et de shifts autorisés, avec modèles et coefficients développés indépendamment. Ne pas copier les coefficients, tables, métriques ou sorties propriétaires d'Evolving Hockey. Les shifts PlayerWON ont des exports publics (depuis 2016-17 selon le Data Hub), mais la provenance NHL sous-jacente et les droits de stockage/redistribution restent à qualifier champ par champ.

Les données peuvent être téléchargées gratuitement; aucune intégration commerciale de données NHL tierces n'est déclarée faite sur la seule base de l'accès public. Attribution, date, URL, version et provenance doivent accompagner chaque import autorisé. Marques/logos NHL et équipes restent exclus sans licence distincte.

### Transactions officielles vérifiées

- 2026-11-22 — Montréal échange avec Anaheim un choix de 2e ronde 2028 (reçu dans l'échange Larkin) contre le choix de 2e ronde 2027 d'Anaheim (précédemment acquis de Detroit). Source: [communiqué Canadiens](https://www.nhl.com/canadiens/news/topic/personnel-moves/canadiens-acquire-forward-dylan-larkin-from-the-detroit-red-wings) et [NHL.com](https://www.nhl.com/news/dylan-larkin-traded-to-montreal-canadiens-from-detroit-red-wings).
- 2026-11-23 — Edmonton acquiert Austin Roest de Nashville contre James Stefan; communiqué des Oilers publié le 2026-11-24. Aucun choix/condition annoncé dans le communiqué. [Oilers](https://www.nhl.com/oilers/news/release-oilers-acquire-austin-roest-from-nashville) / [NHL Trade Tracker](https://www.nhl.com/news/2026-27-nhl-trades).

Le NHL Trade Tracker consulté est daté du 2026-11-24 et n'affiche pas de transaction plus récente; les recherches des communiqués officiels d'équipe n'ont pas permis de confirmer un échange ultérieur au 2026-11-30. Ce constat reste limité par la date de mise à jour visible du tracker. L'historique indépendant `data/transactions/real-history-2026-27.json` a été mis à jour le 2026-11-30 sur cette branche. Aucune effectif, contrat, propriété de choix actif ou sauvegarde Dynasty n'a été modifié.

---

## Addendum de veille — 7 décembre 2026

Cette revue ajoute les changements vérifiés depuis le rapport du 30 novembre 2026. Elle ne vaut pas validation juridique des droits détenus par les sources amont.

### Nouvelle qualification : SportsDataverse NHL data

Dépôt de données : https://github.com/sportsdataverse/fastRhockey-nhl-data  
Licence publiée : https://github.com/sportsdataverse/fastRhockey-nhl-data/blob/main/LICENSE.md  
README et provenance : https://github.com/sportsdataverse/fastRhockey-nhl-data

Le dépôt **fastRhockey-nhl-data** distingue explicitement les données compilées du logiciel fastRhockey. Sa licence de données publiée est **CC BY 4.0**, qui permet en principe partage, adaptation et usage commercial sans frais, sous réserve de l'attribution et des autres conditions CC BY 4.0. Ce n'est donc pas une licence MIT pour les données. La licence MIT concerne le code du logiciel fastRhockey séparément.

Le README décrit une chaîne qui part de fastRhockey-nhl-raw, traite des JSON NHL, puis publie des jeux play-by-play complets/légers, boxscores, rosters et calendriers via les releases SportsDataverse. Les releases sont téléchargeables publiquement. Le dépôt documente une automatisation de collecte et de publication; cela ne prouve pas que chaque collecte amont est autorisée pour toute réutilisation commerciale.

**Décision : commercialement réutilisable sans frais pour les droits effectivement détenus par SportsDataverse sous CC BY 4.0, mais PAS encore approuvé comme source commerciale NHL sans réserve.** Le texte du dépôt précise lui-même que la licence ne donne pas les droits détenus par des tiers, notamment ligues/équipes, noms/logos et fournisseurs, et exclut les cotes. La provenance brute NHL et les conditions applicables aux feeds amont doivent donc être vérifiées séparément avant stockage/intégration. Ne pas assimiler la licence CC BY 4.0 du dépôt à une licence commerciale NHL.

- Accès public : oui.
- Export téléchargeable : releases GitHub, formats et couverture selon dataset/release.
- Licence du code : MIT pour le code fastRhockey concerné; à vérifier dépôt par dépôt.
- Licence des données compilées : CC BY 4.0 sur fastRhockey-nhl-data.
- Usage commercial gratuit : oui pour les droits SportsDataverse couverts par CC BY 4.0; incertain pour droits NHL/tiers.
- Provenance tierce : oui, pipeline construit à partir de flux/données externes.
- Métriques dérivées : adaptations/calculs permis par CC BY 4.0 sur les éléments couverts; aucune permission tierce additionnelle n'est créée.
- Stockage/rétention : CC BY 4.0 permet la conservation des copies licites sous ses conditions; provenance amont toujours à qualifier.
- Redistribution : possible avec attribution, lien licence et indication des modifications.
- Attribution : obligatoire.
- Automatisation : le dépôt décrit une pipeline quotidienne; réutiliser seulement les releases et modalités d'accès publiées, sans contourner de protections.
- Marques/logos : non accordés par la licence du dataset.

### Matrice actualisée des sources

| Source | Accès/export | Code | Données | Commercial gratuit | Décision |
|---|---|---|---|---|---|
| PlayerWON | Pages et CSV fournis | N/A | Permission PlayerWON sur ses créations/analyses | Oui pour les droits contrôlés par PlayerWON; tiers exclus | **Incertain par champ** tant que provenance NHL/tiers pas résolue |
| fastRhockey (logiciel) | Code public | MIT | Ne couvre pas les réponses API | Oui pour le code selon MIT | **Outil approuvé**, pas une licence de données |
| SportsDataverse fastRhockey-nhl-data | Releases publiques | Code séparé | CC BY 4.0 | Oui pour droits SportsDataverse; tiers non couverts | **Conditionnel**, pas d'import NHL commercial tant que source amont non clarifiée |
| opensport/hockey.db | Fixtures publiques anciennes | Déclaration domaine public | Domaine public déclaré | Oui pour contenu contrôlé par dépôt | **Approuvé pour son contenu ancien**, faible utilité actuelle |
| ehlersio/nhl-contracts | Releases CSV/JSON/Parquet publiques | MIT | CC0 1.0 déclaré | Oui pour les données couvertes par CC0 | **Priorité contrats**, audit provenance par ligne |
| MoneyPuck / Evolving Hockey / NHL-EDGE commercial / EliteProspects / Sportradar / Stats Perform / HockeyTech commercial | Variable | Variable | Restrictions ou droits insuffisamment établis | Non confirmé gratuitement | **Exclus**, aucune dépense ni demande de devis |

### Contrats : limites supplémentaires de nhl-contracts

Le README actuel annonce des fichiers de release CSV, JSON et Parquet, un accès HTTP sans clé à l'API miroir, et un dataset CC0 1.0 distinct du code MIT. Il décrit aussi des niveaux de provenance A à E : communiqués d'équipes, articles NHL.com, fil ESPN, publications publiques PuckPedia/citations d'insiders et anciennes pages CapFriendly archivées. La déclaration CC0 du dépôt ne doit pas être interprétée comme une garantie que les droits de chaque document source tiers sont transférés. Conserver la tier, l'URL de source, les conflits et les incertitudes; ne pas republier les documents sources eux-mêmes. L'API miroir n'est pas nécessaire à l'intégration : les releases publiques suffisent et évitent de créer une dépendance de service.

### Métriques Hockey Dynasty

- **xG propriétaire** : techniquement calculable avec des tirs/événements dont la conservation et l'usage commercial sont établis. Ne pas réutiliser les valeurs xG, paramètres ou modèles PlayerWON/MoneyPuck/Evolving Hockey comme coefficients d'entraînement sans droit explicite.
- **GSAx propriétaire** : possible si le xG est HD-original et que les tirs, buts et arrêts sous-jacents sont licenciés pour cet usage.
- **HD-RAPM / HD-GAR** : possible à partir de shifts, événements, temps de glace et identifiants autorisés; les concepts mathématiques généraux peuvent être implémentés indépendamment. Ne pas copier les tables, coefficients, pondérations ou résultats propriétaires Evolving Hockey.
- Aucun résultat de métrique ne doit être présenté comme commercialement autorisé si ses données d'entrée ne le sont pas. Garder une fiche de provenance et licence par champ et par saison.

### Transactions confirmées depuis le rapport du 30 novembre

**4 décembre 2026 — Nashville Predators / Winnipeg Jets :**
Nashville acquiert l'attaquant Nino Niederreiter de Winnipeg en échange du défenseur Ilya Lyubushkin. Winnipeg retient 31,43 % du contrat de Niederreiter. Aucun choix de repêchage ni autre condition n'est indiqué dans les communiqués officiels consultés.

Sources officielles :
- NHL Trade Tracker : https://www.nhl.com/news/2026-27-nhl-trades
- Winnipeg Jets : https://www.nhl.com/jets/news/topic/media/niederreiter-traded-to-predators
- Nashville Predators : https://www.nhl.com/predators/news/predators-acquire-nino-niederreiter-from-jets-2026-12-04

L'historique JSON indépendant est actualisé avec cette transaction. Aucun effectif, contrat de roster, choix actif ou sauvegarde Dynasty n'a été modifié.

### Prochaine étape gratuite

1. Continuer à qualifier les champs PlayerWON et les entrées amont des releases SportsDataverse, sans importer les données NHL commerciales tant que les droits ne sont pas établis.
2. Vérifier les tiers A–E de nhl-contracts et conserver les références sans redistribuer les documents sources.
3. Construire les modèles HD à partir de données dont chaque champ possède une preuve de licence commerciale et de rétention.
4. À la prochaine veille, comparer les nouvelles lignes du Trade Tracker aux transactions déjà présentes dans le JSON et ne consigner que les échanges officiels nouveaux.


## Vérification hebdomadaire — 14 décembre 2026

### Changements et décisions sur les sources

- **PlayerWON** — politique officielle mise à jour le 13 novembre 2026 : téléchargement, analyse, adaptation et partage gratuits des datasets créés par PlayerWON et de ses analyses originales, y compris analyse commerciale. Attribution publique détaillée requise. La politique exclut explicitement les droits tiers, photos, logos et marques; les CSV issus de flux NHL ou de fournisseurs externes ne sont donc pas autorisés en bloc. Statut : `third_party_rights_unclear` pour les champs NHL tiers; usage commercial confirmé uniquement pour les éléments dont PlayerWON contrôle effectivement les droits. CSV proposés directement; privilégier les exports fournis plutôt que le scraping. Conservation et redistribution : la politique permet le partage des datasets PlayerWON créés, mais pas des éléments tiers non couverts.
- **fastRhockey-nhl-data / SportsDataverse** — le dépôt de données consulté déclare les données compilées sous CC BY 4.0; son fichier DATA-USE précise que cette licence couvre le travail propre de compilation, collecte, nettoyage, jointure et modélisation de SportsDataverse, mais ne remplace pas les conditions des fournisseurs amont (notamment ESPN, NHL, etc.) et ne couvre pas logos, noms de ligues/équipes ou cotes. Le code de ce dépôt est MIT. Statut : code commercial gratuit confirmé; droits commerciaux des données sources tierces incertains. Exports/release assets publics; attribution CC BY 4.0 requise pour la contribution SportsDataverse. L'automatisation utilisée par le projet ne constitue pas une permission de contourner les conditions amont; aucun scraping additionnel n'est autorisé par cette licence.
- **opensport/hockey.db** — déclaration domaine public pour schéma, données et scripts; accès et fixtures téléchargeables publiquement, mais couverture ancienne (répertoire 2015-16). Statut commercial confirmé pour le contenu effectivement déclaré; provenance historique et actualité limitées. Aucun droit sur logos/marques tiers n'est créé.
- **ehlersio/nhl-contracts** — dépôt public : données CC0 1.0, code MIT, fichiers et chargeurs accessibles. Chaque affirmation est reliée à une source et à un niveau de confiance; le dépôt décrit des collecteurs provenant notamment de pages NHL, ESPN, PuckPedia, Reddit et Internet Archive. CC0 s'applique au dataset déclaré, mais ne confère pas automatiquement les droits sur les publications originales citées. Usage commercial gratuit du dataset déclaré confirmé sous CC0; conserver les références, dates, preuves et niveaux de confiance; ne pas redistribuer les documents sources tiers eux-mêmes.
- **MoneyPuck, Evolving Hockey, NHL/NHL EDGE, EliteProspects, Sportradar, Stats Perform et HockeyTech** — aucun changement de conditions publié confirmant les droits commerciaux complets et gratuits n'a été établi lors de cette vérification. Maintenus exclus du pipeline commercial zéro dollar.

### Calculs propriétaires

xG, GSAx et métriques d'impact de type RAPM/GAR restent réalisables techniquement avec des méthodes et coefficients Hockey Dynasty indépendants. L'autorisation dépend toutefois des droits sur les observations d'entrée, les identifiants, les événements et les shifts, pas seulement de la possibilité mathématique de produire une métrique dérivée. Ne pas stocker/entraîner/afficher de métrique dérivée à partir d'un champ tiers tant que la licence amont ne permet pas clairement cet usage et sa conservation. Aucun modèle ni coefficient MoneyPuck/Evolving Hockey n'a été copié.

### Transactions officielles vérifiées

Le NHL Trade Tracker officiel, mis à jour le 13 décembre 2026, énumère les transactions du 10, 12 et 13 décembre ci-dessous. Les communiqués des clubs ont été vérifiés séparément. Les dates retenues dans l'historique sont les dates de transaction indiquées par le tracker; la date de publication peut être postérieure.

- **10 décembre 2026 — Buffalo / New York Rangers** : Buffalo acquiert le défenseur Braden Schneider; New York acquiert l'attaquant Ryan McLeod. Aucun choix ni condition supplémentaire dans les communiqués officiels consultés. Type : échange de joueurs.
- **12 décembre 2026 — Los Angeles / Philadelphia** : Los Angeles acquiert l'attaquant Riley Thompson et un choix de 4e ronde 2027; Philadelphia acquiert le gardien Erik Portillo et un choix de 5e ronde 2027. Le communiqué des Flyers précise que leur 4e ronde transférée avait été acquise de Florida. Type : échange de joueurs et choix. Aucune autre condition publiée.
- **13 décembre 2026 — New York Rangers / Anaheim** : New York acquiert l'attaquant Yegor Sidorov; Anaheim acquiert l'attaquant Dylan Roobroeck. Aucun choix ni condition supplémentaire annoncé. Type : échange de joueurs.

Sources officielles :
- NHL Trade Tracker : https://www.nhl.com/news/topic/trade-coverage/2026-27-nhl-trades
- Rangers : https://www.nhl.com/rangers/news/topic/press-releases/rangers-acquire-yegor-sidorov-in-exchange-for-dylan-roobroeck
- Ducks : https://www.nhl.com/ducks/news/ducks-acquire-roobroeck-from-rangers-in-exchange-for-sidorov
- Kings : https://www.nhl.com/kings/news/topic/press-releases/la-kings-acquire-forward-riley-thompson-from-philadelphia-flyers
- Flyers : https://www.nhl.com/news/flyers-acquire-goaltender-erik-portillo-from-los-angeles
- Rangers : https://www.nhl.com/news/rangers-acquire-ryan-mcleod-in-exchange-for-braden-schneider
- Sabres : https://www.nhl.com/news/buffalo-sabres-trade-braden-schneider-ryan-mcleod

Aucun choix conditionnel n'a été ajouté lorsque les communiqués n'en indiquent pas. Aucun effectif actif, contrat, choix actif ou sauvegarde Dynasty n'a été modifié par cette mise à jour d'historique.

### Statut de cette vérification

Aucun fournisseur n'a été contacté; aucun abonnement, essai, achat, devis ou frais n'a été engagé. Aucune autorisation nouvelle n'a été obtenue au-delà des licences publiées citées ci-dessus. Prochaine étape gratuite : auditer précisément les champs d'entrée PlayerWON et les endpoints fastRhockey, puis ne marquer `commercial_free_confirmed` que les champs dont les droits amont, dérivés, affichage et rétention sont documentés.



---

## Vérification hebdomadaire — 21 décembre 2026

### Sources gratuites : changements et statut

Les pages originales ont été relues. Aucun droit nouveau n'a été accordé par contact fournisseur; aucune source payante, offre, essai ou devis n'a été utilisé.

| Source | Accès et exports | Code / données | Commercial, dérivés, stockage et redistribution | Décision |
|---|---|---|---|---|
| [PlayerWON — Data Use & Citation](https://www.playerwon.ca/data-use/) | Data Hub public; CSV fournis pour les jeux de données disponibles. Préférer les exports directs aux requêtes répétées. | La politique ne présente pas une licence logicielle générale; elle accorde une permission de réutilisation sur les datasets créés et analyses originales contrôlés par PlayerWON. | Téléchargement, analyse, adaptation et partage gratuits, y compris analyse commerciale, pour le contenu contrôlé par PlayerWON. Attribution publique avec titre, URL, date d'accès, saisons/filtres et description des modifications. La politique exclut expressément les droits tiers, photos, logos, marques et conditions des fournisseurs amont. Elle recommande de conserver une copie de travail pour reproductibilité, mais ne clarifie pas tous les droits commerciaux de conservation/redistribution des champs NHL sous-jacents. | **Incertain par champ**; commercial gratuit confirmé seulement pour les droits contrôlés par PlayerWON. |
| [fastRhockey-nhl-data](https://github.com/sportsdataverse/fastRhockey-nhl-data) et [DATA-USE](https://github.com/sportsdataverse/sportsdataverse-data/blob/main/DATA-USE.md) | Dépôts et assets de releases publics; loaders et téléchargements disponibles. | Code fastRhockey MIT; données compilées SportsDataverse CC BY 4.0. Ce sont deux licences distinctes. | CC BY 4.0 permet de partager/adapter commercialement la contribution propre de SportsDataverse avec attribution et indication des modifications. La déclaration DATA-USE dit explicitement que les conditions des fournisseurs amont s'appliquent séparément et que SportsDataverse ne peut pas accorder les droits NHL/ESPN, noms/logos ou autres tiers. Elle recommande les releases/loaders plutôt que le scraping, le cache des téléchargements et le partage de métriques dérivées avec attribution; elle déconseille de réhéberger les copies bulk. | **Incertain pour les données NHL amont**; code commercial gratuit confirmé. Ne pas traiter CC BY 4.0 comme une autorisation commerciale NHL. |
| [opensport/hockey.db](https://github.com/opensport/hockey.db) | Dépôt public et fixtures texte téléchargeables. | README déclare schéma, données et scripts domaine public. | Réutilisation commerciale sans restriction déclarée pour les éléments du dépôt. Peu de données et couverture historique notamment 2015-16; aucune garantie de mise à jour. Marques/logos tiers non accordés par cette déclaration. | **Gratuit commercial confirmé pour le contenu déclaré**, seulement utile en tests/historique. |
| [ehlersio/nhl-contracts](https://github.com/ehlersio/nhl-contracts) | Dépôt public; CSV, JSON et Parquet annoncés dans les releases; API miroir publique sans clé décrite par le README. | Code MIT; dataset CC0 1.0 déclaré. | Dataset déclaré CC0, donc usage commercial, conservation, adaptation et redistribution sans attribution obligatoire au titre de CC0; attribution et provenance restent recommandées. Les sources amont citées (communiqués, NHL.com, ESPN, posts secondaires et archives) conservent leurs propres droits; CC0 du compilateur ne transfère pas les droits sur les documents originaux, logos ou marques. Automatisation du pipeline documentée dans le dépôt, mais cela ne constitue pas une licence des sources tierces. | **Gratuit commercial confirmé pour le dataset déclaré**, audit par ligne et conservation des références obligatoires pour la qualité. |
| MoneyPuck, Evolving Hockey, NHL/NHL EDGE commercial, EliteProspects, Sportradar, Stats Perform, HockeyTech commercial | Accès public partiel ou payant selon source. | Licences variables. | Aucun droit commercial gratuit complet nouvellement confirmé. | **Exclus / non commercial seulement** selon les réserves historiques. |

### xG, GSAx et métriques d'impact

- **xG Hockey Dynasty** : développer et entraîner un modèle original uniquement sur des événements de tirs, coordonnées, situations et identifiants dont les droits commerciaux, de conservation et d'utilisation dérivée sont établis. Les xG originaux PlayerWON peuvent être analysés commercialement dans la portée de ses droits, mais ne doivent pas être pris comme données d'entraînement ou redistribués si la provenance NHL sous-jacente n'est pas clarifiée.
- **GSAx Hockey Dynasty** : calcul possible avec un modèle HD indépendant et des tirs/arrêts légalement utilisables. Les droits sur les données d'entrée et la conservation des historiques sont des prérequis.
- **HD-RAPM / HD-GAR** : calcul possible avec une méthode indépendante à partir d'événements, shifts, temps de glace et identifiants autorisés. CC BY 4.0 couvre les contributions SportsDataverse, mais pas les droits NHL amont. Ne pas copier les modèles, valeurs ou coefficients propriétaires MoneyPuck/Evolving Hockey.
- **Stockage et automatisation** : employer les exports directs et mécanismes documentés; aucun scraping de pages, contournement de protections ou appels intensifs. Conserver dates, versions, empreintes et preuves de licence des seules données autorisées.

### Transactions NHL confirmées depuis le rapport du 14 décembre

Le [NHL Trade Tracker officiel](https://www.nhl.com/news/topic/trade-coverage/2026-27-nhl-trades), consulté le 21 décembre, affiche deux nouvelles transactions datées du 16 décembre. Les communiqués officiels des clubs ont été vérifiés séparément.

1. **16 décembre 2026 — Edmonton Oilers / Pittsburgh Penguins** : Pittsburgh acquiert l'attaquant Brady Stonehouse d'Edmonton contre l'attaquant Justin Brazeau. Type : échange de joueurs. Aucun choix ni condition supplémentaire indiqué.
   - [NHL Trade Tracker](https://www.nhl.com/news/2026-27-nhl-trades)
   - [Communiqué Pittsburgh](https://www.nhl.com/penguins/news/penguins-acquire-forward-brady-stonehouse-from-edmonton-in-exchange-for-justin-brazeau)
   - [Communiqué Edmonton](https://www.nhl.com/oilers/news/release-oilers-acquire-justin-brazeau-from-penguins)

2. **16 décembre 2026 — Vancouver Canucks / New York Rangers** : New York acquiert le défenseur Victor Mancini contre le défenseur Vincent Iorio et un choix conditionnel de 6e ronde 2027. Type : échange de joueurs et choix. La condition n'est pas détaillée dans les communiqués consultés; aucune condition supplémentaire n'est inventée.
   - [NHL Trade Tracker](https://www.nhl.com/news/2026-27-nhl-trades)
   - [Communiqué Rangers](https://www.nhl.com/rangers/news/rangers-acquire-victor-mancini-in-exchange-for-vincent-iorio-and-conditional-sixth-round-draft-pick-in-2027-draft)
   - [Communiqué Vancouver](https://www.nhl.com/canucks/news/canucks-acquire-vincent-iorio-and-a-sixth-round-pick-from-the-new-york-rangers)

Le flux des nouvelles d'équipes consulté comporte aussi des mouvements de joueurs sous forme de réclamations au ballottage; ceux-ci ne sont pas ajoutés au fichier des échanges. Aucun autre échange confirmé après le 16 décembre n'apparaît dans le tracker consulté au 21 décembre.

L'historique indépendant `data/transactions/real-history-2026-27.json` a été actualisé sur `ratings/gm-connected-methodology-v1` avec ces deux entrées. Les conditions du choix de 6e ronde restent non précisées. Aucun effectif, contrat, choix actif ou sauvegarde Dynasty n'a été modifié.

### Limites et prochaines étapes gratuites

1. Continuer l'audit par endpoint et champ des données SportsDataverse pour les droits des fournisseurs amont.
2. Auditer les exports PlayerWON individuels et documenter leur provenance, plutôt que d'approuver le Data Hub globalement.
3. Garder les contrats CC0 avec source, tier, date et niveau de confiance; ne pas redistribuer les documents sources tiers.
4. Ne faire passer les champs au statut `commercial_free_confirmed` que lorsque les droits commerciaux, dérivés, affichage, conservation et automatisation sont suffisamment établis.
5. Aucun droit nouveau, aucune intégration de données et aucun contact fournisseur ne sont affirmés dans ce rapport.

## Vérification hebdomadaire — 2026-12-28

### Résultat des licences et sources

- **PlayerWON** — la page officielle *Data use & citation*, mise à jour le 2026-11-13, autorise explicitement le téléchargement, l'analyse, l'adaptation et le partage commercial des datasets créés par PlayerWON et de ses analyses originales, avec attribution des publications et conservation de cette attribution lors d'une redistribution. Elle précise expressément que les droits NHL, fournisseurs d'odds, photos, logos et marques tiers ne sont pas accordés. Les CSV fournis sont préférables à la collecte répétée des pages de prévisualisation. Conclusion : droit commercial gratuit confirmé uniquement pour les éléments dont PlayerWON contrôle les droits; provenance tierce à qualifier par champ. La page ne fixe pas de durée générale de rétention, donc ne pas interpréter sa recommandation de conserver une copie de recherche comme une licence de stockage illimitée de données tierces.
  Source : https://www.playerwon.ca/data-use/

- **fastRhockey-nhl-data / SportsDataverse** — code MIT pour le code du dépôt; données compilées CC BY 4.0 pour les droits propres à SportsDataverse. Le fichier DATA-USE.md précise que les droits des fournisseurs amont (notamment NHL/ESPN), noms, logos et marques ne sont pas accordés par CC BY 4.0. Il autorise le stockage et l'analyse pour recherche privée; pour les produits payants, l'affichage public ou le trading, il renvoie à l'analyse des conditions des fournisseurs amont. Il recommande les assets de release et les loaders, le cache, l'enregistrement de l'heure de mise à jour et du digest; il recommande de partager les métriques dérivées avec attribution et de lier les releases plutôt que de réhéberger des copies massives. Conclusion : code commercial gratuit confirmé; droit commercial gratuit des données NHL complètes non confirmé. L'accès public et les exports de release existent, mais ne règlent pas les droits amont.
  Sources : https://github.com/sportsdataverse/fastRhockey-nhl-data
  https://github.com/sportsdataverse/sportsdataverse-data/blob/main/DATA-USE.md

- **opensport/hockey.db** — le dépôt déclare son schéma, ses données et scripts dans le domaine public; fixtures visibles principalement pour 2015-16. Conclusion : réutilisation commerciale gratuite déclarée pour ce contenu, mais faible fraîcheur et couverture. Aucune marque/logo tiers ne doit être présumé couvert.
  Source : https://github.com/opensport/hockey.db

- **ehlersio/nhl-contracts** — CC0 1.0 déclaré pour le dataset et MIT pour le code; exports CSV, JSON et Parquet, ainsi qu'un accès HTTP public sans clé, sont documentés. Le dépôt distingue les sources officielles de clubs/NHL des tiers et des archives historiques; ses niveaux D/E incluent notamment des informations d'agents ou de bases secondaires et des archives CapFriendly. Le statut CC0 déclaré du dataset ne donne pas automatiquement les droits sur les documents sources, marques ou logos. Les champs provenant de tiers doivent rester identifiés et ne pas être traités comme des faits officiels sans validation. Le README documente des collecteurs automatisés, dont des flux et API non documentés; ne pas réutiliser une automatisation amont sans vérifier les conditions applicables.
  Source : https://github.com/ehlersio/nhl-contracts

### Modèles dérivés

- xG propriétaire : techniquement calculable à partir d'événements de tirs et de variables de contexte dont les droits de stockage, entraînement et exploitation sont établis. Les exports de tirs PlayerWON ou les données SportsDataverse ne sont pas automatiquement libérés des droits des fournisseurs amont.
- GSAx propriétaire : calcul possible à partir d'un xG HD indépendant et de résultats de tirs/arrêts autorisés.
- RAPM/GAR propriétaire : calcul possible à partir de shifts, événements, temps de glace et identifiants autorisés; les coefficients, variables, entraînement et validation doivent être propres à Hockey Dynasty.
- Aucun modèle, donnée, valeur ou coefficient propriétaire de MoneyPuck ou Evolving Hockey n'est repris. Les métriques dérivées ne suppriment pas les restrictions attachées aux données sources.

### Sources additionnelles examinées

Le dépôt hockey-skills de sports-data-hq publie du code MIT et des guides, mais son accès de données live via PuckAPI consomme des crédits; il ne constitue donc pas une source de données gratuite zéro dollar pour le pipeline. Les guides peuvent être étudiés comme documentation, sans connecter le service payant.
Source : https://github.com/sports-data-hq/hockey-skills

### Transactions NHL

Le NHL Trade Tracker officiel, daté du 2026-12-17, a été relu le 2026-12-28. Il affiche toujours les dernières transactions au 2026-12-16 : Stonehouse contre Brazeau, et Mancini contre Iorio plus un choix conditionnel de 6e ronde 2027. Les communiqués officiels des équipes ne révèlent aucune nouvelle transaction confirmée après le rapport précédent. La condition du choix de 6e ronde reste non précisée. Le gel des transactions annoncé jusqu'au 2026-12-28 à 12 h 01 heure locale est terminé, mais aucune nouvelle transaction n'a été confirmée dans les pages officielles consultées ce jour.

NHL Trade Tracker : https://www.nhl.com/news/2026-27-nhl-trades
Source NHL PR sur le gel : https://media.nhl.com/public/news/20288

Aucune nouvelle entrée n'est ajoutée à data/transactions/real-history-2026-27.json lors de cette vérification : les 9 transactions déjà présentes restent inchangées. Aucun effectif, contrat, choix actif ou fichier de sauvegarde Dynasty n'est modifié.

### Décision et prochaine étape

Aucun changement de statut juridique global depuis le rapport précédent. La piste la plus utile reste l'analyse champ par champ des sources PlayerWON et des droits amont SportsDataverse. Ne qualifier comme commercialement intégrable que les données dont les droits de collecte, conservation, calcul dérivé, affichage, redistribution et automatisation sont explicitement établis. Aucun fournisseur contacté; aucun frais, abonnement ou essai payant.
