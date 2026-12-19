# OWASP Juice Shop — Projet DevSecOps

**Bachelor Cybersécurité · École Supérieure de Technologie de Sidi Bennour (ESTSB)**  
**Université Chouaib Doukkali · Année universitaire 2026–2027**

Ce dépôt présente la mise en place d'une chaîne **DevSecOps collaborative**, de l'intégration du code jusqu'au déploiement GitOps et à la supervision d'une application hébergée sur Microsoft Azure. Le support applicatif est **[OWASP Juice Shop](https://github.com/juice-shop/juice-shop)**, une application web volontairement vulnérable destinée à l'apprentissage de la cybersécurité.

Le travail du groupe porte sur l'automatisation du cycle de livraison, la conteneurisation, les contrôles de sécurité, le déploiement Kubernetes et l'observabilité. Le code applicatif d'origine est conservé comme support pédagogique.

| Élément | Référence du projet |
| :--- | :--- |
| Dépôt du groupe | [salmakhallouki/juice-shop-app](https://github.com/salmakhallouki/juice-shop-app) |
| Branche d'intégration | [`group/develop`](https://github.com/salmakhallouki/juice-shop-app/tree/group/develop) |
| Workflow principal | `.github/workflows/team-devsecops-v2.yml` |
| Registre d'images | `ghcr.io/salmakhallouki/juice-shop-app` |
| Serveur commun | Machine virtuelle Ubuntu sur Microsoft Azure |
| Orchestration | K3s (Kubernetes) |
| Déploiement | Helm et ArgoCD (GitOps) |
| Observabilité | Prometheus, Grafana, Loki, Promtail, Alertmanager |
| Périmètre | Laboratoire académique à accès contrôlé |

> **Utilisation pédagogique :** Juice Shop contient volontairement des vulnérabilités. L'application et ses outils d'administration sont réservés aux personnes autorisées. Les adresses privées, identifiants, mots de passe, clés SSH et jetons d'accès ne sont pas publiés dans ce README.

---

## Sommaire

- [1. Contexte et objectifs](#1-contexte-et-objectifs)
- [2. Architecture globale](#2-architecture-globale)
- [3. Technologies et responsabilités](#3-technologies-et-responsabilités)
- [4. Organisation Git et GitHub](#4-organisation-git-et-github)
- [5. Pipeline CI/CD intégré](#5-pipeline-cicd-intégré)
- [6. Conteneurisation avec Podman](#6-conteneurisation-avec-podman)
- [7. Sécurité intégrée au pipeline](#7-sécurité-intégrée-au-pipeline)
- [8. Publication de l'image dans GHCR](#8-publication-de-limage-dans-ghcr)
- [9. Déploiement Kubernetes sur Azure](#9-déploiement-kubernetes-sur-azure)
- [10. GitOps avec Helm et ArgoCD](#10-gitops-avec-helm-et-argocd)
- [11. Observabilité du cluster](#11-observabilité-du-cluster)
- [12. Infrastructure, accès et persistance](#12-infrastructure-accès-et-persistance)
- [13. Arborescence du projet](#13-arborescence-du-projet)
- [14. Guide pratique de prise en main](#14-guide-pratique-de-prise-en-main)
- [15. Reproduction d'un cycle de livraison](#15-reproduction-dun-cycle-de-livraison)
- [16. Résultats et preuves](#16-résultats-et-preuves)
- [17. Démonstration et exploitation](#17-démonstration-et-exploitation)
- [18. Équipe et répartition des tâches](#18-équipe-et-répartition-des-tâches)
- [19. Glossaire](#19-glossaire)
- [20. Références et licence](#20-références-et-licence)

---

## 1. Contexte et objectifs

### 1.1 Problématique

Un déploiement manuel peut produire des environnements différents, introduire des erreurs de configuration et rendre difficile l'identification de la version réellement exécutée. Dans un projet collaboratif, il faut aussi associer les contrôles de sécurité à la version du logiciel destinée au déploiement.

Le projet applique les pratiques DevOps et DevSecOps pour automatiser et relier ces opérations, sur la base d'un dépôt Git commun.

### 1.2 Objectifs techniques

- Centraliser le développement et les contributions dans GitHub.
- Exécuter automatiquement les tests de qualité et les analyses de sécurité.
- Construire une image de conteneur reproductible à partir d'un commit Git identifiable.
- Analyser l'image construite et vérifier le fonctionnement de l'application en environnement isolé.
- Publier cette image dans un registre commun sans la reconstruire au moment de la publication.
- Versionner la configuration de déploiement et la référence de l'image.
- Déployer l'application dans un cluster K3s hébergé sur Azure.
- Utiliser ArgoCD pour rapprocher l'état réel du cluster de l'état souhaité dans Git.
- Collecter les métriques et journaux, les visualiser et gérer les alertes.
- Conserver les preuves des tests, des analyses, des publications et des déploiements.

### 1.3 DevOps et DevSecOps

Le DevOps rapproche le développement (Dev) et l'exploitation (Ops) grâce à l'automatisation et à la collaboration. Le DevSecOps ajoute les contrôles de sécurité tout au long du cycle de livraison : les secrets et le code sont contrôlés, l'image de conteneur est analysée, puis l'application en fonctionnement est testée.

Dans notre laboratoire, les vulnérabilités intentionnelles de Juice Shop sont étudiées et documentées. L'objectif des scans est de détecter et de comprendre les risques, non de présenter Juice Shop comme une application sécurisée.

## 2. Architecture globale

### 2.1 Chaîne de livraison

```mermaid
flowchart TD
    DEV["Équipe : code et configurations"] --> GIT["GitHub : group/develop"]
    GIT --> SAST["CodeQL + Gitleaks<br/>Workflows complémentaires"]
    GIT --> CI["GitHub Actions<br/>Tests, build, couverture"]
    GIT --> H["Validation du chart Helm"]
    CI --> IMG["Podman build<br/>Image identifiée par le commit"]
    H --> IMG
    IMG --> CHECK["Trivy + smoke test + OWASP ZAP"]
    CHECK --> ART["Archive de l'image testée"]
    ART --> REG["GHCR<br/>Tag Git SHA + digest enregistré"]
    REG --> PR["PR GitOps : référence de l'image<br/>dans juice-shop/values.yaml"]
    PR --> REVIEW["Relecture et fusion"]
    REVIEW --> GIT
    GIT --> ARGO["ArgoCD sur Azure<br/>Synchronisation du chart Helm"]
    REG --> K3S["K3s : Pods Juice Shop"]
    ARGO --> K3S
    K3S --> OBS["Prometheus / Loki<br/>Grafana / Alertmanager"]
```

Le diagramme présente le flux principal et les contrôles complémentaires. CodeQL et Gitleaks s'exécutent dans des workflows distincts ; leurs résultats sont examinés lors de la validation des changements. La publication est effectuée par le pipeline principal après ses propres vérifications, selon ses conditions d'exécution.

### 2.2 Architecture d'exécution

```mermaid
flowchart TD
    U["Équipe et enseignant<br/>Accès autorisé HTTPS"] --> GW["Point d'accès protégé"]
    GIT["GitHub<br/>group/develop"] --> ARGO
    GHCR["GHCR<br/>Images du groupe"] --> POD

    subgraph AZ["Microsoft Azure — VM Ubuntu"]
        subgraph K["Cluster Kubernetes K3s"]
            ARGO["ArgoCD"] --> D["Deployment Juice Shop"]
            D --> POD["Pod(s) Juice Shop"]
            SVC["Service ClusterIP : 3000"] --> POD
            subgraph MON["Namespace monitoring"]
                P["Prometheus"] --> G["Grafana"]
                P --> A["Alertmanager"]
                C["Collecteur Promtail"] --> L["Loki"]
                L --> G
            end
            P -->|"Collecte /metrics"| SVC
            POD -->|"Journaux"| C
        end
        GW --> SVC
        GW --> ARGO
        GW --> G
        GW --> P
        GW --> A
    end
```

ArgoCD surveille le dépôt, Helm décrit les ressources Kubernetes et K3s exécute l'application. GHCR fournit l'image de conteneur. Les composants d'observabilité s'exécutent dans le même cluster, mais dans leur namespace dédié. Le schéma simplifie le routage HTTPS : il ne suppose pas un produit d'entrée ou une configuration réseau particulière.

### 2.3 Deux environnements complémentaires

| Environnement | Usage | Durée de vie |
| :--- | :--- | :--- |
| Poste local / VM de développement | Apprentissage, Podman, tests et préparation des configurations | Selon les besoins du membre |
| Runner GitHub Actions | Tests, analyses, construction de l'image, publication et préparation GitOps | Temporaire, pendant un job |
| VM Azure et K3s | Exécution de Juice Shop, ArgoCD et supervision | Serveur commun durable tant que la VM et ses services sont actifs |

La CI ne constitue pas le serveur de production du projet. Le runner construit et vérifie le logiciel ; le cluster Azure héberge sa version déployée.

## 3. Technologies et responsabilités

| Couche | Outil | Rôle dans le projet |
| :--- | :--- | :--- |
| Gestion des versions | Git | Historique des modifications et branches |
| Collaboration | GitHub / GitHub Projects | Dépôt commun, PR, suivi des tâches |
| Automatisation | GitHub Actions | Exécution des workflows CI/CD |
| Environnement applicatif | Node.js 24, npm | Dépendances, compilation et tests |
| Conteneurisation | Podman | Construction et exécution d'images de conteneurs |
| Construction | Dockerfile multi-stage | Recette de construction de l'image |
| Exécution locale | Podman Compose | Environnement de test reproductible |
| Détection de secrets | Gitleaks | Recherche de secrets dans le code et l'historique analysé |
| Analyse statique | CodeQL | Analyse de sécurité du code JavaScript/TypeScript |
| Analyse d'image | Trivy | Détection de vulnérabilités de composants de l'image |
| Analyse dynamique | OWASP ZAP | Analyse de l'application en fonctionnement |
| Inventaire logiciel | CycloneDX SBOM | Inventaire des composants et dépendances |
| Registre | GHCR | Stockage et distribution des images |
| Cloud | Microsoft Azure | Hébergement de la VM commune |
| Orchestration | Kubernetes / K3s | Gestion des Pods, Services et Deployments |
| Configuration Kubernetes | Helm | Génération des manifestes à partir d'un chart et de ses valeurs |
| Déploiement GitOps | ArgoCD | Synchronisation du cluster avec Git |
| Métriques | Prometheus | Collecte, stockage et interrogation des métriques |
| Visualisation | Grafana | Tableaux de bord et exploration de données |
| Journaux | Loki, Promtail | Collecte et centralisation des logs |
| Alertes | Alertmanager | Réception et gestion des alertes envoyées par Prometheus |

## 4. Organisation Git et GitHub

### 4.1 Branche de référence

La branche **`group/develop`** constitue le point d'intégration des travaux du groupe. Le projet initial contient également l'historique et les branches du logiciel upstream. Les contributions du groupe sont organisées séparément afin d'éviter de mélanger les travaux pédagogiques et les branches d'origine.

```mermaid
flowchart LR
    BASE["group/develop"] --> FEAT["feature/DEV-XX-description"]
    FEAT --> PR["Pull Request"]
    PR --> CHECK["Checks + relecture"]
    CHECK --> MERGE["Merge dans group/develop"]
    MERGE --> JOB["Pipeline post-merge"]
    JOB --> REL["release/juice-shop-SHA"]
    REL --> P2["PR de promotion GitOps"]
    P2 --> BASE
```

| Type de branche | Utilisation |
| :--- | :--- |
| `group/develop` | Intégration, référence du pipeline et d'ArgoCD |
| `feature/...` | Développement ou configuration d'une tâche |
| `docs/...` | Documentation |
| `release/juice-shop-<SHA>` | Branche générée pour la promotion d'une image |
| `master` et autres branches upstream | Historique du projet d'origine ; ne pas les utiliser à la place de la branche commune |

### 4.2 Processus de contribution

1. Mettre à jour sa copie de `group/develop`.
2. Créer une branche dédiée au changement.
3. Modifier uniquement les fichiers concernés.
4. Vérifier les changements, réaliser un commit et pousser sa branche.
5. Ouvrir une Pull Request ciblant `group/develop`.
6. Lire les checks CI et de sécurité, puis faire relire les modifications.
7. Fusionner la PR lorsque le changement est validé.

La Pull Request permet de dissocier la proposition de modification de son intégration. Les protections de branche, checks obligatoires et droits de fusion doivent être administrés par les mainteneurs conformément à cette méthode de travail ; le processus ne suppose pas qu'une règle de protection particulière soit déjà activée.

### 4.3 Exemple de contribution

```bash
git clone --branch group/develop https://github.com/salmakhallouki/juice-shop-app.git
cd juice-shop-app
git pull --ff-only origin group/develop
git switch -c docs/devsecops-readme

# Après création ou modification du README :
git add README.md
git commit -m "docs: document group DevSecOps architecture"
git push -u origin docs/devsecops-readme
```

Créer ensuite la Pull Request sur GitHub avec **base = group/develop** et **compare = docs/devsecops-readme**. Ne pas utiliser de push forcé sur les branches communes.

## 5. Pipeline CI/CD intégré

### 5.1 Fichier principal et déclencheurs

Le workflow `Team DevSecOps CI-CD v2` est défini dans [`.github/workflows/team-devsecops-v2.yml`](.github/workflows/team-devsecops-v2.yml).

GitHub Actions découvre les workflows placés dans `.github/workflows/`. Les fichiers Helm, de conteneurisation et de monitoring ne sont pas exécutés automatiquement simplement parce qu'ils portent l'extension YAML : ils sont interprétés par leurs outils respectifs ou par une commande d'un workflow.

Le workflow v2 est configuré pour réagir aux événements suivants :

```yaml
on:
  pull_request:
    branches: [group/develop]
  push:
    branches: [group/develop]
    paths-ignore:
      - 'juice-shop/values.yaml'
  workflow_dispatch:
```

- **Pull request :** validation du changement avant intégration.
- **Push vers group/develop :** validation après intégration, puis publication et promotion si les options sont activées.
- **Workflow dispatch :** lancement manuel des vérifications, lorsque le workflow est accessible à ce mode.
- **Exclusion du fichier values.yaml sur push :** une fusion ne modifiant que ce fichier ne doit pas reconstruire et republier inutilement une nouvelle image. Une modification mixte peut déclencher le pipeline.

Le lancement manuel et les événements `pull_request` ne remplissent pas, à eux seuls, la condition de publication réservée aux pushes sur la branche commune.

### 5.2 Les cinq jobs

```mermaid
flowchart LR
    Q["quality<br/>Quality, build and test coverage"] --> I["image_and_security<br/>Build once, smoke test, Trivy and ZAP"]
    H["helm<br/>Validate Helm chart"] --> I
    I --> P["publish<br/>Publish tested image to GHCR"]
    P --> R["propose_deployment<br/>Propose GitOps deployment"]
```

| Job | Actions principales | Résultat |
| :--- | :--- | :--- |
| `quality` | Installation Node.js 24, npm install, lint, build, test:coverage | Résultats de tests et couverture |
| `helm` | helm lint et helm template sur le chart `juice-shop` | Validation du rendu Helm |
| `image_and_security` | Podman build, export de l'image, Trivy, smoke test et ZAP | Image testée et rapports |
| `publish` | Téléchargement de l'archive, podman load, tag et push vers GHCR | Image publiée avec tag et digest |
| `propose_deployment` | Modification de values.yaml, validation Helm, nouvelle branche et PR | Proposition de promotion GitOps |

Les deux premiers jobs peuvent s'exécuter en parallèle. Le job de construction/contrôles attend leur réussite. Ensuite, la publication dépend de ce job, et la promotion dépend de la publication.

### 5.3 Qualité du code et tests

La CI exécute notamment :

```bash
npm install
npm run lint
npm run build
npm run test:coverage
```

| Commande | Utilité |
| :--- | :--- |
| npm install | Installer les dépendances définies par le projet |
| npm run lint | Contrôler les règles de qualité du code |
| npm run build | Compiler les composants applicatifs |
| npm run test:coverage | Exécuter les tests de couverture frontend, serveur et API du projet |

Les résultats permettent de vérifier les comportements couverts par les tests existants. Les rapports de couverture montrent les portions du code exercées, sans garantir l'absence totale de défauts.

### 5.4 Vérification du chart Helm

```bash
helm lint juice-shop
helm template juice-shop juice-shop > /tmp/juice-shop-rendered.yaml
```

`helm lint` contrôle la structure du chart. `helm template` génère les manifestes Kubernetes à partir des templates et des valeurs. Ce job ne déploie rien sur Azure et ne nécessite pas de kubeconfig du cluster.

### 5.5 Artefacts et traçabilité

| Artefact dans Actions | Contenu principal | Rétention définie dans le workflow |
| :--- | :--- | :--- |
| `test-coverage` | coverage/ et frontend/coverage/ | 7 jours |
| `security-reports` | Rapports Trivy JSON, ZAP HTML et JSON | 30 jours |
| `validated-image` | Archive juice-shop.tar transmise au job publish sur push éligible | 1 jour |

Le tag de l'image utilise le SHA du commit. Le job publish enregistre le digest de l'image publiée dans son résumé et le transmet au job de promotion. Les rapports constituent une preuve technique consultable dans l'onglet **Actions** pendant leur durée de conservation.

### 5.6 Paramètres de publication et promotion

Les variables sont définies dans les paramètres GitHub Actions du dépôt (Secrets and variables → Actions → Variables).

| Variable | Valeur pour activer | Fonction |
| :--- | :--- | :--- |
| `ENABLE_IMAGE_PUBLISH` | `true` | Autoriser la publication de l'image testée vers GHCR |
| `ENABLE_GITOPS_PROMOTION` | `true` | Autoriser la création de la PR de promotion GitOps |

Ces deux variables ne sont pas des secrets. Le workflow utilise le jeton GitHub fourni au job via `secrets.GITHUB_TOKEN`, sans qu'il soit nécessaire d'enregistrer sa valeur dans le dépôt.

Les permissions sont accordées par job : lecture du dépôt par défaut, écriture des packages dans le job publish, et écriture des contenus/PR dans le job de promotion. L'autorisation de créer des PR via GitHub Actions est requise pour ce dernier. Une éventuelle approbation des workflows sur une PR générée est réalisée par un mainteneur après examen du changement.

### 5.7 CI, livraison continue et déploiement continu

| Étape | Mise en œuvre |
| :--- | :--- |
| Intégration continue — CI | Qualité, tests, validation Helm et analyses de sécurité |
| Livraison continue — Continuous Delivery | Publication de l'image testée et proposition de sa promotion par PR |
| Déploiement automatisé — GitOps | ArgoCD applique l'état approuvé dans Git au cluster K3s |

La promotion GitOps conserve une étape de relecture et de fusion de PR. Après intégration de la référence d'image dans Git, l'Auto-Sync configuré dans ArgoCD prend en charge la synchronisation. Il s'agit d'un déploiement automatisé à partir d'un état Git approuvé, et non d'une fusion de code sans contrôle humain.

## 6. Conteneurisation avec Podman

### 6.1 Image et conteneur

Une image est un ensemble de fichiers et de métadonnées nécessaires à l'exécution d'une application. Un conteneur est une instance en cours d'exécution (ou arrêtée) de cette image.

Podman est utilisé pour construire et exécuter les conteneurs. Le moteur Docker n'est pas nécessaire : le fichier nommé Dockerfile est une recette de construction compatible avec Podman.

### 6.2 Dockerfile de Juice Shop

Le projet réutilise le Dockerfile multi-stage fourni avec Juice Shop. Les principales opérations sont :

| Étape | Description |
| :--- | :--- |
| `FROM node:24 AS installer` | Environnement de construction Node.js |
| Copie du code et installation npm | Préparation de l'application et de ses dépendances |
| Nettoyage | Retrait des répertoires inutiles à l'exécution finale |
| Permissions | Préparation des répertoires nécessaires à l'utilisateur non privilégié |
| SBOM CycloneDX | Génération d'un inventaire des composants logiciels |
| Image finale distroless Node.js 24 | Environnement d'exécution réduit, basé sur Debian 13 |
| `USER 65532` | Exécution de l'application sans utilisateur root |
| `EXPOSE 3000` | Documentation du port de l'application |
| `CMD ["/juice-shop/build/app.js"]` | Démarrage de l'application |

Les arguments `BUILD_DATE` et `VCS_REF` alimentent les métadonnées OCI de l'image. Le SHA relie l'image au commit source.

### 6.3 Construction unique dans le workflow principal

Le principe est de ne construire qu'une fois l'image destinée à la publication dans ce workflow. Trivy analyse l'archive de cette image ; le smoke test et ZAP examinent une instance démarrée depuis cette même image. Le job de publication importe l'archive au lieu de déclencher une seconde construction.

```bash
podman build \
  --build-arg BUILD_DATE="$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --build-arg VCS_REF="$(git rev-parse HEAD)" \
  -t localhost/juice-shop:ci .

podman save --format docker-archive \
  -o juice-shop.tar localhost/juice-shop:ci
```

### 6.4 Exécution locale et Podman Compose

Les outils de conteneurisation locale servent à vérifier le démarrage et les paramètres d'exécution avant intégration. Podman Compose peut décrire l'image, les ports, les volumes et le réseau dans un fichier YAML.

Exemple pédagogique de configuration locale, indépendant du déploiement Azure :

```yaml
services:
  juice-shop:
    image: ${JUICE_SHOP_IMAGE:-localhost/juice-shop:ci}
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - juice-data:/juice-shop/data
volumes:
  juice-data:
```

Ce modèle n'est pas une affirmation du contenu actuel de la PR de conteneurisation. Le volume doit être utilisable par l'utilisateur de l'image ; la persistance effective de SQLite doit être testée avant de s'y appuyer. Le port est lié à la boucle locale pour garder l'application de laboratoire isolée.

```bash
# Dans le répertoire contenant un fichier Compose local validé :
podman-compose up -d
podman-compose ps
podman-compose logs
podman-compose down
```

## 7. Sécurité intégrée au pipeline

### 7.1 Contrôles complémentaires

```mermaid
flowchart LR
    SRC["Code Git"] --> GL["Gitleaks<br/>Secrets"]
    SRC --> CQ["CodeQL<br/>SAST"]
    SRC --> BUILD["Podman build"]
    BUILD --> TR["Trivy<br/>Image"]
    BUILD --> LAB["Conteneur de test isolé"]
    LAB --> ZAP["OWASP ZAP<br/>DAST"]
    GL --> REV["Analyse et relecture de sécurité"]
    CQ --> REV
    TR --> REV
    ZAP --> REV
```

| Contrôle | Cible | Approche | Exemple de risque détecté |
| :--- | :--- | :--- | :--- |
| Gitleaks | Code et historique analysé | Détection de secrets | Jeton API commité |
| CodeQL | Code source | SAST | Flux de données potentiellement vulnérable |
| Trivy | Image de conteneur | Analyse de dépendances et paquets | Composant associé à une CVE |
| ZAP | Application en exécution | DAST baseline | En-tête HTTP de sécurité absent |

### 7.2 Gitleaks — Détection de secrets

Le workflow `gitleaks.yml` contrôle les changements soumis à la branche commune. Il recherche des chaînes correspondant à des secrets potentiels, par exemple des clés ou jetons accidentellement ajoutés au code.

En cas de secret réel, le réflexe est de le révoquer ou le faire renouveler, de retirer la valeur du code et de traiter l'historique selon une procédure coordonnée. Les valeurs sensibles ne doivent jamais être affichées dans les preuves de soutenance.

### 7.3 CodeQL — SAST

CodeQL effectue l'analyse statique du code JavaScript et TypeScript. Il examine le programme à la recherche de schémas associés à des défauts de sécurité, sans avoir besoin de déployer l'application. Les résultats sont consultables via les vérifications et les alertes de code scanning du dépôt.

### 7.4 Trivy — Analyse de l'image

Dans le workflow principal, Trivy reçoit directement l'archive produite par Podman :

```bash
trivy image --input juice-shop.tar \
  --scanners vuln --exit-code 0 \
  --format json --output security-reports/trivy.json
```

L'image analysée correspond à celle sélectionnée pour publication. Le rapport JSON contient les résultats de l'analyse et permet d'étudier les vulnérabilités de composants.

Dans ce contexte académique, `--exit-code 0` permet de conserver les constats de vulnérabilités intentionnelles sans bloquer automatiquement la livraison sur leur gravité. La présence du rapport et la réussite technique restent contrôlées. Cette politique ne constitue pas une homologation de sécurité pour un système de production réel.

### 7.5 Smoke test et OWASP ZAP — DAST

Le pipeline crée un réseau Podman isolé (`security-lab`) et lance Juice Shop depuis l'image construite. Un smoke test attend sa réponse HTTP avant le test dynamique.

ZAP exécute un baseline scan contre le conteneur Juice Shop dans ce réseau de test, puis produit `rapport-zap.html` et `rapport-zap.json`. Le workflow accepte un code de sortie de 0 ou 2 (avertissements) selon sa politique et vérifie la présence des rapports. Les conteneurs et le réseau de test sont nettoyés après l'exécution.

Les contrôles DAST ne sont exécutés que sur des instances autorisées du laboratoire. Ils ne visent pas des sites tiers.

### 7.6 Lecture des résultats

- Un check réussi signifie que le contrôle s'est exécuté conformément à la politique définie.
- Le SBOM aide à identifier les composants et leurs versions.
- Les rapports de Trivy et ZAP documentent les constats, y compris les vulnérabilités intentionnelles.
- CodeQL et Gitleaks apportent des résultats complémentaires aux contrôles de l'image.
- Les workflows historiques de sécurité restent des contributions du groupe : toute consolidation de jobs doit préserver les rapports et la portée des contrôles.

## 8. Publication de l'image dans GHCR

### 8.1 Registre du groupe

GitHub Container Registry (GHCR) héberge les images publiées par le workflow du groupe. Il sépare le stockage des images conteneurisées du stockage du code source.

```text
ghcr.io/salmakhallouki/juice-shop-app:<SHA_DU_COMMIT>
```

Exemple de version observée lors de la promotion GitOps #34 :

```text
ghcr.io/salmakhallouki/juice-shop-app:1404d27f7bb1a7ff082fdbf4eaac7ba1d8944188
```

Ce tag est une référence historique vérifiable, pas une affirmation que cette version reste la plus récente.

### 8.2 Publication sans reconstruction

Le job publish récupère l'artefact `validated-image`, importe l'image, lui attribue son tag GHCR, s'authentifie avec le jeton fourni à l'exécution et la publie. La sortie du job fournit son digest SHA-256. Aucun nouveau build n'est effectué à cette étape.

```mermaid
flowchart LR
    A["Podman build"] --> B["Archive image testée"]
    B --> C["GitHub Actions artifact"]
    C --> D["Podman load"]
    D --> E["Podman tag : commit SHA"]
    E --> F["Podman push vers GHCR"]
    F --> G["Tag et digest enregistrés"]
```

### 8.3 Tag, SHA et digest

| Information | Utilité |
| :--- | :--- |
| Commit SHA | Identifier la version du code source |
| Image tag | Sélectionner une version publiée dans GHCR |
| Image digest | Identifier le contenu de l'image de façon immuable |

Le tag choisi par le pipeline est le SHA Git complet et non `latest`. Le digest est enregistré pour la traçabilité. Le chart observé utilise la référence par repository et tag ; cela ne signifie pas que le déploiement est déjà configuré par digest.

### 8.4 Téléchargement d'une image

Pour un test local, si le package est accessible au compte utilisé :

```bash
podman pull ghcr.io/salmakhallouki/juice-shop-app:1404d27f7bb1a7ff082fdbf4eaac7ba1d8944188
```

Le registre fournit les couches de l'image au moteur de conteneurs. Pour un package privé, utiliser un accès autorisé, sans écrire un jeton dans Git ou dans la ligne de commande. L'accessibilité de l'image utilisée dans le déploiement a été confirmée par l'équipe depuis Azure.

## 9. Déploiement Kubernetes sur Azure

### 9.1 Infrastructure commune

Le groupe utilise une VM Ubuntu sur Microsoft Azure. Un cluster K3s y exécute l'application ainsi que les composants d'administration et de supervision.

K3s est une distribution de Kubernetes. Elle fournit l'API et les mécanismes nécessaires pour planifier les Pods, maintenir leur état et exposer les services à l'intérieur du cluster. Son moteur d'exécution de conteneurs est distinct du Podman utilisé par la CI (K3s utilise normalement containerd).

### 9.2 Ressources Kubernetes

| Ressource | Fonction dans le projet |
| :--- | :--- |
| Namespace | Isoler logiquement les ressources de l'application et de la supervision |
| Pod | Unité d'exécution d'un ou plusieurs conteneurs |
| Deployment | Maintenir le nombre voulu de réplicas et organiser les mises à jour |
| ReplicaSet | Maintenir les Pods correspondant à une version du Deployment |
| Service | Fournir un point d'accès stable aux Pods sélectionnés |
| ConfigMap | Distribuer une configuration non secrète |
| Secret | Fournir de manière contrôlée des données sensibles nécessaires à l'exécution |
| PVC | Demander un volume de stockage persistant |

Le Deployment peut gérer plusieurs instances du même logiciel : plusieurs Pods ne signifient pas plusieurs applications différentes. Le nombre de réplicas est un paramètre du chart ; l'extrait de values.yaml de la PR de promotion indiquait deux réplicas. Le nombre actuel doit être lu dans le cluster. Une VM unique et plusieurs réplicas ne garantissent pas la haute disponibilité de l'infrastructure.

### 9.3 Configuration applicative communiquée

| Élément | Configuration de référence |
| :--- | :--- |
| Application ArgoCD | `juice-shop` |
| Namespace applicatif | `juice-shop` |
| Dépôt source | Dépôt GitHub du groupe |
| Révision Git | `group/develop` |
| Chemin | `juice-shop` |
| Destination | Cluster K3s interne |
| Type de Service | ClusterIP |
| Port applicatif | 3000 |
| Point de métriques | `/metrics` (HTTP 200 confirmé par l'équipe) |
| Namespace d'observabilité | `monitoring` |

## 10. GitOps avec Helm et ArgoCD

### 10.1 Chart Helm

Un chart Helm est un ensemble de templates et de paramètres permettant de générer des manifestes Kubernetes. Le chart du groupe se trouve dans `juice-shop/`.

```text
juice-shop/
├── Chart.yaml       # Métadonnées du chart
├── values.yaml      # Paramètres du déploiement
└── templates/       # Modèles de ressources Kubernetes
```

Le fichier `values.yaml` permet notamment de sélectionner l'image, son tag, la politique de téléchargement, le nombre de réplicas et les paramètres du Service. Il évite de modifier les templates à chaque changement de version.

Extrait de la configuration d'image proposée par la PR #34 :

```yaml
image:
  repository: ghcr.io/salmakhallouki/juice-shop-app
  pullPolicy: IfNotPresent
  tag: "1404d27f7bb1a7ff082fdbf4eaac7ba1d8944188"
```

La promotion remplace l'ancien repository d'image officiel et le tag `latest` par ceux du groupe. Le reste du chart conserve les paramètres et templates maintenus par Khadija.

### 10.2 Promotion GitOps

Le job `propose_deployment` effectue les opérations suivantes :

1. Récupérer `group/develop` et vérifier que le commit correspond à l'exécution.
2. Mettre à jour le repository et le tag dans `juice-shop/values.yaml`.
3. Valider le chart et le diff Git.
4. Créer une branche `release/juice-shop-<SHA>`.
5. Enregistrer le changement et pousser la branche.
6. Créer une PR à destination de `group/develop`, avec l'image et le digest dans sa description.

La PR sert de point de contrôle humain. Une fois la référence approuvée dans Git, ArgoCD peut procéder à sa synchronisation. Git est ainsi la source de vérité de la configuration.

### 10.3 Fonctionnement d'ArgoCD

ArgoCD observe la branche et le chemin du chart, génère les manifestes Helm, les compare aux ressources présentes et applique les différences suivant la politique de synchronisation.

| Notion | Signification |
| :--- | :--- |
| Synced | Les ressources observées correspondent à l'état souhaité dans Git |
| OutOfSync | Une différence existe entre Git et l'état du cluster |
| Healthy | L'application et ses ressources sont évaluées comme saines par ArgoCD |
| Auto-Sync | Synchronisation automatique des modifications provenant de Git |
| Prune | Suppression des ressources gérées qui ne figurent plus dans l'état souhaité, selon la politique activée |
| Self-Heal | Correction automatique des divergences sur les ressources gérées dans le cluster |

Auto-Sync, Prune et Self-Heal ont été configurés sur l'application par Khadija. L'état **Synced & Healthy** sur `group/develop` est visible dans l'interface ArgoCD.

```mermaid
sequenceDiagram
    participant GA as GitHub Actions
    participant GR as GHCR
    participant G as GitHub / Git
    participant T as Équipe
    participant A as ArgoCD
    participant K as K3s
    GA->>GR: Publie l'image testée
    GA->>G: Propose le nouveau tag dans values.yaml
    T->>G: Relit et fusionne la PR
    A->>G: Lit l'état souhaité
    A->>K: Applique les manifestes Helm rendus
    K->>GR: Télécharge l'image souhaitée
    K-->>A: État du déploiement
```

Une mise à jour de la référence d'image entraîne un changement du template de Pod lorsque le chart l'utilise. Kubernetes gère alors le renouvellement des instances selon la stratégie du Deployment.

## 11. Observabilité du cluster

### 11.1 Objectifs

L'observabilité permet d'évaluer le fonctionnement de l'application après son déploiement. Le groupe utilise conjointement les métriques, les journaux et les alertes, rattachés au même environnement Kubernetes.

```mermaid
flowchart LR
    J["Juice Shop - K3s"] -->|"Métriques HTTP"| P["Prometheus"]
    J -->|"Logs des conteneurs"| PT["Promtail"]
    PT --> L["Loki"]
    P --> G["Grafana"]
    L --> G
    P -->|"Règle JuiceShopDown"| A["Alertmanager"]
```

### 11.2 Prometheus — Collecte des métriques

Prometheus interroge périodiquement les cibles configurées (scraping). L'application fournit un endpoint `/metrics`, testé depuis le cluster. Le service et les cibles Kubernetes servent à relier la supervision à Juice Shop ; `localhost` ne désigne pas le Pod Juice Shop depuis un autre Pod.

Exemple conceptuel de cible interne, à adapter au nom de Service effectivement configuré :

```yaml
scrape_configs:
  - job_name: juice-shop
    metrics_path: /metrics
    static_configs:
      - targets:
          - "juice-shop.juice-shop.svc.cluster.local:3000"
```

Cet exemple illustre la communication inter-namespace. La configuration réellement déployée par Zakaria peut utiliser la découverte Kubernetes ou des cibles de Pods. Si l'on souhaite suivre l'ensemble des réplicas individuellement, il faut identifier et collecter chaque cible plutôt que supposer qu'un unique point d'accès de Service collecte toutes les instances.

Exemples de requêtes PromQL :

```promql
up
```

```promql
up{job="juice-shop"}
```

La métrique `up` vaut 1 pour une cible collectée avec succès et 0 en cas d'échec de collecte. Adapter le filtre job au nom réellement configuré.

### 11.3 Grafana — Visualisation

Grafana interroge des sources de données et présente leurs résultats sous forme de panneaux, graphiques et tableaux de bord. Prometheus fournit les séries temporelles ; Loki permet l'exploration des journaux.

Le groupe dispose d'un dashboard DEV-14. Les panneaux et requêtes sont associés aux données de l'environnement commun. Pour contrôler leur état, ouvrir le tableau de bord ou sélectionner une métrique dans Explore et exécuter la requête.

### 11.4 Loki et Promtail — Centralisation des logs

Les conteneurs de Juice Shop écrivent leurs journaux d'exécution. Le collecteur Promtail, utilisé dans le déploiement communiqué par le groupe, collecte et transmet les logs à Loki. Grafana permet ensuite de les rechercher et de les afficher.

Exemple pédagogique de requête LogQL, si le label namespace est disponible dans la configuration des logs :

```logql
{namespace="juice-shop"}
```

Le nom des labels doit correspondre à ceux retenus dans la collecte du cluster. La capture d'un résultat contenant la ligne de log attendue permet de démontrer le chemin complet application → collecteur → Loki → Grafana.

### 11.5 Alertmanager — Gestion des alertes

Prometheus évalue les règles d'alerte et transmet les alertes actives à Alertmanager. Alertmanager les regroupe et les présente ; il peut les acheminer vers les destinataires définis par sa configuration.

Le groupe a configuré une règle **JuiceShopDown** pour signaler un problème de disponibilité observé sur Juice Shop.

| Situation | Interprétation |
| :--- | :--- |
| Inactive | La condition d'alerte n'est pas satisfaite |
| Pending | La condition est satisfaite, mais sa durée minimale n'est pas encore écoulée |
| Firing | La condition d'alerte a été confirmée |
| Resolved | L'alerte précédemment active est résolue |

L'interface Alertmanager est accessible et la capture communiquée ne montre aucun groupe d'alertes actif. Le test d'un incident contrôlé et celui d'une éventuelle notification externe sont des preuves distinctes de l'accès à l'interface.

## 12. Infrastructure, accès et persistance

### 12.1 Accès aux interfaces

Les interfaces de démonstration ont été rendues accessibles par HTTPS avec authentification, suivant le compte rendu du déploiement de l'équipe. Les URL et les identifiants sont distribués par un canal privé.

| Interface | Usage |
| :--- | :--- |
| Juice Shop | Démonstration de l'application |
| ArgoCD | Consultation de l'état du déploiement |
| Prometheus | Consultation des cibles, métriques et règles |
| Grafana | Consultation des tableaux de bord et journaux |
| Alertmanager | Consultation des alertes |

Le Service Kubernetes de type ClusterIP permet une communication interne au cluster. Le mécanisme d'accès HTTPS protège et achemine les requêtes autorisées vers les services concernés. Le kubeconfig K3s et les interfaces administratives restent réservés aux administrateurs autorisés.

### 12.2 Persistance et données

L'équipe a communiqué la mise en place de PVC pour la persistance des données d'observabilité. Un PVC permet aux composants concernés de retrouver leurs données lorsque leur Pod est recréé, sous réserve du stockage associé et de sa politique.

Le stockage applicatif de Juice Shop, qui utilise notamment SQLite, doit être traité séparément du stockage des métriques et logs. La présence de PVC dans le cluster ne signifie pas que les données de toutes les répliques de Juice Shop sont automatiquement partagées.

### 12.3 Principes d'administration

- Réserver les identifiants et privilèges administratifs aux personnes autorisées.
- Utiliser des comptes distincts et des mots de passe forts ; renouveler les identifiants de démonstration après usage.
- Ne pas exposer directement au public les ports de gestion, l'API Kubernetes ou l'application volontairement vulnérable.
- Conserver les secrets hors des fichiers versionnés et hors des captures.
- Limiter les accès réseau du laboratoire aux participants autorisés ; HTTPS et authentification ne suffisent pas à remplacer une isolation adaptée.
- Utiliser Git pour les changements de configuration gérés par ArgoCD.
- Surveiller les ressources de la VM Azure, le stockage disponible et les coûts.

## 13. Arborescence du projet

Les principaux points d'entrée connus du dépôt et des contributions du groupe sont les suivants. Cette vue est volontairement centrée sur le DevSecOps et ne reproduit pas la totalité du code upstream. Les chemins de monitoring issus des contributions initiales peuvent évoluer lors de leur intégration dans la configuration Azure.

```text
juice-shop-app/
├── .github/
│   └── workflows/
│       ├── team-devsecops-v2.yml     # Pipeline intégré
│       ├── team-devsecops.yml        # CI initiale
│       ├── gitleaks.yml              # Détection de secrets
│       ├── codeql-analysis.yml       # SAST
│       ├── trivy-scan.yml            # Contribution analyse d'image
│       └── zap-scan.yml              # Contribution DAST
├── Dockerfile                        # Construction multi-stage de Juice Shop
├── juice-shop/                       # Chart Helm
│   ├── Chart.yaml
│   ├── values.yaml                    # Référence de l'image, paramètres
│   └── templates/
├── docs/                             # Documents techniques des tâches
├── frontend/                         # Application frontend
├── package.json                       # Dépendances et scripts npm
└── README.md                          # Documentation générale
```

Repères de documentation et fichiers de contribution :

- `docs/DEV02_CICD.md` : documentation du pipeline intégrée par la PR #33.
- `docs/DEV09_ARGOCD_GITOPS.md` : description de la partie GitOps.
- La contribution Podman Compose comporte un fichier `podman-compose.yml`.
- Les contributions de monitoring comportent les configurations Prometheus, Loki, Promtail, Alertmanager et les règles d'alerte ; le dashboard Grafana est fourni sous forme JSON.

Pour retrouver les chemins à jour, consulter l'arborescence de `group/develop` et les PR associées aux tâches DEV-04 à DEV-15. Ne pas considérer cette vue comme un inventaire exhaustif des manifests actuellement appliqués au serveur.

## 14. Guide pratique de prise en main

### 14.1 Prérequis

Pour consulter le projet, un compte GitHub autorisé suffit. Pour reproduire les tests en local, utiliser un environnement Linux (par exemple une VM Ubuntu) avec Git, Node.js 24 et npm, Podman, Helm et un espace disque adapté aux dépendances et à l'image. Les commandes Kubernetes nécessitent l'accès autorisé à un cluster de test ou au cluster commun.

```bash
git --version
node --version
npm --version
podman --version
helm version
```

### 14.2 Récupérer et vérifier la branche

```bash
git clone --branch group/develop https://github.com/salmakhallouki/juice-shop-app.git
cd juice-shop-app
git branch --show-current
git log -1 --oneline
git status
```

### 14.3 Exécuter les contrôles locaux

```bash
npm install
npm run lint
npm run build
npm run test:coverage
helm lint juice-shop
helm template juice-shop juice-shop > /tmp/juice-shop-rendered.yaml
```

### 14.4 Construire et tester en local

```bash
podman build \
  --build-arg BUILD_DATE="$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --build-arg VCS_REF="$(git rev-parse HEAD)" \
  -t localhost/juice-shop:ci .

podman run -d --name juice-shop-local \
  -p 127.0.0.1:3000:3000 localhost/juice-shop:ci

podman ps
podman logs juice-shop-local
curl -I http://127.0.0.1:3000/
```

Attendre le démarrage de l'application avant de tester son accès. Consulter `http://127.0.0.1:3000/` depuis la machine locale, puis nettoyer le conteneur de test :

```bash
podman stop juice-shop-local
podman rm juice-shop-local
```

### 14.5 Vérifier le déploiement Kubernetes (administrateurs autorisés)

Sur la VM K3s, ou depuis un poste ayant un kubeconfig autorisé, consulter l'état du cluster en lecture seule :

```bash
kubectl get nodes
kubectl get namespaces
kubectl get deployments,pods,services -n juice-shop
kubectl get pods,services,pvc -n monitoring
```

Sur le serveur K3s, remplacer `kubectl` par `sudo k3s kubectl` si l'accès local le nécessite.

Vérifier les images demandées et les images réellement exécutées :

```bash
kubectl -n juice-shop get deployments \
  -o custom-columns='NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image'

kubectl -n juice-shop get pods \
  -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[*].image,IMAGEID:.status.containerStatuses[*].imageID'
```

Comparer les références avec la PR de promotion, le tag et le digest enregistré dans les logs de publication. Utiliser ArgoCD pour consulter la révision synchronisée et les ressources. Ne pas exécuter `helm upgrade` directement sur une application gérée par ArgoCD sans suivre la procédure commune de changement.

### 14.6 Vérifier les interfaces de supervision

1. Ouvrir Prometheus avec un accès autorisé.
2. Vérifier les cibles dans **Status / Targets** et exécuter la requête `up`.
3. Dans Grafana, consulter le dashboard DEV-14 et exécuter une requête métrique.
4. Sélectionner Loki dans Explore et rechercher les logs de Juice Shop.
5. Vérifier l'état des règles dans Prometheus et les alertes reçues dans Alertmanager.

## 15. Reproduction d'un cycle de livraison

Cette procédure décrit un scénario de démonstration du fonctionnement attendu sur la configuration mise en place, sans modifier directement le serveur commun.

1. Créer une branche de tâche depuis `group/develop`.
2. Effectuer une modification autorisée, puis ouvrir une PR.
3. Attendre les vérifications de la CI, CodeQL et Gitleaks, ainsi que les contrôles applicables.
4. Examiner les résultats, faire valider et fusionner la PR.
5. Consulter le run Actions sur le push de fusion.
6. Vérifier la réussite des cinq jobs, lorsque les deux variables de publication et promotion sont activées.
7. Relever dans le résumé du job publish le tag de commit et le digest GHCR.
8. Ouvrir la PR GitOps générée ; vérifier que le diff contient la référence attendue et que l'image est accessible au cluster.
9. Autoriser les workflows en attente si nécessaire, examiner leurs résultats et fusionner la PR approuvée.
10. Consulter ArgoCD pour observer la nouvelle révision synchronisée et l'état Healthy.
11. Contrôler la référence d'image réellement exécutée dans le cluster, puis l'accès à Juice Shop et les données de supervision.

La création automatique de la PR, l'accès à l'image et l'état Synced & Healthy sont documentés dans les preuves du groupe. Un nouveau changement approuvé, observé jusqu'au remplacement des Pods, permet de démontrer spécifiquement le comportement de l'Auto-Sync.

### Retour à une version précédente

Dans une chaîne GitOps, le retour à une image déjà validée suit le même processus : proposer dans Git la référence de version précédente, relire et fusionner, puis surveiller la synchronisation et l'état des Pods. Ne pas réécrire l'historique de la branche partagée ni écraser un tag déjà publié.

## 16. Résultats et preuves

Les résultats ci-dessous correspondent aux exécutions et captures communiquées lors de l'intégration du groupe, notamment les 18 et 19 décembre 2026. Ils ne constituent pas un inventaire en temps réel du serveur.

| Validation | Résultat documenté |
| :--- | :--- |
| Tests applicatifs | 1 458 tests réussis sur 1 458 dans l'exécution observée |
| Fichiers de tests | 126 réussis sur 126 |
| Workflow intégré, run #4 | Les cinq jobs affichés en réussite |
| Validation Helm | Job Validate Helm chart réussi |
| Construction et contrôles de l'image | Job Build once, smoke test, Trivy and ZAP réussi |
| Publication GHCR | Image enregistrée avec tag de commit et digest |
| Promotion GitOps | PR #34 créée automatiquement, contenant la modification du repository et du tag |
| Vérifications de la PR #34 | 9 checks réussis, 2 jobs ignorés conformément au déclenchement PR |
| Serveur Azure | Déploiement commun confirmé par Khadija et Zakaria |
| ArgoCD | Application juice-shop en état Healthy et Synced, branche group/develop |
| Accès applicatif | Interface Juice Shop ouverte depuis le navigateur |
| Métriques | Endpoint /metrics testé depuis le cluster (HTTP 200, retour de l'équipe) |
| Observabilité | Déploiement Prometheus, Grafana, Loki, Promtail et Alertmanager communiqué par Zakaria |
| Interfaces | Grafana, Prometheus et Alertmanager accessibles dans les captures ; aucun groupe d'alertes affiché sur Alertmanager au moment de la capture |

### Pull Requests de référence

| PR | Contribution |
| :--- | :--- |
| [#20](https://github.com/salmakhallouki/juice-shop-app/pull/20) | CI initiale de l'équipe |
| [#21](https://github.com/salmakhallouki/juice-shop-app/pull/21) | Intégration Gitleaks |
| [#23](https://github.com/salmakhallouki/juice-shop-app/pull/23) | Workflows de sécurité |
| [#25](https://github.com/salmakhallouki/juice-shop-app/pull/25) | Documentation/configuration K3s |
| [#26](https://github.com/salmakhallouki/juice-shop-app/pull/26) | Chart Helm |
| [#27](https://github.com/salmakhallouki/juice-shop-app/pull/27) et [#28](https://github.com/salmakhallouki/juice-shop-app/pull/28) | GitOps et configuration du déploiement |
| [#32](https://github.com/salmakhallouki/juice-shop-app/pull/32) | Pipeline intégré CI/CD v2 |
| [#33](https://github.com/salmakhallouki/juice-shop-app/pull/33) | Documentation DEV-02 |
| [#34](https://github.com/salmakhallouki/juice-shop-app/pull/34) | Promotion automatique de l'image GHCR |

Les contributions Podman Compose et observabilité sont également suivies dans les PR [#19](https://github.com/salmakhallouki/juice-shop-app/pull/19), [#29](https://github.com/salmakhallouki/juice-shop-app/pull/29), [#30](https://github.com/salmakhallouki/juice-shop-app/pull/30) et [#31](https://github.com/salmakhallouki/juice-shop-app/pull/31).

**Sources de preuve du groupe :** [GitHub Actions](https://github.com/salmakhallouki/juice-shop-app/actions), [Pull Requests](https://github.com/salmakhallouki/juice-shop-app/pulls), [Security](https://github.com/salmakhallouki/juice-shop-app/security), résumés de publication GHCR, captures ArgoCD et interfaces de démonstration. Les valeurs observées sur des exécutions différentes ne sont pas présentées comme un seul et même run.

## 17. Démonstration et exploitation

### 17.1 Scénario de soutenance

| Séquence | Élément à présenter | Indicateur |
| :--- | :--- | :--- |
| 1 | GitHub Projects et branches de travail | Répartition des tâches et PR |
| 2 | Workflow Actions | Graphe des cinq jobs et résultats |
| 3 | Conteneurisation | Dockerfile, image Podman et smoke test |
| 4 | Sécurité | Rapports CodeQL, Gitleaks, Trivy et ZAP |
| 5 | GHCR | Image taguée par commit et digest |
| 6 | Promotion GitOps | Diff de values.yaml de la PR générée |
| 7 | Azure, Helm et ArgoCD | Révision Git, état Synced & Healthy, Pods |
| 8 | Juice Shop | Application accessible par le point d'accès contrôlé |
| 9 | Observabilité | Dashboard, métriques, logs et règles d'alerte |

### 17.2 Contrôles d'exploitation

| Élément à vérifier | Point de consultation |
| :--- | :--- |
| Code et tests | Actions, logs et artefacts |
| Image publiée | GHCR et résumé du job publish |
| Configuration souhaitée | Chart Helm dans group/develop |
| État du cluster | ArgoCD et kubectl |
| Disponibilité de l'application | HTTP, probes du Deployment et métriques |
| Métriques | Prometheus et dashboard Grafana |
| Journaux | Grafana Explore / Loki |
| Alertes | Règles Prometheus et interface Alertmanager |

Pour un test d'incident, coordonner le scénario avec les administrateurs du cluster et utiliser un environnement de test autorisé. Éviter d'interrompre l'instance commune utilisée pour la démonstration. Conserver les captures et identifiants de version sans exposer de données sensibles.

## 18. Équipe et répartition des tâches

Le projet a été réalisé par une équipe de cinq membres. Les responsabilités principales structurent le travail, tandis que l'intégration et la validation sont collectives.

| Membre | Domaine principal | Tâches |
| :--- | :--- | :--- |
| **Salma Khallouki** | Organisation Git, CI/CD intégrée et secrets | DEV-01, DEV-02, DEV-03 |
| **Ikram** | Préparation et conteneurisation de l'application | DEV-04, DEV-05, DEV-06 |
| **Khadija Belhachmy** | Kubernetes, Helm et GitOps | DEV-07, DEV-08, DEV-09 |
| **Hajar Filali** | Analyse de sécurité | DEV-10, DEV-11, DEV-12 |
| **Zakaria Iraoui** | Serveur Azure et observabilité | DEV-13, DEV-14, DEV-15 |

### Registre des quinze tâches

| Tâche | Domaine | Contribution |
| :--- | :--- | :--- |
| DEV-01 | Git/GitHub | Dépôt commun, branche d'intégration, organisation et PR |
| DEV-02 | CI/CD | Pipeline v2 : tests, intégration des contrôles, publication GHCR et promotion GitOps |
| DEV-03 | Gitleaks | Détection de secrets, travail associé avec Zakaria |
| DEV-04 | Préparation | Préparation de l'application et exécution en environnement local |
| DEV-05 | Podman | Construction et exécution des images et conteneurs |
| DEV-06 | Podman Compose | Définition d'un environnement local reproductible |
| DEV-07 | K3s | Mise en place du cluster Kubernetes sur l'environnement commun |
| DEV-08 | Helm | Chart, templates et paramètres de l'application |
| DEV-09 | ArgoCD | Déploiement GitOps, configuration Auto-Sync, Prune et Self-Heal |
| DEV-10 | CodeQL | Analyse statique du code |
| DEV-11 | Trivy | Analyse des vulnérabilités de l'image |
| DEV-12 | OWASP ZAP | Analyse dynamique de l'application |
| DEV-13 | Prometheus | Collecte des métriques |
| DEV-14 | Grafana / Loki | Dashboard et centralisation des logs |
| DEV-15 | Alertmanager | Configuration d'alertes et contribution à la documentation de supervision |

Zakaria est également associé à la CI, à Gitleaks et à l'intégration sur Azure ; Salma contribue à la coordination de l'observabilité. La conteneurisation, les analyses, le chart et les configurations de supervision restent les travaux de leurs auteurs respectifs.

### Relations entre les contributions

- **Ikram → Salma / Hajar :** la conteneurisation fournit le support à construire et tester dans la CI.
- **Hajar → Salma :** les analyses de sécurité et leurs politiques sont intégrées au processus de validation, avec CodeQL en complément.
- **Salma → Khadija :** le pipeline fournit l'image GHCR testée et la nouvelle référence GitOps à intégrer dans le chart.
- **Khadija → Zakaria :** le déploiement fournit les services, cibles de métriques et journaux à superviser.
- **Zakaria → équipe :** l'infrastructure Azure et l'observabilité fournissent l'environnement commun de démonstration.

La chaîne relie les travaux existants : elle ne remplace pas Helm par Podman Compose ni ArgoCD par GitHub Actions. Chaque outil intervient dans son périmètre.

## 19. Glossaire

| Terme | Définition |
| :--- | :--- |
| CI | Intégration continue : vérifier automatiquement les modifications |
| CD | Livraison ou déploiement continu : préparer et appliquer les versions validées |
| Workflow | Fichier déclarant les événements et opérations automatisés |
| Job | Ensemble de steps exécutés sur un runner |
| Runner | Environnement qui exécute un job |
| Artifact | Fichier généré et conservé par un workflow |
| Pull Request | Proposition de changement à intégrer dans une autre branche |
| SHA Git | Identifiant d'un commit |
| OCI | Standards de distribution et de format des conteneurs |
| SBOM | Inventaire des composants logiciels |
| SAST | Analyse statique de sécurité du code |
| DAST | Analyse de sécurité d'une application en fonctionnement |
| CVE | Identifiant public d'une vulnérabilité connue |
| GHCR | GitHub Container Registry |
| Pod | Unité d'exécution Kubernetes |
| Chart | Ensemble de fichiers Helm décrivant une application Kubernetes |
| GitOps | Gestion de l'état souhaité d'une infrastructure à partir de Git |
| Scrape | Collecte périodique de métriques |
| PromQL | Langage d'interrogation des métriques Prometheus |
| LogQL | Langage d'interrogation des journaux Loki |
| PVC | PersistentVolumeClaim, demande de stockage Kubernetes |

## 20. Références et licence

### Documentation des outils

- [OWASP Juice Shop](https://owasp-juice.shop/) — application et projet pédagogique.
- [GitHub Actions](https://docs.github.com/actions) — workflows d'automatisation.
- [GitHub Container Registry](https://docs.github.com/packages/working-with-a-github-packages-registry/working-with-the-container-registry) — gestion des images.
- [Podman](https://podman.io/) — moteur de conteneurs.
- [Gitleaks](https://github.com/gitleaks/gitleaks) — détection de secrets.
- [CodeQL](https://codeql.github.com/) — analyse statique de sécurité.
- [Trivy](https://trivy.dev/) — analyse des artefacts et des images.
- [OWASP ZAP](https://www.zaproxy.org/) — test dynamique de sécurité.
- [Kubernetes](https://kubernetes.io/docs/) et [K3s](https://docs.k3s.io/) — orchestration.
- [Helm](https://helm.sh/docs/) — charts et déploiement.
- [ArgoCD](https://argo-cd.readthedocs.io/) — GitOps.
- [Microsoft Azure](https://learn.microsoft.com/azure/) — infrastructure cloud.
- [Prometheus](https://prometheus.io/docs/) et [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) — métriques et alertes.
- [Grafana](https://grafana.com/docs/grafana/) et [Loki](https://grafana.com/docs/loki/) — visualisation et logs.

### Attribution

OWASP Juice Shop est un logiciel libre d'origine OWASP, maintenu par ses auteurs et contributeurs. Les mentions de droit d'auteur et la licence MIT du projet upstream doivent être conservées. Les fichiers de configuration, l'automatisation, la documentation et l'intégration DevSecOps du groupe constituent les contributions pédagogiques de l'équipe.

---

**Projet académique — EST Sidi Bennour · Bachelor Cybersécurité**  
**Documentation de l'intégration du groupe sur la branche `group/develop`.**
