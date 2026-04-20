# Analyse de la base de données GLPI

## Q1. Tables principales de GLPI

1. **glpi_tickets**
   - Stocke tous les tickets (incidents, demandes). Contient le titre, la description, le statut, la priorité, l’auteur, l’assigné, les dates, etc.

2. **glpi_users**
   - Contient les comptes utilisateurs (techniciens, demandeurs, administrateurs). Stocke les infos de connexion, nom, email, profil, etc.

3. **glpi_entities**
   - Structure hiérarchique des entités (ex : services, agences, filiales) pour organiser les droits et la visibilité.

4. **glpi_computers**
   - Liste les ordinateurs gérés dans le parc : nom, OS, numéro d’inventaire, utilisateur associé, etc.

5. **glpi_itilcategories**
   - Catégories ITIL pour classer les tickets (ex : incident, demande, problème, changement).

6. **glpi_groups**
   - Groupes d’utilisateurs pour la gestion des droits, des notifications, ou l’affectation de tickets.

7. **glpi_suppliers**
   - Fournisseurs liés aux équipements, contrats, ou interventions.

8. **glpi_locations**
   - Localisations physiques des équipements (bâtiment, salle, étage…).

9. **glpi_documents**
   - Stocke les documents attachés (contrats, procédures, pièces jointes aux tickets…).

10. **glpi_slas**
    - Définit les SLA (Service Level Agreements) : règles de délai, escalade, suivi de la qualité de service.

---

## Q2. Requête : nombre de tickets par statut

```sql
SELECT status, COUNT(*) AS nb_tickets
FROM glpi_tickets
GROUP BY status;
```

- **Statuts GLPI** :
  - 1 = Nouveau
  - 2 = En cours (attribué)
  - 3 = En cours (planifié)
  - 4 = En attente
  - 5 = Résolu
  - 6 = Clos

---

## Q3. Requête : nombre de tickets créés par mois (12 derniers mois)

```sql
SELECT DATE_FORMAT(date, '%Y-%m') AS mois, COUNT(*) AS nb_tickets
FROM glpi_tickets
WHERE date >= DATE_SUB(CURDATE(), INTERVAL 12 MONTH)
GROUP BY mois
ORDER BY mois DESC;
```

---

## Q4. Requête : équipements associés à un utilisateur donné

```sql
SELECT c.id, c.name, c.serial, c.otherserial, c.comment
FROM glpi_computers c
JOIN glpi_users u ON c.users_id = u.id
WHERE u.name = 'NOM_UTILISATEUR';
```

Remplacer `NOM_UTILISATEUR` par le login recherché.

---

## Q5. Table et champs pour le suivi des SLA

- **Table glpi_tickets** :
  - Cette table enregistre tous les tickets (incidents, demandes, interventions) créés dans GLPI. Chaque ligne correspond à un ticket, avec des informations comme le titre, la description, le statut, la priorité, l’auteur, l’assigné, les dates, etc.
  - Elle contient un champ `slas_id` (ou `slms_id` selon la version) qui permet d’associer chaque ticket à un SLA.

- **Table glpi_slms** :
  - Cette table stocke les SLA (Service Level Management), c’est-à-dire les accords de niveau de service définis dans GLPI. Chaque SLA définit des règles de délai, d’escalade, de suivi de la qualité de service, etc.
  - Champs importants :
    - `id` : identifiant unique du SLA
    - `name` : nom du SLA
    - `resolution_time` : délai de résolution prévu
    - `ttr` : time to resolve (temps de résolution)

**Relation entre glpi_tickets et glpi_slms** :
- Le champ `slas_id` de la table `glpi_tickets` fait référence à la clé primaire `id` de la table `glpi_slms`.
- Cela permet d’associer chaque ticket à un SLA précis et de suivre le respect des délais et la qualité de service pour chaque demande.

**Exemple de requête pour lier les deux tables** :
```sql
SELECT t.id AS ticket_id, t.name AS ticket_titre, s.name AS sla_nom, s.resolution_time
FROM glpi_tickets t
LEFT JOIN glpi_slms s ON t.slas_id = s.id;
```

Cette requête affiche pour chaque ticket le SLA associé et le délai de résolution prévu.

---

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
