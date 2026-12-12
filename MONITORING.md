# Suivi quotidien — hélicos VIGIE

Ce fichier est le journal persistant du contrôle quotidien du sous-système de
suivi des hélicos (Worker Cloudflare `helico-fleet-worker` → Supabase
`helico_fleet_positions` → proxy Vercel `vigie-proxy` `/api/helicopters`).

**Pourquoi ce fichier existe :** chaque exécution planifiée de ce contrôle tourne
dans une session Claude séparée, qui ne voit pas les journées précédentes. Ce
dépôt (`vigie-proxy`) est le seul endroit commun à toutes ces sessions et à
n'importe quel autre fil de travail sur ce code. Donc :

- **Avant un contrôle quotidien ou un chantier sur ce sous-système, lire ce
  fichier en premier** (section "État connu" + dernières entrées du journal).
- **Après chaque contrôle, ajouter une entrée** dans le journal ci-dessous
  (date, statut, chiffres clés, anomalie éventuelle) et committer/pusher sur
  `main`.
- Si une anomalie du journal est corrigée dans le code, mettre à jour la
  section "État connu" en conséquence.

## État connu (mis à jour au dernier contrôle)

- **Fonctionne** : Worker cron 5 min, upsert Supabase (rétention 7j, purge
  auto), proxy Vercel (zéro erreur runtime constatée), détections fiables du
  filtre (catégorie ADS-B `A7`, préfixes de type ICAO connus, préfixes de
  callsign connus).
- **Bug corrigé (21/11/2026, commit `7f892ab`)** : `callsign.startsWith('F-H')`
  et la plage hex `3c4000-3c7fff` étaient censés cibler les hélicos mais
  visaient en réalité tout le registre civil français/allemand général →
  faux positifs sur avions de ligne en croisière (A220, 737 MAX, A319/A320/
  A321neo). Remplacé par une règle plus stricte.
- **Bug ouvert (détecté le 09/12/2026, TOUJOURS non corrigé, reproduit en
  direct le 11/12/2026 07:24 UTC)** : dans `api/helicopters.js`, la branche de
  repli `if (!t) { ... }` classe comme hélico tout aéronef sans type ICAO
  connu (`t` vide) dès lors qu'il est au sol ou à basse altitude — **sans
  jamais vérifier le champ `category`**. Un avion gros-porteur au sol
  (catégorie `A3`+) sans `t` renseigné (ex. vol de livraison/essai) passe donc
  le filtre à tort. Vu le 09/12 : hex `7824a4` (`AIBBP10`, `A3`, au sol).
  Re-vu le 11/12 sur l'appel réel `/api/helicopters?lat=43.6047&lng=1.4442&dist=108` :
  hex `461f5c` (callsign `OHLWU`, catégorie `A5` = Heavy, au sol, squawk 7600
  nordo) et hex `3977db` (callsign `FWCGO`, catégorie `A5`, au sol) — aucun des
  deux n'est dans `aircraft_registry`, donc clairement pas des hélicos VIGIE.
  Toujours proche Toulouse-Blagnac (~3,5-4,3 nm du point de référence).
  → Piste de correctif : dans le repli, n'accepter que si `category` est vide/
  `A0`/absent ; exclure explicitement `A1`-`A5` même sans `t`.
- **Nouveau bug ouvert (détecté le 11/12/2026, non corrigé)** : dans
  `HELI_TYPES`, le préfixe `'H'` (nu, sans suffixe) est censé cibler des types
  hélico mais matche aussi tout type ICAO commençant par `H`, y compris des
  jets d'affaires à voilure fixe — ex. `H25B` (Hawker 800/800XP). Vu en direct
  le 11/12 à 07:24 UTC : hex `39bcf7`, immat `F-HPHX`, type `H25B`, catégorie
  `Inconnu` dans `aircraft_registry`, en croisière à FL360 / Mach 0.788 / 453 kt
  — remonté comme "hélico" alors qu'il s'agit clairement d'un avion à voilure
  fixe en croisière (même famille de régression que le bug F-H/plage hex
  allemande corrigé le 21/11, mais sur un autre axe : préfixe de type, pas de
  callsign/registration).
  → Piste de correctif : remplacer le préfixe nu `'H'` par des préfixes de
  type hélico réels et sans ambiguïté (ex. `H1`, `H2` ne suffit pas non plus —
  vérifier la liste des désignateurs ICAO hélico vs. jets d'affaires
  commençant par H, ou whitelister plutôt que préfixer).
- **Point aveugle opérationnel** : pas d'accès direct aux logs d'exécution du
  Worker Cloudflare depuis les sessions de contrôle. "Le Worker tourne" est
  déduit indirectement de `updated_at` dans `helico_fleet_positions`, qui
  reflète en fait "dernière fois que CET hélico a été vu en vol", pas
  "dernière exécution du cron". Un gros écart (nuit calme) n'est donc pas, à
  lui seul, la preuve d'une panne. Piste : heartbeat dédié indépendant des
  positions, ou exposer un health-check/les logs Cloudflare au contrôle.
