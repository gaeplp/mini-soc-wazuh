# Bilan du Mini-SOC Wazuh

## Objectif et périmètre

Ce projet personnel met en place un laboratoire de détection et
d’investigation sur un réseau virtuel isolé. Il comprend un serveur Wazuh,
un endpoint Ubuntu `SOC-LINUX` et une VM `SOC-WIN11`.

Les tests décrits ici sont contrôlés et réalisés uniquement dans le
laboratoire.

## Résultats validés

| Domaine | Résultat | Référence |
|---|---|---|
| Supervision Linux | L’agent `soc-linux` a été observé actif dans Wazuh. | [Déploiement Linux](deploiement-soc-linux.md) |
| Échec SSH | Un échec isolé a déclenché la règle `5760`. | [Scénario 01](../scenarios/01-echecs-authentification.md) |
| SSH : échec puis réussite | Les règles `5760` et `5715` ont permis de reconstituer une séquence d’un échec suivi d’une réussite. | [Scénario 02](../scenarios/02-succes-apres-echecs.md) |
| Groupe privilégié | L’exécution de la commande d’ajout à `sudo` a été visible dans Wazuh ; le changement de groupe a été confirmé localement. | [Scénario 03](../scenarios/03-ajout-groupe-privilegie.md) |
| Intégrité des fichiers | La création et les modifications d’un fichier de test surveillé ont été détectées. | [Scénario 04](../scenarios/04-modification-fichier.md) |
| Analyse locale | L’outil Python/SQLite importe, liste et résume des alertes JSONL. Un premier extrait de 12 alertes sans champs SSH a produit deux rapprochements temporels. Un second extrait de 11 alertes SSH pseudonymisées, conservant le compte, l’IP et le port source, n’a retenu que la paire de 08:58 (6,003 s) ; celle de 08:17 a été écartée car les ports diffèrent. Les 9 tests automatisés passent. | [Outil Python/SQLite](outil-alertes-sqlite.md) |
| Supervision Windows | `SOC-WIN11` (agent `002`) a été observé `active` dans Wazuh et des alertes Windows ont été reçues, dont un événement `4624` de type `5` (service), associé à la règle Wazuh `60106`. | [Déploiement Windows](deploiement-soc-win11.md) |

## Limites

- Le test SSH « échec puis réussite » comporte **un seul échec** avant
  la réussite ; aucune corrélation automatique de plusieurs échecs
  suivis d’une réussite n’a été démontrée.
- L’alerte liée à l’ajout au groupe `sudo` montre l’exécution de la
  commande, mais pas à elle seule la réussite de la modification.
- L’alerte d’intégrité examinée n’identifie pas l’auteur du changement.
- `SOC-WAZUH` et `SOC-WIN11` ont fonctionné simultanément pendant
  l’essai, avec `SOC-LINUX` arrêté. Leur stabilité sous une charge
  prolongée n’a pas été évaluée. L’événement Windows `4624` examiné
  est de type `5` (service) : il ne démontre pas une connexion interactive.
- L’outil SQLite ne conserve qu’une sélection de champs des alertes
  Wazuh. Les extraits utilisés ne contiennent pas les identifiants
  d’événements Wazuh d’origine.
- Le rapprochement SSH est réalisé par l’outil Python, **pas par une
  règle de corrélation Wazuh**. Le premier extrait de 12 alertes,
  dépourvu de compte, d’IP et de port source, ne permettait que des
  rapprochements temporels sur le même agent.
- Le second extrait de 11 alertes conserve ces trois champs sous forme
  pseudonymisée : ils concordent pour la paire de 08:58, tandis que
  les ports diffèrent pour celle de 08:17. Ce recoupement renforce
  l’analyse de 08:58, mais ne démontre aucune compromission.

## Suites prioritaires

1. Évaluer la stabilité de `SOC-WAZUH` et `SOC-WIN11` sous une charge
représentative, sans présenter l’essai de démarrage conjoint comme
un test de charge.
2. Tester plusieurs échecs SSH rapprochés et vérifier si une alerte
   corrélée est produite.
3. Étudier une détection dédiée aux changements de groupes privilégiés
   et une source permettant d’attribuer les modifications de fichiers.
4. Mettre en pratique la [procédure de qualification des alertes SSH](procedure-triage-ssh.md), puis définir une réponse adaptée. La procédure est rédigée, mais son application systématique et une réponse automatique ne sont pas validées.


## Conclusion

Le laboratoire a permis de collecter et d’analyser plusieurs types
d’événements Linux, de conserver des preuves d’investigation et de
relier les observations à un registre de risques. La supervision des endpoints Linux et Windows a été vérifiée.Certaines capacités de corrélation et la stabilité sous charge prolongée restent des pistes d’amélioration, et non des résultats acquis.

