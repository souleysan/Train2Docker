<h1> Train2Docker </h1>
<p align=right style="font-size : 0.7em"><i> souleysan </i></p>

<div align=center>
    <br>
    <i>Répertoire d'entrainement à Docker, le monitoring et exercices</i>
    <br>
</div>

<div align=center>
    <img src=./elements_doc/docker.png height=50>
    <img src=./elements_doc/prometheus.png height=50>
    <img src=./elements_doc/grafana.png height=50>
    <img src=./elements_doc/cadvisor.png height=50>
    <img src=./elements_doc/portainer.png height=50>
</div>

<br><br>

Ce projet s'inscrit dans un premier temps, dans l'exercice de conteneurisation de service puis d'application usuels, utiles à mon quotidien. <br>

<div align=center>
    <img src=./elements_doc/nginx.png height=50>
    <img src=./elements_doc/n8n.png height=50>
</div>

La surveillance/monitoring de ces services issus du processus de conteneurisaiton, qui conmprend l'étude de la santé de mes conteneurs, la visualisation des logs générés, le système d'alerting selon des contextes et critères défninis.

<br><br>

<h2> Services </h2>
<p style="font-size : 1.6em"> Monitoring </p>

> <br>
>
> - **Prometheus** : Collecte et stocke les métriques (CPU, RAM, requêtes...). On l'appelle TSDB - Time Serie Data Base, qui interroge régulièrement les services lancés. **C'est le collecteur**
>
> - **Alertmanager** : Reçoit les alertes déclenchées par Prometheus (selon des règles pré-établies), les regroupe et les envoie via des plateformes de communication telles que Slack, mail, Discord...
>
> - **Grafana** : Affiche ces métriques sous forme de tableaux de bord et de graphiques. Il se branchera plus tard sur Prometheus. **C'est l'affichage**
>
> - **cAdvisor** : Un outil de mesure de la consommation de ressources de chaque conteneur Docker (CPU, mémoire, réseau, disque) et expose ces données à Prometheus. Ce dernier va donc consulter la **route /metrics**, afin de collecter les informations. **C'est un analyseur**
>
> - **Portainer** : Outil [graphique] de gestion des conteneurs via le web (pour éviter de passer par la ligne de commande).
> <br><br>

<br>
<p style="font-size : 1.6em"> Applications </p>

> <br>
>
> - **Nginx** 
> - **N8N** 
> <br><br>


<br><br>

<h2> Communication </h2>

Les conteneurs sont placés sous le même réseau de manière à ce que les noms de domaine puissent être résolus. Cela permet que tout se passe par HTTP, sur le réseau Docker et que les services se joignent par leur nom de conteneur (par exemple http://prometheus:9090).

Prometheus va chercher les métriques lui-même à intervalle régulier. Il interroge http://cadvisor:8080/metrics, où cAdvisor expose ses métriques.
La liste des cibles à interroger est dans prometheus.yml (section scrape_configs).

À chaque affichage d'un dashboard, Grafana envoie des requêtes à Prometheus (http://prometheus:9090), qui est déclaré comme « data source ».

Prometheus évalue régulièrement des règles d'alerte (qui ne sont pas encore définies). Quand une règle se déclenche (et que le délai d'évaluation est atteint), il envoie l'alerte à Alertmanager sur http://alertmanager:9093. L'adresse est définie dans la section alerting de prometheus.yml.

Alertmanager regroupe les alertes, puis les envoie vers une platerfome de comminucation que je definirai pus tard.