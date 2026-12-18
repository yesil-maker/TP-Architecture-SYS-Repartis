# Runbook d'astreinte — OreadeTrack (cluster oreade-ha)

## Alerte : VIP indisponible — sévérité Disaster
**Ce que ça veut dire** : la page http://192.168.56.100 ne répond plus depuis l'extérieur.
**Impact client probable** : service coupé.
**Premières vérifications** (dans l'ordre) :
1. `curl -s http://192.168.56.100/health` depuis adm → attendu : ok
2. `ssh ansible@n1 'sudo pcs status'` → attendu : groupe oreade_web Started sur un nœud
3. `ip neigh show 192.168.56.100` depuis le portable → attendu : une seule MAC
4. `ssh ansible@n1 'sudo ss -lntp | grep :80'` sur le nœud porteur → attendu : nginx écoute
**Actions autorisées** : `sudo pcs resource enable oreade_web` ; `sudo pcs resource move oreade_web <nœud>`
**À ne surtout pas faire** : ne pas redémarrer les VM, ne pas relancer nginx à la main sans comprendre
**Escalade** : formateur si non résolu en 15 min

## Alerte : Cluster dégradé — sévérité High
**Ce que ça veut dire** : un seul nœud en ligne (cluster.nodes.online = 1).
**Impact client probable** : dégradé (plus de redondance).
**Premières vérifications** :
1. `ssh ansible@n1 'sudo pcs status'` et `ssh ansible@n2 'sudo pcs status'` → qui est Offline ?
2. `ssh ansible@nX 'sudo systemctl status corosync pacemaker'` sur le nœud down
3. `ssh ansible@nX 'sudo journalctl -p err --since '-1h'`
**Actions autorisées** : relancer corosync/pacemaker sur le nœud down si le service est juste arrêté
**À ne surtout pas faire** : pas de redémarrage de VM avant d'avoir la cause
**Escalade** : formateur si le nœud ne revient pas en 15 min

## Alerte : Split-brain suspecté — sévérité Disaster
**Ce que ça veut dire** : les deux nœuds portent la VIP en même temps (somme = 2), ou plus personne (somme = 0).
**Impact client probable** : données incohérentes / service coupé.
**Premières vérifications** :
1. `zabbix_get -s 192.168.56.105 -k cluster.vip.local` et sur .106 → somme ?
2. `ip neigh show 192.168.56.100` depuis le portable → une ou deux MAC ?
3. `ssh ansible@n1 'sudo tcpdump -ni enp0s8 udp port 5405 -c 5'` → corosync se parle-t-il ?
4. `ssh ansible@n1 'sudo pcs quorum status'`
**Actions autorisées** : `sudo pcs resource disable oreade_web` sur le nœud fautif, rétablir le lien corosync
**À ne surtout pas faire** : JAMAIS de redémarrage de VM, ne pas laisser les deux VIP coexister
**Escalade** : formateur immédiatement

## Alerte : Sonde n1/n2 absente (nodata) — sévérité High
**Ce que ça veut dire** : l'agent Zabbix d'un nœud ne remonte plus de données depuis 2 min.
**Impact client probable** : perte de visibilité sur un nœud (le service peut encore tourner).
**Premières vérifications** :
1. `ssh ansible@nX 'sudo systemctl status zabbix-agent2'` → actif ?
2. `zabbix_get -s 192.168.56.10X -k system.uname` depuis adm → répond ?
3. `ssh ansible@nX 'sudo journalctl -u zabbix-agent2 -p err --since '-1h'`
**Actions autorisées** : `sudo systemctl restart zabbix-agent2` sur le nœud concerné
**À ne surtout pas faire** : ne pas toucher au serveur Zabbix
**Escalade** : formateur si l'agent ne repart pas
