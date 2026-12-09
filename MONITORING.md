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
- **Bug ouvert (détecté le 09/12/2026, non corrigé)** : dans `api/helicopters.js`,
  la branche de repli `if (!t) { ... }` (lignes ~60-63 au 09/12) classe comme
  hélico tout aéronef sans type ICAO connu (`t` vide) dès lors qu'il est au
  sol ou à basse altitude — **sans jamais vérifier le champ `category`**. Un
  avion gros-porteur au sol (catégorie `A3`+) sans `t` renseigné (ex. vol de
  livraison/essai) passe donc le filtre à tort. Vu concrètement le 09/12 :
  hex `7824a4`, callsign `AIBBP10`, catégorie `A3`, au sol, ~4,6 nm du point
  de référence (proche Toulouse-Blagnac, hub Airbus — beaucoup de gros-porteurs
  au sol/en essai, terrain propice à ce faux positif).
  → Piste de correctif : dans le repli, n'accepter que si `category` est vide/
  `A0`/absent ; exclure explicitement `A1`-`A5` même sans `t`.
- **Point aveugle opérationnel** : pas d'accès direct aux logs d'exécution du
  Worker Cloudflare depuis les sessions de contrôle. "Le Worker tourne" est
  déduit indirectement de `updated_at` dans `helico_fleet_positions`, qui
  reflète en fait "dernière fois que CET hélico a été vu en vol", pas
  "dernière exécution du cron". Un gros écart (nuit calme) n'est donc pas, à
  lui seul, la preuve d'une panne. Piste : heartbeat dédié indépendant des
  positions, ou exposer un health-check/les logs Cloudflare au contrôle.

## Autres pistes d'amélioration non encore codées

1. Exclure les catégories avion connues (`A1`-`A5`) dans le repli "type inconnu".
2. Exclusion géographique optionnelle autour des aéroports commerciaux à fort
   trafic gros-porteurs (Toulouse-Blagnac en tête).
3. Heartbeat explicite du Worker (table dédiée, timestamp à chaque cycle).
4. Health-check ou accès aux logs Cloudflare pour ce contrôle quotidien.
5. Tests de non-régression sur le filtre (cas figés : vol de ligne en
   croisière, hélico SAMU connu, avion gros-porteur au sol type inconnu).
6. Documenter dans le code le format `category`/`t` d'adsb.lol.

## Journal des contrôles

| Date | Statut | Chiffres clés | Anomalie |
| --- | --- | --- | --- |
| 2026-12-09 | Anomalie mineure | Supabase : 31 lignes, 5 maj/24h, dernière 2026-12-08 20:20 UTC. Proxy : 200 OK, 50 aéronefs vus, 1 retenu hélico. | Faux positif détecté (voir "État connu" ci-dessus) — non corrigé à ce jour. |

<!--
Format d'entrée à ajouter en bas du tableau :
| YYYY-MM-DD | OK / Anomalie mineure / Anomalie | résumé chiffres | résumé anomalie ou "RAS" |
-->
