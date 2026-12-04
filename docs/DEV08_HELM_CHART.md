
# DEV-08 — Déploiement de OWASP Juice Shop avec Helm

## 1. Objectif

L'objectif de cette tâche est de préparer un Helm Chart permettant d'installer et de configurer l'application OWASP Juice Shop dans un cluster Kubernetes.

## 2. Environnement utilisé

- Système : Ubuntu 26.04.1 LTS
- Orchestration : Kubernetes avec K3s
- Gestionnaire de paquets : Helm 4.3.2
- Application : OWASP Juice Shop
- Image Docker : bkimminich/juice-shop:latest
- Registre : Docker Hub
- Port applicatif : 3000

## 3. Création du Helm Chart

Le Chart a été créé avec la commande :

```bash
helm create juice-shop
```

Cette commande génère la structure initiale du Helm Chart, notamment :

- Chart.yaml
- values.yaml
- templates/deployment.yaml
- templates/service.yaml

## 4. Configuration du Chart

Le fichier values.yaml a été adapté pour configurer :

- Une seule réplique de l'application.
- L'image Docker bkimminich/juice-shop:latest.
- Le type de Service ClusterIP.
- Le port applicatif 3000.
- L'exécution du conteneur avec l'utilisateur non privilégié 65532.
- Les ressources CPU et mémoire.

### Ressources configurées

| Ressource | Request | Limit |
|---|---:|---:|
| CPU | 100m | 500m |
| Mémoire | 256Mi | 512Mi |

## 5. Validation du Helm Chart

La validation syntaxique a été effectuée avec :

```bash
helm lint juice-shop
```

Le résultat indique :

```text
1 chart(s) linted, 0 chart(s) failed
```

La génération des manifestes Kubernetes a été vérifiée avec :

```bash
helm template juice-shop ./juice-shop
```

Les ressources générées comprennent le Deployment, le Service et le ServiceAccount.

## 6. Installation dans Kubernetes

Un namespace dédié a été créé :

```bash
kubectl create namespace juice-shop
```

L'installation a été réalisée avec :

```bash
helm install juice-shop ./juice-shop -n juice-shop
```

Résultat obtenu :

```text
NAME: juice-shop
NAMESPACE: juice-shop
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
```

## 7. Vérification du déploiement

L'état de l'installation a été vérifié avec :

```bash
helm status juice-shop -n juice-shop
```

Les ressources Kubernetes ont été contrôlées avec :

```bash
kubectl get deployments,pods,services -n juice-shop
```

Résultat final :

- Deployment : 1/1 disponible.
- Pod : 1/1 Running.
- Service : ClusterIP sur le port 3000.
- Nombre de redémarrages du conteneur : 0.

## 8. Test fonctionnel

Pour accéder à l'application, un transfert de port a été utilisé :

```bash
kubectl port-forward -n juice-shop svc/juice-shop 8080:3000
```

L'application a été accessible depuis le navigateur à l'adresse :

http://127.0.0.1:8080

L'affichage de la page d'accueil et des produits confirme le bon fonctionnement de OWASP Juice Shop.

## 9. Conclusion

Le Helm Chart de OWASP Juice Shop a été créé, configuré et validé. L'installation dans le cluster Kubernetes K3s a réussi. Le Deployment, le Pod et le Service sont opérationnels, et le test dans le navigateur a confirmé le fonctionnement de l'application.

