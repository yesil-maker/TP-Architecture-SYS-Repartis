Absence de données (nodata)

Question du client : Saurez-vous si la sonde elle-même s'arrête ?

Oui, Si l'agent Zabbix d'un noeud s'éteint, toutes les sondes de ce noeud n'emettent plus sans envoyer de message. 
Sans contrôle nodata, la supervision est aveugle.

Pour un service réparti, perdre la vision sur un noeud est presque aussi
grave que de perdre le noeud lui-même.

Le déclencheur nodata évite cela. Il se déclenche dès qu'aucune donnée n'arrive depuis plus de 2 minutes.

ITEM et DECLENCHEUR 

- ITEM: cluster-nodes-online sur n1 et n2 : Zabbix agent ; 30s d'intervalle
- DECLENCHEUR sur n1 et n2: nodata(/nX/cluster.nodes.online,2m)=1
- Sévérité = High : perte de la supervision = incident majeur,à traiter immédiatement 

PREUVE dans le docx.


