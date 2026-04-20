# Projet GLPI & Monitoring

## Présentation du projet

Ce projet met en place une infrastructure complète de gestion de parc informatique et de monitoring, basée sur GLPI, Prometheus, Grafana et cAdvisor, orchestrée avec Docker Compose.

**Remarque importante :**
Pour le déploiement de GLPI, nous avons utilisé MySQL (MariaDB) à la place de PostgreSQL. En effet, les images Docker proposées par le sujet du TP ne sont pas compatibles avec PostgreSQL pour GLPI (problèmes de support ou d’intégration). MariaDB est donc utilisé comme base de données principale pour GLPI dans cette stack.

L’ensemble des services (GLPI, MariaDB, Prometheus, Grafana, cAdvisor) sont déployés dans des conteneurs Docker sur un même réseau, ce qui permet une gestion centralisée, une supervision en temps réel et une grande portabilité de l’infrastructure.

---

(Complète-moi si tu veux la suite des sections demandées dans le barème !)
