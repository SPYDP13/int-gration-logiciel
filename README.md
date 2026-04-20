# Projet GLPI & Monitoring

## Présentation du projet

Ce projet met en place une infrastructure complète de gestion de parc informatique et de monitoring, basée sur GLPI, Prometheus, Grafana et cAdvisor, orchestrée avec Docker Compose.

**Remarque importante :**
Pour le déploiement de GLPI, nous avons utilisé MySQL (MariaDB) à la place de PostgreSQL. En effet, les images Docker proposées par le sujet du TP ne sont pas compatibles avec PostgreSQL pour GLPI (problèmes de support ou d’intégration). MariaDB est donc utilisé comme base de données principale pour GLPI dans cette stack.

L’ensemble des services (GLPI, MariaDB, Prometheus, Grafana, cAdvisor) sont déployés dans des conteneurs Docker sur un même réseau, ce qui permet une gestion centralisée, une supervision en temps réel et une grande portabilité de l’infrastructure.

---


## Prérequis

- Docker ≥ 20.x
- Docker Compose ≥ 2.x
- 4 Go de RAM minimum recommandés
- OS testé : macOS, Linux (fonctionne aussi sur Windows avec Docker Desktop)
- Accès internet pour le téléchargement des images

---

## Instructions de démarrage

1. Cloner le dépôt :
	 ```sh
	 git clone https://github.com/SPYDP13/int-gration-logiciel.git
	 cd int-gration-logiciel
	 ```
2. Copier le fichier `.env.example` en `.env` et adapter les variables si besoin.
3. Lancer l’infrastructure :
	 ```sh
	 docker compose up -d
	 ```
4. Attendre 1 à 2 minutes le temps que GLPI initialise sa base de données.
5. Accéder aux interfaces via les URLs ci-dessous.

---

## URLs d’accès aux services

- **GLPI** : http://localhost:8080
- **Grafana** : http://localhost:3000
- **Prometheus** : http://localhost:9090
- **cAdvisor** : http://localhost:8081

---

## Identifiants par défaut

- **GLPI** :
	- Utilisateur : glpi
	- Mot de passe : glpi
- **Grafana** :
	- Utilisateur : admin
	- Mot de passe : admin (ou celui défini dans `.env`)

---

## Procédure d’arrêt et de nettoyage

Pour arrêter et supprimer tous les conteneurs :
```sh
docker compose down
```
Pour supprimer aussi les volumes (données) :
```sh
docker compose down -v
```

---

## Réponses aux questions PromQL (Partie 4)

# Monitoring de conteneurs

## Vérification de Prometheus (4.1)

### 1. Targets configurés et leur statut

Voici la liste des targets Prometheus et leur statut actuel :

- **cadvisor** : UP (http://cadvisor:8080/metrics)
- **glpi** : DOWN (http://glpi/metrics) — Erreur 404 Not Found
- **prometheus** : UP (http://localhost:9090/metrics)

Illustration :

![Statut des targets Prometheus](prometheus_target.png)

On constate que cadvisor et prometheus sont accessibles, tandis que la cible glpi retourne une erreur 404 (endpoint /metrics non trouvé).

### 2. Différence entre scrape_interval et evaluation_interval

- **scrape_interval** :
  - C'est la fréquence à laquelle Prometheus collecte (scrape) les métriques depuis les endpoints des exporters (par exemple, cAdvisor, node_exporter, etc.).
  - Exemple : si `scrape_interval` est de 15s, Prometheus va interroger chaque cible toutes les 15 secondes pour récupérer les nouvelles métriques.

- **evaluation_interval** :
  - C'est la fréquence à laquelle Prometheus évalue les règles d'alerting et d'enregistrement (recording rules).
  - Exemple : si `evaluation_interval` est de 30s, Prometheus va recalculer les alertes et les règles toutes les 30 secondes, en utilisant les données collectées.

En résumé :
- `scrape_interval` = fréquence de collecte des données.
- `evaluation_interval` = fréquence d'évaluation des règles internes de Prometheus.

### 3. Exécution de la requête PromQL et explication

Requête exécutée :
```promql
rate(container_cpu_usage_seconds_total{name!=""}[5m])
```

- **But de la requête** :
  - Cette requête calcule le taux d'utilisation CPU (en secondes par seconde) pour chaque conteneur, sur une fenêtre glissante de 5 minutes. Elle permet de visualiser la charge CPU de chaque conteneur dans le temps.

- **Résultat obtenu** :
  - La requête retourne ici un résultat vide (aucune donnée).
  - Cela signifie qu'aucune métrique `container_cpu_usage_seconds_total` n'a été collectée récemment pour les conteneurs surveillés. Les causes possibles sont :
    - Aucun conteneur n'est actuellement en cours d'exécution ou exposé à Prometheus.
    - Le service cAdvisor ne remonte pas cette métrique (problème de configuration ou d'accès).
    - Les labels ou le nom de la métrique ne correspondent pas à ce qui est exposé par cAdvisor.

Illustration :

![Exécution de la requête PromQL](prometheus_requesti.png)


---

## Difficultés rencontrées et solutions apportées

- **Compatibilité GLPI/PostgreSQL** : Les images GLPI proposées ne supportaient pas PostgreSQL, d’où le choix de MariaDB.
- **Nom des conteneurs dans Grafana** : cAdvisor avec Docker Compose n’expose pas le nom logique du service comme label Prometheus. Nous avons documenté cette limitation et utilisé la correspondance ID → nom via `docker ps`.
- **Filtrage PromQL** : Le filtre `{container_name!=""}` fonctionne uniquement si le label est exposé par cAdvisor. Nous avons adapté les requêtes selon la version de cAdvisor.
- **Provisioning Grafana** : Les dashboards et datasources sont provisionnés automatiquement via les fichiers de configuration.
- **Démarrage initial** : GLPI peut prendre du temps à initialiser, il faut vérifier les logs si l’interface n’est pas disponible immédiatement.

---

## Conseils et points de vigilance

- Toujours démarrer par le `docker-compose.yml`.
- Vérifier les logs avec `docker compose logs -f <service>`.
- Adapter les volumes système selon l’OS (notamment pour cAdvisor).
- Vérifier que Grafana peut atteindre Prometheus via le nom du service Docker.
- Ajouter un `.gitignore` pour exclure `.env`, les volumes et fichiers temporaires.
