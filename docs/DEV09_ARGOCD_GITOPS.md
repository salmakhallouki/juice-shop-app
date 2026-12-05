# DEV-09 — Déploiement GitOps avec ArgoCD

## 1. Objectif

Mettre en place une approche GitOps pour déployer et gérer OWASP Juice Shop sur Kubernetes avec ArgoCD.

## 2. Environnement

- OS : Ubuntu
- Virtualisation : VMware Workstation
- Kubernetes : K3s
- GitOps : ArgoCD v3.6.4
- Packaging : Helm
- Dépôt : GitHub
- Application : OWASP Juice Shop

## 3. Installation d'ArgoCD

Création du namespace :

```bash
sudo kubectl create namespace argocd
```

Installation d'ArgoCD :

```bash
sudo kubectl apply --server-side --force-conflicts \
-n argocd \
-f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Vérification :

```bash
sudo kubectl get pods -n argocd
```

Les composants principaux d'ArgoCD ont atteint l'état `Running`.

## 4. Accès à l'interface ArgoCD

Exécution du port-forward :

```bash
sudo kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Interface accessible localement :

```text
https://localhost:8080
```

## 5. Connexion au dépôt GitHub

Le dépôt de l'équipe a été ajouté dans ArgoCD depuis :

`Settings → Repositories → Connect Repo`

URL :

```text
https://github.com/salmakhallouki/juice-shop-app.git
```

La connexion a été validée avec le statut `Successful`.

## 6. Création de l'application

L'application `juice-shop` a été déclarée dans ArgoCD avec les paramètres suivants :

| Paramètre | Valeur |
|---|---|
| Application | juice-shop |
| Project | default |
| Repository | Dépôt GitHub de l'équipe |
| Revision | group/develop |
| Path | juice-shop |
| Destination | https://kubernetes.default.svc |
| Namespace | juice-shop |
| Source type | Helm |
| Sync Policy | Manual |

ArgoCD utilise le Helm Chart situé dans le dossier `juice-shop/`.

## 7. Test GitOps

### 7.1 Modification dans Git

Le fichier `juice-shop/values.yaml` a été modifié.

Valeur initiale :

```yaml
replicaCount: 1
```

Nouvelle valeur :

```yaml
replicaCount: 2
```

### 7.2 Validation Helm

```bash
helm template juice-shop ./juice-shop \
--namespace juice-shop > /tmp/juice-shop-test.yaml
```

La commande a généré les manifestes Kubernetes avec :

```yaml
replicas: 2
```

### 7.3 Commit et envoi sur GitHub

Branche de travail :

```text
feature/DEV-09-argocd-group-develop
```

Commit :

```text
0697b55
```

Commandes utilisées :

```bash
git add juice-shop/values.yaml

git commit -m "test(DEV-09): update Juice Shop replicas for GitOps"

git push -u origin feature/DEV-09-argocd-group-develop
```

Une Pull Request #27 a été créée pour intégrer la modification dans `group/develop`.

### 7.4 Détection et synchronisation

Après intégration de la modification dans la branche suivie par ArgoCD, l'application a affiché le statut `OutOfSync`.

Une synchronisation manuelle a ensuite été lancée depuis l'interface ArgoCD.

L'application est revenue à l'état `Healthy` et `Synced`.

## 8. Vérification Kubernetes

Vérification du Deployment :

```bash
sudo kubectl get deployment juice-shop -n juice-shop
```

Résultat obtenu :

```text
NAME         READY   UP-TO-DATE   AVAILABLE
juice-shop   2/2     2            2
```

Vérification des Pods :

```bash
sudo kubectl get pods -n juice-shop
```

Résultat obtenu :

```text
NAME                          READY   STATUS
juice-shop-58d89b8dfc-zr9hn   1/1     Running
juice-shop-58d89b8dfc-zv786   1/1     Running
```

Les deux Pods étaient en état `Running` et les deux réplicas étaient disponibles.

## 9. Résultat

Le test a démontré qu'ArgoCD détecte une différence entre la configuration Git et l'état du cluster Kubernetes.

Après synchronisation, le nombre de réplicas de Juice Shop est passé de 1 à 2.

La modification définie dans Git a donc été appliquée avec succès au cluster Kubernetes.

## 10. Conclusion

La tâche DEV-09 a permis de découvrir et de mettre en pratique le principe GitOps avec ArgoCD.

L'installation, la connexion au dépôt GitHub, la création de l'application et le test de synchronisation ont permis de vérifier le fonctionnement de cette approche sur le cluster K3s.
