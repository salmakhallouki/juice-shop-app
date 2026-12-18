# DEV-02 — Pipeline DevSecOps CI/CD

## Intégration continue
- Installation des dépendances Node.js.
- Lint, compilation et tests automatisés.
- Validation du chart Helm.
- Construction de l'image avec Podman.
- Analyses Trivy et OWASP ZAP.

## Livraison continue
- Publication de l'image testée dans GHCR.
- Création automatique d'une pull request de promotion GitOps.
- Synchronisation ArgoCD après validation de la promotion.

## Résultats validés
- 126 fichiers de tests réussis.
- 1458 tests réussis.
- Publication de l'image GHCR réussie.

## Restant à valider
- Promotion GitOps automatique.
- Déploiement ArgoCD sur le cluster commun.
- Supervision de l'application déployée.
