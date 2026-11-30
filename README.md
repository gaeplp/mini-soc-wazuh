# Mini-SOC Wazuh

## Présentation

Ce projet personnel est un laboratoire de supervision et d’investigation
de sécurité construit avec Hyper-V et Wazuh. Il associe des tests contrôlés
à une démarche simplifiée de gestion des risques.

Le projet est en cours : quatre scénarios ont été réalisés et documentés
sur Linux. Un outil Python/SQLite a été testé sur des données fictives et
sur un extrait minimisé de 12 alertes du laboratoire. La supervision de `SOC-WIN11` a également été validée : l’agent apparaît actif dans Wazuh et des alertes Windows ont été reçues.

## Architecture du laboratoire

- **Hôte :** Windows 11 avec Hyper-V, 16 Go de RAM.
- **SOC-WAZUH :** serveur Wazuh tout-en-un sous Ubuntu Server.
- **SOC-LINUX :** endpoint Ubuntu Server avec agent Wazuh actif.
- **SOC-WIN11 :** endpoint Windows 11 avec agent Wazuh actif et
  remontée d’alertes vérifiée.
- **Réseau :** commutateur virtuel isolé `SOC-LAB-INT`.

La mémoire de l’hôte limite les combinaisons de VM pouvant fonctionner
simultanément. Voir le [cadrage](docs/cadrage.md) et le
[plan de reprise de l’agent Windows](docs/plan-reprise-agent-win11.md).

## Scénarios réalisés sur SOC-LINUX

| Scénario | Résultat observé | Investigation |
|---|---|---|
| [01 — Échec SSH isolé](scenarios/01-echecs-authentification.md) | Échec détecté par Wazuh ; un événement isolé ne démontre pas une attaque par force brute. | [Investigation 01](investigations/01-echec-authentification-ssh.md) |
| [02 — Échec puis réussite SSH](scenarios/02-succes-apres-echecs.md) | Deux événements détectés séparément ; aucune alerte de corrélation automatique démontrée. | [Investigation 02](investigations/02-succes-apres-echecs.md) |
| [03 — Ajout au groupe sudo](scenarios/03-ajout-groupe-privilegie.md) | Commande privilégiée visible dans Wazuh ; changement de groupe confirmé par les vérifications locales. | [Investigation 03](investigations/03-ajout-groupe-privilegie.md) |
| [04 — Modification d’un fichier](scenarios/04-modification-fichier.md) | Création et modifications détectées par la surveillance d’intégrité ; auteur non établi par l’alerte examinée. | [Investigation 04](investigations/04-modification-fichier.md) |

Les risques associés et les limites des contrôles sont consignés dans le
[registre des risques](docs/registre-risques.md).

## État du projet

- [x] Architecture Hyper-V et réseau de laboratoire préparés
- [x] Serveur Wazuh installé et accessible
- [x] Agent Linux enrôlé et quatre scénarios documentés
- [x] Investigations associées aux quatre scénarios
- [x] Registre simplifié des risques
- [x] Enrôlement et remontée d’alertes de l’agent Windows à confirmer
- [x] Exploitation d’un extrait minimisé d’alertes avec Python et SQLite
- [x] Bilan rédigé dans le rapport final

## Outil Python et SQLite

L’outil importe des alertes JSONL dans SQLite, les liste et les résume
par règle. Il recherche aussi des séquences candidates « échec SSH puis
réussite ». Un premier extrait minimisé de 12 alertes, sans compte, IP
ni port source, a produit deux rapprochements temporels. Un second
extrait de 11 alertes SSH pseudonymisées a permis de comparer ces
champs : seule la paire de 08:58 a été retenue ; celle de 08:17 a été
écartée car les ports sources diffèrent. Neuf tests automatisés passent.
Ce traitement est réalisé par l’outil Python, pas par une règle de
corrélation Wazuh, et ne démontre aucune compromission.

La [documentation de l’outil Python/SQLite](docs/outil-alertes-sqlite.md)
présente son utilisation, ses tests et ses limites.

## Cadre éthique

Les tests sont réalisés uniquement dans un laboratoire personnel isolé,
sur des machines et des comptes autorisés. Les résultats documentent ce
qui a été effectivement observé, sans assimiler les tests à des incidents
réels. Aucun mot de passe ou autre secret ne doit être publié dans le dépôt.

## Bilan du projet

Le [bilan du Mini-SOC](docs/rapport-final.md) récapitule les résultats
validés, les limites des tests et les suites prioritaires. La supervision
Linux a été testée ; La supervision Linux et Windows a été vérifiée. La stabilité du fonctionnement simultané des VM sous charge prolongée reste à évaluer.
