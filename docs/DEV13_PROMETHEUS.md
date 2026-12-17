# DEV-13 — Collecte des métriques avec Prometheus

## Objectif
Collecter des métriques techniques pour surveiller le fonctionnement de OWASP Juice Shop avec Prometheus.

## Environnement
- Date : 5 décembre 2026
- Machine locale : ThinkPad T480, Ubuntu 22.04
- Juice Shop : Node v24.23.0, `npm start`, port 3000
- Prometheus : v3.16.0, installé dans `~/bin`, port 9090
- Aucun exporteur nécessaire : Juice Shop expose déjà `/metrics` au format Prometheus.

## 1. Vérification des métriques exposées
Juice Shop démarré avec `npm start`, puis :
curl -s http://localhost:3000/metrics | head -20
Résultat : métriques réelles, par exemple juiceshop_llm_input_tokens_total 0, juiceshop_llm_output_tokens_total 0, file_uploads_count.

## 2. Installation de Prometheus
Version v3.16.0, vérifiée via l'API GitHub.
Commandes : curl -LO https://github.com/prometheus/prometheus/releases/download/v3.16.0/prometheus-3.16.0.linux-amd64.tar.gz
Puis : tar -xzf prometheus-3.16.0.linux-amd64.tar.gz
Puis : mv prometheus-3.16.0.linux-amd64/prometheus prometheus-3.16.0.linux-amd64/promtool ~/bin/
Puis : prometheus --version

## 3. Configuration
Fichier monitoring/prometheus.yml, scrape_interval 15s, job juice-shop, target localhost:3000.
Vérification : promtool check config monitoring/prometheus.yml
Résultat : SUCCESS, valid prometheus config file syntax.

## 4. Lancement et vérification
Lancement : prometheus --config.file=prometheus.yml --storage.tsdb.path=./data --web.listen-address=:9090
Interface : http://localhost:9090
Santé : curl -s http://localhost:9090/-/healthy, résultat Prometheus Server is Healthy.
Requête up : job juice-shop, instance localhost:3000, value 1, donc UP.
Requête réelle : juiceshop_llm_input_tokens_total, value 0, ce qui prouve que les données arrivent.

## Critères de validation
- Prometheus collecte des métriques réelles : oui, juiceshop_llm_input_tokens_total = 0.
- La cible apparaît opérationnelle : oui, up = 1 pour juice-shop.

## Limite à noter
Reproduction locale : la cible est localhost:3000. Dans le cluster K3s, le service Juice Shop est ClusterIP port 3000 avec 2 réplicas et ingress désactivé, la cible devra être le service Kubernetes, pas localhost.
