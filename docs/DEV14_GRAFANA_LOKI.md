# DEV-14 - Dashboards Grafana et logs Loki

Objectif : visualiser les metriques Prometheus dans Grafana, et centraliser les logs de Juice Shop avec Loki et Promtail.

Environnement : 5 decembre 2026, ThinkPad T480, Ubuntu 22.04, Node v24.23.0, Juice Shop port 3000, Prometheus v3.16.0 port 9090, Grafana v13.3.2 port 3001, Loki v2.9.8 port 3100, Promtail v2.9.8 port 9080.

## 1. Installation de Grafana

Version : v13.3.2, telechargee depuis dl.grafana.com, 465M, extraite dans ~/test-dev14/grafana.

Verification : grafana --version = 13.3.2.

Lancement : GF_SERVER_HTTP_PORT=3001 ./bin/grafana server --homepath=. --config=conf/defaults.ini

Port 3001, car le port 3000 est deja utilise par Juice Shop.

Verification : curl http://localhost:3001/api/health = database ok, version 13.3.2.

Login : admin, mot de passe change a la premiere connexion.

## 2. Datasource Prometheus

Connections, Data sources, Add new connection, Prometheus, URL http://localhost:9090, Save and test.

Resultat : Successfully queried the Prometheus API.

## 3. Dashboard Juice Shop Instance Status

Dashboards, New, Import, Upload JSON file, monitoring/grafana-dashboard.json, Import.

Nom : Juice Shop Instance Status, UID Sj-cldwZk.

Panels avec donnees reelles : ready 2.72s, datacreator 2.63s, validatePreconditions 1.14s, cleanupFtpFolder 190ms, validateConfig 59.8ms, 25 pour cent, unsolved 37, Cheat Score 16.1 pour cent, HTTP Requests 2XX et 3XX.

Panels No data ou N/A : Process CPU Usage, Process Memory Usage, Event Loop Lag, File Uploads, Solved 1 a 6 Star Challenges.

Explication : le dashboard upstream est ancien, les noms de metriques ont change dans la version actuelle de Juice Shop. Ce n est pas une erreur de configuration.

## 4. Dashboard DEV-14 Juice Shop Metrics

Dashboard cree dans Grafana, nom DEV-14 Juice Shop Metrics, UID adtzkxf, URL /d/adtzkxf/dev-14-juice-shop-metrics.

Panel 1 : Juice Shop UP, requete up, valeur 1, de 15h55 a 16h01, instance localhost:3000, job juice-shop.

Panel 2 : LLM Input Tokens Total, requete juiceshop_llm_input_tokens_total, valeur 0, ligne plate a 0, meme periode.

Sauvegarde : Dashboard saved, verifie apres rechargement de la page.

## 5. Installation de Loki et Promtail

Version essayee d abord : Loki v3.7.11, derniere version. Promtail n existe plus dans cette release, fichier promtail-linux-amd64.zip = Not Found, 9 octets.

Choix : Loki v2.9.8 et Promtail v2.9.8, stack classique, config YAML simple.

Loki : loki-linux-amd64.zip 20M, unzip, loki version 2.9.8, build 2024-05-02.

Promtail : promtail-linux-amd64.zip 26M, unzip, promtail version 2.9.8, build 2024-05-02.

Config Loki : monitoring/loki.yml, auth_enabled false, port 3100, grpc 9096, path_prefix loki-data, schema v13, store tsdb.

Lancement Loki : ./loki-linux-amd64 -config.file=loki.yml, message Loki started, scheduler et compactor ACTIVE.

Verification : curl http://localhost:3100/ready, d abord Ingester not ready waiting for 15s, puis ready.

Config Promtail : monitoring/promtail.yml, port 9080, clients url http://localhost:3100/loki/api/v1/push, job juice-shop, labels app juiceshop, path logs slash etoile.

Lancement Promtail : ./promtail-linux-amd64 -config.file=promtail.yml, listening port 9080.

Resultat : tail routine started pour access.log.2026-12-05 et audit.json.

Verification Loki : curl http://localhost:3100/loki/api/v1/labels = status success, data app, filename, job.

## 6. Datasource Loki et requete LogQL

Connections, Data sources, Add new connection, Loki, URL http://localhost:3100, Save and test.

Resultat : Data source successfully connected.

Explore, source Loki, Last 1 hour, requete LogQL job egal juice-shop.

Resultat : 36 lignes, Total 36, 4.90 kB, labels app juiceshop, job juice-shop.

Premieres lignes, 17h03 : GET /rest/admin/application-configuration 304, GET /rest/continue-code 200.

Fichiers confirmes : access.log.2026-12-05 et audit.json, 17h01, auditFilename logs/audit.json, amount 2.

## 7. Validation et limites

Validation DEV-14 : oui, Grafana montre des metriques reelles, Loki montre des logs reelles dans Explore.

Limite : configuration locale, target localhost:3000, logs locaux. Dans le cluster K3s, la cible doit etre le service Kubernetes juice-shop port 3000, et Promtail doit etre un DaemonSet.
