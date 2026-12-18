# Post-mortem — ORE-2042 (split-brain)
1. Résumé : 18/12 ~11:07, VIP 192.168.56.100 ajoutée manuellement sur n2 (portée par n1) → split-brain, détecté 11:08:47, corrigé 11:12 sans redémarrage.
2. Impact : ~5 min, risque de réponses incohérentes selon la MAC résolue.
3. Chronologie : 11:07 injection (chronologie-j5.md) ; 11:08:47 alerte Split-brain (alerts.log) ; 
11:12:15 ip addr del sur n2 ; 11:12:17 Resolved (alerts.log).

4. Cause racine : cause déclenchante = ajout manuel de l'IP ; cause racine = pas de gestion du changement (modifs manuelles possibles, pas de drift control).
5 pourquoi : split-brain ← VIP sur 2 nœuds ← IP ajoutée à la main ← rien n'empêche les modifs manuelles ← pas de --check régulier ni qdevice.
5. Détection : Zabbix « Split-brain suspecté » 11:08:47, ~1 min après injection.
6. Bien/mal : bien = détection immédiate ; manqué = pas d'alerte préventive sur changement réseau.
7. Actions correctives : 1) interdire modifs manuelles (lead, cette semaine) 2) --check en cron quotidien (sysadmin, 1 semaine) 3) étudier qdevice (sysadmin, 2 semaines) 4) non technique : 
procédure « vérifier ip addr des 2 nœuds » ajoutée au runbook (équipe, immédiat).

8. Leçons : comparer toujours état déclaré (pcs) et état réel (ip addr / ip neigh) ; le code Ansible reste la seule source de vérité.