- **Point aveugle opérationnel (nouveau, 12/12/2026)** : certaines sessions de
  contrôle n'ont pas d'accès réseau direct à `vigie-proxy-omega.vercel.app`
  (sandbox Vercel refusée par le classifieur auto-mode, `WebFetch` exigeant une
  approbation utilisateur indisponible en session planifiée automatique, accès
  shell direct bloqué par l'allowlist réseau de la session). Dans ce cas, se
  rabattre sur : `get_runtime_errors`/`get_runtime_logs` Vercel (erreurs
  runtime) + lecture du code déployé (`api/helicopters.js`, via le repo local
  ou `get_deployment_file_contents`) pour vérifier si les bugs connus sont
  toujours présents, plutôt que de conclure à tort à une impossibilité de
  contrôler le proxy.

## Autres pistes d'amélioration non encore codées

1. Exclure les catégories avion connues (`A1`-`A5`) dans le repli "type inconnu".
2. Exclusion géographique optionnelle autour des aéroports commerciaux à fort
   trafic gros-porteurs (Toulouse-Blagnac en tête).
3. Heartbeat explicite du Worker (table dédiée, timestamp à chaque cycle).
4. Health-check ou accès aux logs Cloudflare pour ce contrôle quotidien
   (→ en partie résolu le 11/12 : les logs d'invocations/sous-requêtes
   Cloudflare sont accessibles via le MCP Cloudflare, cf. journal du 11/12).
5. Tests de non-régression sur le filtre (cas figés : vol de ligne en
   croisière, hélico SAMU connu, avion gros-porteur au sol type inconnu,
   jet d'affaires type H25B en croisière).
6. Documenter dans le code le format `category`/`t` d'adsb.lol.
7. Revoir le préfixe nu `'H'` dans `HELI_TYPES` (trop large, matche les jets
   d'affaires Hawker type H25x) — cf. bug ouvert du 11/12 ci-dessus.

## Journal des contrôles

| Date | Statut | Chiffres clés | Anomalie |
| --- | --- | --- | --- |
| 2026-12-09 | Anomalie mineure | Supabase : 31 lignes, 5 maj/24h, dernière 2026-12-08 20:20 UTC. Proxy : 200 OK, 50 aéronefs vus, 1 retenu hélico. | Faux positif détecté (voir "État connu" ci-dessus) — non corrigé à ce jour. |
| 2026-12-11 | Anomalie | Supabase `helico_fleet_positions` : 29 lignes, 19 maj/24h, dernière maj 2026-12-11 04:05:12 UTC (normal — ce timestamp = dernière fois CET hélico vu en vol, pas un heartbeat ; cron Cloudflare confirmé actif en continu jusqu'à 07:20:03 via `events.workersInvocations`, 100% `success`, sous-requêtes adsb.lol/Supabase 100% 2xx). Proxy `/api/helicopters?...dist=108` : 200 OK, 54 aéronefs vus, **4 retenus hélico dont 3 faux positifs confirmés** : `461f5c`/OHLWU (cat. A5 Heavy, sol), `3977db`/FWCGO (cat. A5 Heavy, sol) — bug du 09/12 toujours non corrigé — et `39bcf7`/F-HPHX type H25B (Hawker 800, cat. Inconnu dans le registre) en croisière FL360/Mach 0.788 — **nouveau bug** (préfixe nu `'H'` dans `HELI_TYPES` trop large). Seul `706139` (sol, sans type ni catégorie) reste non tranché. | Filtre proxy toujours en régression sur deux axes distincts (voir "État connu"). Worker/Supabase OK. Recommandation : corriger le repli "type inconnu" (exclure A1-A5) et resserrer le préfixe `'H'` de `HELI_TYPES`. |
| 2026-12-12 | Anomalie connue (non régressée) | Supabase `helico_fleet_positions` : 35 lignes, 24 maj/24h, dernière maj 2026-12-12 06:05:04 UTC. Cron Cloudflare confirmé actif via `workersInvocationsAdaptive` jusqu'à 07:10:03 UTC inclus (créneaux de 5 min sans trou, 100% `success`, 0 erreur, 3-4 sous-requêtes par cycle) — l'écart de 66 min sur Supabase est normal (dernier hélico vu en vol, pas un heartbeat). Proxy Vercel : **pas d'appel HTTP live possible cette session** (sandbox Vercel refusée par le classifieur auto-mode, `WebFetch` sans approbation disponible en session planifiée, shell direct bloqué par l'allowlist réseau) — voir "Point aveugle opérationnel" ajouté ci-dessus. Repli : 0 erreur runtime Vercel sur `/api/helicopters` (24h), et lecture du code déployé (`api/helicopters.js`, inchangé depuis le commit `7f892ab` du 21/11). | Les deux bugs filtre connus du 09/12 et du 11/12 (repli "type inconnu" sans vérification de `category` ; préfixe nu `'H'` dans `HELI_TYPES` matchant les Hawker H25x) sont **toujours présents dans le code déployé** — non corrigés à ce jour. Recommandation inchangée, désormais répétée sur 3 jours de contrôle : corriger le repli (exclure A1-A5) et resserrer le préfixe `'H'`. |

<!--
Format d'entrée à ajouter en bas du tableau :
| YYYY-MM-DD | OK / Anomalie mineure / Anomalie | résumé chiffres | résumé anomalie ou "RAS" |
-->
