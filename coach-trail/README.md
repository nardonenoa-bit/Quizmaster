# Coach Trail · Noa

Dashboard de coaching trail. Un seul fichier : `index.html`. Aucune installation.

## Lancer

Ouvrir `index.html` dans un navigateur. Ou servir le dossier :

```
npx http-server coach-trail
```

## Onglets

- **Tableau de bord** : comptes à rebours des deux prochaines courses objectifs, volume km et D+ planifié vs réalisé, mot du coach, séances de la semaine, aujourd'hui et demain, activités Strava, chaussures.
- **Plan** : saison 2026 (S35 à S48) et saison 2027 (S49 2026 à S25 2027 : hiver force et VO2, Cabornis, Mathusalem, Marathon du Mont-Blanc), séance par jour avec type, km, D+, FC, allure, note. Mode édition : km et D+ prévus, km et D+ réels, note, case fait, glisser-déposer (flèches sur mobile).
- **Calendrier** : saison 2026 (août à novembre) ou 2027 (décembre à juin), couleur par type, totaux hebdo planifié / réalisé, courses incluses.
- **Parcours** : découpage par ravitos ou par dénivelé (montées, descentes, roulant), allures modifiables par tronçon. Mathusalem (trace officielle Trace de Trail, plan à temps cible), Cabornis et MMB (fiche course, GPX à importer), Sainté-Lyon (trace officielle), UTBV, Drutel, Trail de la Mine, Monteynard. Tronçons, D+ cumulé, stratégie UTBV avec temps cible réglable. Import GPX.
- **Guide accompagnateurs** (onglet Parcours, Sainté-Lyon) : points accessibles ou interdits, accès et parkings du guide officiel 2026, heure de passage selon ton plan, liens LiveTrail et itinéraire.
- **Zones & allures** : zones FC, allures, zones Strava, prévisions, calculateur km-effort, Monteynard, nutrition.
- **Coach IA** : chat Claude avec toutes les données athlète dans le prompt système.

## Données

- Snapshot Strava du 5 octobre 2026 embarqué : activités depuis le 24 août, streams des 3 courses, km chaussures.
- Le foot est exclu du volume course à pied. Il apparaît à part.
- Bloc B (S42-S48) : proposition de coach, éditable.
- Saison 2027 : numéros de semaine continus en interne (S54 = semaine 1 de 2027), affichés en numéro ISO. Type de séance Renfo, validé automatiquement par une activité Strava de musculation.
- Cabornis 2027 : 23 km, environ 900 m D+ (site officiel, GPX publié la veille). Mathusalem : 33,45 km, 1322 m D+ (Trace de Trail 352450). MMB : 42 km, environ 2540 m D+.
- Profil UTBV schématique tant que le GPX n'est pas importé.

## Coach IA et synchro Strava

**Dans Claude (artefact publié) : aucune clé API.**
- Le coach passe par le compte Claude du lecteur (capacité `sample`).
- Strava passe par le connecteur Strava de claude.ai (capacité `mcp`). Activités et km chaussures se mettent à jour seuls.
- Le coach peut lire les activités et le détail d'une sortie via ce connecteur.
- Le coach connaît tous les parcours du dashboard (tronçons, D+, temps cibles) et lit leur profil km par km avec l'outil `parcours`.

**Hors de Claude (fichier ouvert localement) :** clé API Anthropic dans l'onglet Coach IA. Token Strava MCP facultatif. Les clés restent dans le `localStorage` et partent uniquement vers `api.anthropic.com`.

## Changer de compte

1. Onglet Zones & allures, carte « Sauvegarde et transfert » : **Exporter mes données** (fichier JSON).
2. Depuis l'autre compte : publier `index.html` comme artefact, en demandant à Claude de le publier avec les capacités `sample`, `mcp` (connecteur Strava : list_activities, get_gear, get_activity_performance), `db`, `user` et `downloads`. Ou ouvrir le fichier localement.
3. Même carte : **Importer une sauvegarde**, cliquer deux fois pour confirmer, choisir le fichier JSON.

## Persistance

Éditions du plan, GPX importés, synchro et chat : base privée de l'artefact (`db`, propre à chaque lecteur) dans Claude. Sinon `window.storage`, puis `localStorage`.
