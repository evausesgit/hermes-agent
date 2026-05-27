---
name: mon-super-agent-maintenance
description: "Maintenance opérationnelle des agents créés par le projet mon-super-agent : redémarrer les gateways, relancer les crons, vérifier statuts, et envoyer un message de disponibilité à tous les agents."
version: 1.0.0
author: Hermes Agent
metadata:
  hermes:
    tags: [mon-super-agent, hermes-profiles, gateways, cron, telegram, operations]
---

# Mon Super Agent — maintenance agents

Utiliser cette skill quand Eva dit quelque chose comme :

- « redémarre tous les agents »
- « donne-moi le statut de ces agents »
- « relance toutes les crontab/crontables des agents »
- « envoie un message à tous les agents pour dire qu’on a eu un problème technique et qu’on est de nouveau disponible »
- ou toute demande de maintenance globale liée au projet `mon-super-agent`.

## Contexte local

- Projet : `~/projects/mon-super-agent`
- Profils Hermes d’agents : `~/.hermes/profiles/agent-*`
- Certains profils/gateways peuvent avoir été créés par l’API `mon-super-agent` et devenir `root:root` si l’API tourne en root.
- Avant de conclure, vérifier qu’aucune gateway Hermes d’agent ne tourne en root.

## Commandes de diagnostic

Lister les profils :

```bash
hermes profile list
```

Voir les gateways d’agents :

```bash
ps -eo user,pid,ppid,cmd | grep -E '/hermes .*--profile agent-.*gateway run --replace' | grep -v grep | sort
```

Vérifier les permissions :

```bash
for d in ~/.hermes/profiles/agent-*; do stat -c '%U:%G %A %n' "$d"; done
```

Lister les crons de chaque agent :

```bash
for d in ~/.hermes/profiles/agent-*; do
  p="$(basename "$d")"
  echo "### $p"
  hermes --profile "$p" cron list --all 2>&1 | grep -E 'Name:|Schedule:|Next run:|Last run:|error:' || true
done
```

## Procédure : redémarrer tous les agents et donner leur statut

1. Identifier les gateways Hermes d’agents en cours :

```bash
ps -eo user,pid,ppid,cmd | grep -E '/hermes .*--profile agent-.*gateway run --replace' | grep -v grep | sort
```

2. Si des gateways d’agents tournent en `root`, les arrêter puis réparer les permissions :

```bash
sudo -n pkill -f '/hermes .*--profile agent-.*gateway run --replace' || true
sudo -n chown -R geekette:geekette ~/.hermes/profiles/agent-*
sudo -n chmod -R u+rwX,go-rwx ~/.hermes/profiles/agent-*
```

3. Redémarrer sous `geekette` les agents qui doivent tourner. Si le but est « tous les agents », redémarrer tous les profils `agent-*` existants, sauf si le contexte indique qu’un agent doit rester arrêté :

```bash
for d in ~/.hermes/profiles/agent-*; do
  p="$(basename "$d")"
  nohup hermes --profile "$p" gateway run --replace >"$d/logs/gateway-restart.out" 2>&1 &
done
```

Alternative depuis les outils Hermes : utiliser `terminal(background=true, command="hermes --profile <profile> gateway run --replace")` pour les profils à lancer.

4. Attendre quelques secondes, puis vérifier :

```bash
ps -eo user,pid,ppid,cmd | grep -E '/hermes .*--profile agent-.*gateway run --replace' | grep -v grep | sort
hermes profile list
```

5. Dans la réponse à Eva, donner :

- agents running
- agents stopped
- anomalies éventuelles
- présence ou absence de gateways root

## Procédure : relancer toutes les crontab/crontables des agents

1. Réparer d’abord les permissions, sinon les crons peuvent rester illisibles :

```bash
sudo -n chown -R geekette:geekette ~/.hermes/profiles/agent-*
sudo -n chmod -R u+rwX,go-rwx ~/.hermes/profiles/agent-*
```

2. Lister les crons par profil :

```bash
for d in ~/.hermes/profiles/agent-*; do
  p="$(basename "$d")"
  echo "### $p"
  hermes --profile "$p" cron list --all || true
done
```

3. Relancer les crons actifs des agents, sauf les rappels one-shot futurs si Eva n’a pas explicitement demandé de les envoyer maintenant. Pour relancer tous les jobs actifs non one-shot/futurs :

```bash
for d in ~/.hermes/profiles/agent-*; do
  p="$(basename "$d")"
  jobs="$d/cron/jobs.json"
  [ -r "$jobs" ] || continue
  python3 - <<PY
import json, pathlib
p = "$p"
jobs = json.loads(pathlib.Path("$jobs").read_text()).get("jobs", [])
for j in jobs:
    if j.get("enabled") is False:
        continue
    # Ne pas relancer automatiquement les rappels one-shot futurs sans demande explicite.
    sched = j.get("schedule") or {}
    if sched.get("kind") == "once" and not j.get("last_status") == "error":
        continue
    print(p, j.get("id"), j.get("name"))
PY
done
```

Puis lancer :

```bash
hermes --profile <profile> cron run <job_id>
```

4. Vérifier que la gateway du profil est running, sinon lancer :

```bash
hermes --profile <profile> gateway run --replace
```

5. Attendre les ticks scheduler et vérifier les statuts :

```bash
hermes --profile <profile> cron list --all
```

6. Réponse attendue : liste des crons relancés, `ok/error`, livraison éventuelle, et rappels non relancés volontairement.

## Procédure : envoyer un message à tous les agents

Quand Eva demande d’envoyer à tous les agents un message du type :

> Nous avons eu un problème technique et nous sommes de nouveau disponibles.

1. Identifier la méthode de messagerie correcte pour `mon-super-agent` dans `~/projects/mon-super-agent` avant d’envoyer. Rechercher les endpoints/scripts :

```bash
cd ~/projects/mon-super-agent
rg -n "sendMessage|message|broadcast|agent.*message|gateway|Telegram|WhatsApp" apps packages . --glob '!node_modules'
```

2. Identifier les agents destinataires depuis :

- la DB `~/projects/mon-super-agent/apps/api/data/agents.db` si elle contient les agents
- ou les profils `~/.hermes/profiles/agent-*`
- ou l’API locale du projet si elle est active

3. Ne pas inventer de destinataires. Vérifier les IDs/canaux avant envoi.

4. Envoyer le message via l’API officielle du projet si disponible. Sinon, utiliser le canal Hermes/gateway du profil seulement si le canal de livraison est clairement configuré.

5. Message par défaut en français :

```text
Bonjour, nous avons eu un problème technique temporaire. Le service est de nouveau disponible. Merci pour votre patience.
```

6. Après envoi, fournir à Eva :

- nombre d’agents destinataires
- message envoyé
- succès/échec par agent
- éventuels agents ignorés faute de canal clair

## Points de vigilance

- Ne pas laisser de gateways `agent-*` tourner en root.
- Ne pas relancer des rappels one-shot futurs sans demande explicite.
- Après `cron run`, attendre le prochain tick scheduler avant de conclure.
- `cron status` peut donner un faux sentiment de gateway active si un autre profil a une gateway running ; vérifier les `gateway.pid`/process par profil.
- Si un fichier `jobs.json` redevient `root:root`, une gateway ou un process parent tourne encore en root.
