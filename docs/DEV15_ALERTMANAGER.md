# DEV-15 - Alertmanager et documentation finale

Objectif : etre alerte quand Juice Shop tombe, et documenter toute la chaine d observabilite.

Environnement : 5 decembre 2026, ThinkPad T480, Ubuntu 22.04, Node v24.23.0, Juice Shop port 3000, Prometheus v3.16.0 port 9090, Grafana v13.3.2 port 3001, Loki v2.9.8 port 3100, Promtail v2.9.8 port 9080, Alertmanager v0.35.1 port 9093.

## 1. Installation d Alertmanager

Version : v0.35.1, telechargee depuis GitHub, 40.6M, 20s, extraite dans ~/test-dev15.

Verification : alertmanager --version = 0.35.1, build 2026-11-24, Go 1.27.4.

Binaires dans ~/bin : alertmanager et amtool.

## 2. Configuration d Alertmanager

Fichier : monitoring/alertmanager.yml, global resolve_timeout 5m, route group_by alertname, group_wait 10s, group_interval 10s, repeat_interval 1h, receiver web.hook.

Verification : amtool check-config alertmanager.yml, SUCCESS, 1 receivers, 0 inhibit rules, 0 templates.

Lancement : alertmanager --config.file=alertmanager.yml --storage.path=./data --web.listen-address=:9093.

Resultat : Starting Alertmanager version 0.35.1, Listening on address [::]:9093.

Verification : curl http://localhost:9093/-/ready = OK.

Note : le receiver web.hook pointe vers http://127.0.0.1:5001, en local on verifie l alerte dans l UI d Alertmanager, en production le receiver doit etre email ou Slack.

## 3. Regles d alerte et Prometheus

Fichier : monitoring/alert-rules.yml, groupe juice-shop, regle JuiceShopDown, expr up job juice-shop egal 0, for 1m, labels severity critical.

Annotations : summary Juice Shop is down, description Juice Shop target localhost:3000 is down for more than 1 minute.

Verification : promtool check rules alert-rules.yml, SUCCESS, 1 rules found.

Prometheus : monitoring/prometheus.yml mis a jour, alerting alertmanagers localhost:9093, rule_files alert-rules.yml, scrape_interval 15s, target localhost:3000.

Verification : promtool check config prometheus.yml, SUCCESS, 1 rule files found, valid prometheus config file syntax.

Redemarrage : Prometheus arrete avec Ctrl+C, puis relance avec la nouvelle config, Server is ready to receive web requests, Starting rule manager.

Verification : curl http://localhost:9090/-/healthy = Prometheus Server is Healthy, curl http://localhost:9090/api/v1/rules = JuiceShopDown.

## 4. Test d incident

Arret de Juice Shop : Ctrl+C dans le terminal Juice Shop.

Premiere verification : curl http://localhost:9090/api/v1/alerts, alertname JuiceShopDown, instance localhost:3000, job juice-shop, severity critical, state pending, activeAt 2026-12-05T16:34:48, value 0e+00.

Deuxieme verification, apres 1 minute : state firing, meme activeAt.

Alertmanager : curl http://localhost:9093/api/v2/alerts, state active, startsAt 2026-12-05T16:35:48, endsAt 2026-12-05T16:41:48, receivers web.hook, generatorURL Prometheus graph up job juice-shop.

Resolution : Juice Shop relance avec npm start, Server listening on port 3000.

Verification : query up job juice-shop = 1, curl http://localhost:9090/api/v1/alerts = alerts vides.

## 5. Validation et documentation finale

Validation DEV-15 : oui, l alerte JuiceShopDown est passee de pending a firing, puis active dans Alertmanager, puis resolue quand Juice Shop est revenu.

Chaine complete : Juice Shop port 3000, Prometheus port 9090, Grafana port 3001, Loki port 3100, Promtail port 9080, Alertmanager port 9093.

Limite : configuration locale, receiver web.hook sans serveur reel, en production le receiver doit etre email ou Slack, et dans le cluster K3s la cible doit etre le service Kubernetes juice-shop port 3000.

Documentation : DEV-13 Prometheus, DEV-14 Grafana et Loki, DEV-15 Alertmanager, rapports PDF avec captures.
